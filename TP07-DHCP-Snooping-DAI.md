Ce TP est divisé en deux parties :
1.  **DHCP Snooping** : Se protéger contre les serveurs DHCP illégitimes.
2.  **Dynamic ARP Inspection (DAI)** : Se protéger contre l'usurpation d'adresses (ARP Spoofing).

---

### **Partie 1 : DHCP Snooping**

**Analyse du Contexte :**
Le réseau contient un serveur DHCP légitime (sur le routeur RT-01) et un serveur DHCP malveillant (ROGUE-01). L'objectif de ROGUE-01 est de distribuer de fausses adresses IP aux clients pour intercepter leur trafic (attaque de l'homme du milieu) ou provoquer un déni de service. Le DHCP Snooping est une fonctionnalité de sécurité sur le commutateur (SW-01) qui va permettre de bloquer ce serveur illégitime.

#### **Marche à Suivre et Réponses (DHCP Snooping)**

##### **1) Activez dhcp snooping sur le commutateur SW-01.**

**Marche à suivre :**
Connectez-vous à la console de SW-01 dans GNS3 et entrez les commandes de la diapositive 5. **Attention**, il y a une adaptation importante à faire. La diapositive suggère de faire confiance à l'interface G0/3, mais selon le schéma (diapositive 4), G0/3 est connectée au serveur **ROGUE-01**. Le port de confiance doit être celui qui mène au serveur DHCP **légitime** (RT-01), c'est-à-dire **G3/3**.

Voici les commandes corrigées à exécuter sur SW-01 :
```cli
# Sur SW-01
configure terminal

! Activer globalement le DHCP Snooping
ip dhcp snooping

! (Optionnel mais recommandé) Assure la compatibilité avec certains serveurs DHCP
no ip dhcp snooping information option

! Activer le snooping pour le VLAN des utilisateurs (ici VLAN 1 par défaut)
ip dhcp snooping vlan 1

! Définir le port menant au VRAI serveur DHCP comme étant de confiance
interface GigabitEthernet3/3
 ip dhcp snooping trust
exit

! (Optionnel) Limiter le nombre de paquets DHCP sur les ports clients pour éviter les DoS
interface range GigabitEthernet0/1 - 2
 ip dhcp snooping limit rate 100
end
```

##### **2) Le service DHCP de la machine ROGUE-01 est-il toujours actif ?**
**Réponse :** Oui. Le service DHCP sur la machine ROGUE-01 elle-même est toujours en cours d'exécution, mais il n'a plus aucun effet sur le réseau.

##### **3) Pourquoi les clients n'utilisent-t-ils plus ce DHCP ?**
**Réponse :** Parce que le port auquel ROGUE-01 est connecté (G0/3) est maintenant considéré comme "non fiable" (untrusted) par défaut. Le DHCP Snooping sur SW-01 inspecte les messages DHCP. Il va laisser passer les requêtes des clients (DHCPDISCOVER) mais va **bloquer les réponses des serveurs** (DHCPOFFER) provenant de tous les ports non fiables. La réponse de ROGUE-01 est donc détruite par le switch et n'atteint jamais les clients.

##### **4) Libérez les baux dhcp du routeur avec la commande `clear ip dhcp binding *`.**
**Marche à suivre :**
Sur la console du routeur RT-01, exécutez cette commande pour forcer les clients à redemander une adresse IP. C'est utile pour vérifier que la configuration est bien fonctionnelle.
```cli
# Sur RT-01
enable
clear ip dhcp binding *
```

##### **5) Comment fonctionne la protection contre les serveurs DHCP illégitimes ?**
**Réponse :** La protection repose sur la classification des ports du commutateur :
*   **Ports de confiance (trusted) :** Ports sur lesquels un serveur DHCP légitime est connecté. Le commutateur autorise tous les messages DHCP sur ces ports.
*   **Ports non fiables (untrusted) :** Tous les autres ports (ceux des clients). Le commutateur bloque les messages de réponse DHCP (OFFER, ACK) provenant de ces ports.

En faisant cela, seuls les serveurs DHCP connectés sur des ports explicitement déclarés comme "de confiance" peuvent répondre aux clients.

##### **6) Quel est le rôle de la commande `no ip dhcp snooping information option` ?**
**Réponse :** Cette commande empêche le commutateur d'ajouter une information appelée "Option 82" dans les requêtes DHCP des clients qu'il relaie au serveur. Certains serveurs DHCP ne supportent pas cette option et pourraient ignorer les requêtes qui la contiennent. La désactiver assure une meilleure compatibilité.

##### **7) Quel est le rôle de la commande `ip dhcp snooping limit rate` ?**
**Réponse :** C'est une mesure de protection contre le déni de service (DoS). Elle limite le nombre de paquets DHCP qu'un port non fiable peut recevoir par seconde. Cela empêche un attaquant de saturer le processeur du commutateur en l'inondant de requêtes DHCP.

##### **8) Analysez le résultat des commandes `sh ip dhcp snooping` et `sh ip dhcp snooping binding vlan 1`.**
**Marche à suivre :** Exécutez ces commandes sur SW-01 après que les clients (IT-01, RED-01) ont obtenu une adresse IP.
```cli
# Sur SW-01
show ip dhcp snooping
show ip dhcp snooping binding
```
**Analyse :**
*   La première commande (`show ip dhcp snooping`) vous confirmera que la fonctionnalité est active, pour quel VLAN, et vous montrera la liste des ports de confiance (seul G3/3 devrait y être).
*   La seconde commande (`show ip dhcp snooping binding`) affiche la **table de liaison DHCP**. C'est la base de données créée par le snooping. Elle contient les associations Adresse MAC / Adresse IP / Port / VLAN pour chaque client ayant obtenu un bail DHCP légitime. Cette table est cruciale pour la partie suivante (DAI).

##### **9) Quelles sont les limitations de cette technique ?**
**Réponse :**
*   Elle ne protège pas les réseaux qui utilisent des **adresses IP statiques**.
*   Elle ajoute une charge de traitement sur le processeur du commutateur.
*   Elle peut être complexe à gérer dans de très grands réseaux avec de multiples liaisons et serveurs DHCP.

---

### **Partie 2 : Dynamic ARP Inspection (DAI)**

**Analyse du Contexte :**
Le DAI utilise la base de données de confiance (`binding table`) construite par le DHCP Snooping. Son rôle est de valider chaque paquet ARP qui circule sur le réseau. Si un paquet ARP annonce une correspondance IP-MAC qui n'est pas dans la table, le paquet est considéré comme invalide et est détruit. Cela bloque les attaques d'empoisonnement du cache ARP (ARP poisoning/spoofing).

#### **Marche à Suivre et Réponses (DAI)**

##### **1) Configurer DAI en vous basant sur l'exemple de la page précédente.**
**Marche à suivre :** Sur SW-01, entrez les commandes de la diapositive 7. Comme pour le snooping, le port de confiance doit être celui menant au routeur (G3/3), car le routeur est une source légitime de paquets ARP qui ne doit pas être filtrée.
```cli
# Sur SW-01
configure terminal

! Activer le DAI pour le VLAN 1
ip arp inspection vlan 1

! Faire confiance au port connecté au routeur
interface GigabitEthernet3/3
 ip arp inspection trust
end
```

##### **2) Quel est le rôle de chaque ligne ?**
**Réponse :**
*   `ip arp inspection vlan 1` : Active globalement la validation des paquets ARP pour tout le VLAN 1.
*   `interface G3/3` : Entre dans le mode de configuration de l'interface du routeur.
*   `ip arp inspection trust` : Définit ce port comme étant "de confiance". Les paquets ARP arrivant sur ce port ne sont pas vérifiés par le DAI. C'est indispensable pour que le routeur (passerelle) puisse communiquer.

##### **3) Désactivez et réactiver l'interface de SW-01 liée à RED-01 (G0/2).**
**Marche à suivre :**
```cli
# Sur SW-01
configure terminal
interface GigabitEthernet0/2
 shutdown
 no shutdown
end
```
Cette action force la machine à renégocier sa connexion.

##### **4) Vérifiez la connectivité de RED-01. Que pouvez-vous en déduire ?**
**Marche à suivre :** Depuis RED-01, essayez de pinger la passerelle (10.1.0.254).
**Déduction :** Le ping devrait fonctionner. On peut en déduire que le DAI fonctionne correctement : il utilise la table de liaison DHCP Snooping pour valider les paquets ARP de RED-01. Comme l'association IP-MAC de RED-01 est légitime (elle vient du serveur DHCP), ses paquets ARP sont autorisés et la communication est établie.

##### **5) ccc**
Ceci semble être une coquille ou un placeholder dans le document du TP.

##### **6) Autorisez la machine RED-01 (avec son IP fixe) en vous aidant de l'exemple ci-dessus.**
**Contexte :** Cette question simule un scénario où RED-01 n'utilise pas DHCP mais une adresse IP statique. Dans ce cas, elle n'est pas dans la base de données du snooping, et le DAI bloquera son trafic. Il faut donc créer une exception manuelle via une liste de contrôle d'accès ARP (ARP ACL).

**Marche à suivre :**
1.  Configurez une IP statique sur RED-01 (par exemple, 10.1.0.20 /24, avec la passerelle 10.1.0.254).
2.  Notez l'adresse MAC de RED-01 (avec la commande `ip a` sur la machine).
3.  Sur SW-01, créez et appliquez une ARP ACL (remplacez l'IP et la MAC par les vôtres) :

```cli
# Sur SW-01
configure terminal

! Création de la liste d'accès ARP
arp access-list MAC_ALLOWED_VLAN1
 permit ip host 10.1.0.20 mac host <votre.mac.address.ici>
exit

! Application du filtre au DAI pour le VLAN 1
ip arp inspection filter MAC_ALLOWED_VLAN1 vlan 1
end
```

##### **7) Quel est le rôle de chaque ligne ?**
**Réponse :**
*   `arp access-list MAC_ALLOWED_VLAN1` : Crée une liste de contrôle d'accès nommée "MAC_ALLOWED_VLAN1" spécifiquement pour les paquets ARP.
*   `permit ip host 10.1.0.20 mac host <mac>` : C'est la règle. Elle autorise explicitement les paquets ARP qui annoncent que l'adresse IP `10.1.0.20` est associée à l'adresse MAC `<mac>`.
*   `ip arp inspection filter MAC_ALLOWED_VLAN1 vlan 1` : Applique cette liste comme un filtre pour le DAI sur le VLAN 1. Désormais, le DAI validera les paquets ARP en se basant sur la table de liaison DHCP **ET** sur cette liste statique.

##### **8) Que pouvez-vous en déduire ?**
**Marche à suivre :** Après avoir appliqué la configuration, vérifiez à nouveau la connectivité de RED-01 (avec son IP statique).
**Déduction :** La connectivité devrait maintenant être restaurée. On en déduit que le DAI est une solution flexible qui peut protéger à la fois les appareils configurés en DHCP (automatiquement) et les appareils avec des adresses IP statiques (via une configuration manuelle avec des ARP ACLs).