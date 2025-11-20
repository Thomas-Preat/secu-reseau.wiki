### **Analyse du Contexte du TP**

L'objectif de ce laboratoire est de démontrer une attaque en deux phases :

1.  **Phase 1 : DHCP Starvation (Épuisement DHCP)**
    L'attaquant (RED-01) va inonder le serveur DHCP légitime (RT-01) avec une multitude de fausses requêtes DHCP (`DHCP DISCOVER`). Le serveur, pensant avoir affaire à de nombreux clients, va réserver une adresse IP pour chaque fausse requête jusqu'à ce que son stock d'adresses disponibles (le "pool" ou "scope") soit complètement épuisé. Le résultat est un déni de service : les nouveaux clients légitimes ne peuvent plus obtenir d'adresse IP.

2.  **Phase 2 : Rogue DHCP Server (Serveur DHCP Illégitime)**
    Une fois le serveur légitime neutralisé, l'attaquant active son propre serveur DHCP malveillant (ROGUE-01). Ce serveur va répondre aux requêtes des clients et leur fournir une configuration réseau frauduleuse, notamment en se désignant lui-même (ou la machine de l'attaquant RED-01) comme passerelle par défaut. Cela lui permet d'intercepter tout le trafic sortant des victimes.

---

### **Marche à Suivre et Réponses aux Questions**

#### **Phase 1 : Attaque DHCP Starvation**

##### **1) Vérifiez la connectivité de RED-01.**
**Marche à suivre :**
Depuis un terminal sur RED-01, vérifiez que vous avez une adresse IP et que vous pouvez joindre Internet.
```bash
# Sur RED-01
ip a
ping 8.8.8.8
```
La connectivité doit être fonctionnelle.

##### **2) Affichez les réservations DHCP en cours avec la commande `show ip dhcp binding`.**
**Marche à suivre :**
Sur la console du routeur RT-01, exécutez cette commande.
```cli
# Sur RT-01
show ip dhcp binding
```
**Analyse :** Vous verrez quelques lignes, correspondant aux baux DHCP attribués aux machines légitimes déjà connectées (comme IT-01 et RED-01). Notez le nombre de baux actifs.

##### **3) En utilisant yersinia (via le mode DHCP) réalisez une attaque de type DHCP Starvation.**
**Marche à suivre :**
1.  Sur RED-01, ouvrez un terminal et lancez Yersinia en mode graphique :
    ```bash
    # Sur RED-01
    yersinia -G
    ```
2.  Dans la fenêtre de Yersinia, cliquez sur "Launch attack".
3.  Allez dans l'onglet "DHCP".
4.  Cochez la case "sending DISCOVER packet".
5.  Cliquez sur "OK" pour lancer l'attaque.
6.  **Très important :** Laissez l'attaque tourner pendant 5 à 10 secondes, puis retournez dans la fenêtre "List attacks" et cliquez sur "Stop attack". Cela est largement suffisant pour épuiser le pool.
7.  Pendant ou juste après l'attaque, ré-exécutez `show ip dhcp binding` sur RT-01. Vous verrez que la table est maintenant remplie de dizaines d'adresses IP attribuées à des adresses MAC factices. Le scope 51-99 est plein.

##### **4) Que pouvez-vous déduire de l'historique de l'usage processeur et d'une capture Wireshark ?**
**Réponse :**
*   **Usage processeur :** Sur le routeur RT-01, on observerait un pic d'utilisation du processeur (`show processes cpu`) pendant l'attaque, car il est submergé par le traitement des milliers de requêtes DHCP.
*   **Capture Wireshark :** Une capture du trafic sur l'interface de RED-01 montrerait une tempête de paquets `DHCP Discover` émis à très grande vitesse, tous avec des adresses MAC source différentes et aléatoires.

##### **5) Quel type de requête DHCP est utilisée ? Pourquoi ?**
**Réponse :** L'attaque utilise des requêtes **`DHCP DISCOVER`**. C'est le tout premier message envoyé par un client pour demander une adresse. En utilisant ce type de paquet, l'attaquant force le serveur à initier le processus d'attribution et à réserver une adresse de son pool pour chaque fausse requête, ce qui est le moyen le plus rapide d'épuiser le pool.

##### **6) Qu'est-ce qui différencie un paquet légitime d'un autre ?**
**Réponse :** Un paquet légitime contient la véritable adresse MAC matérielle de la carte réseau de l'appareil qui l'émet. Les paquets de l'attaque, eux, contiennent des adresses MAC générées de manière aléatoire qui ne correspondent à aucun appareil physique.

##### **7) Quel type d'attaque est réalisé ici ?**
**Réponse :** Il s'agit d'une attaque de type **DHCP Starvation** (épuisement), qui est une forme de **Déni de Service (DoS)**.

---

#### **Phase 2 : Attaque avec le Serveur DHCP Illégitime**

##### **8) Redémarrez PC-02. Que se passe-t-il ?**
*(En supposant que PC-02 est un nouveau client qui se connecte au réseau).*
**Réponse :** PC-02 enverra une requête `DHCP DISCOVER`, mais le serveur légitime RT-01 n'aura plus d'adresse à lui proposer. PC-02 ne parviendra pas à obtenir une adresse IP et affichera probablement une adresse APIPA (169.254.x.x), le rendant incapable de communiquer sur le réseau.

##### **9) Comment se protéger ?**
**Réponse :** La meilleure protection est de configurer la **sécurité des ports (Port Security)** sur le commutateur. En limitant le nombre d'adresses MAC autorisées par port (par exemple, à 2 ou 3), le port de l'attaquant sera automatiquement désactivé (`shutdown`) dès qu'il enverra ses milliers de requêtes avec des MAC factices. La fonctionnalité `DHCP Snooping` (vue dans un autre TP) avec sa limitation de débit (`limit rate`) est également une excellente contre-mesure.

##### **10) Que se passe-t-il lorsque plusieurs serveurs DHCP sont présents dans un même sous-réseau ?**
**Réponse :** Un client qui envoie une requête `DHCP DISCOVER` en broadcast acceptera la première offre (`DHCPOFFER`) qu'il reçoit. C'est une course de vitesse. L'attaquant s'assure de gagner cette course en neutralisant d'abord le serveur légitime.

##### **11) Vérifiez la configuration du serveur ROGUE-01 afin que RED-01 intercepte le trafic.**
**Marche à suivre :** Le serveur DHCP sur ROGUE-01 doit être configuré pour distribuer :
*   Une plage d'adresses IP (ex: 10.1.0.101-150).
*   Le bon masque de sous-réseau (255.255.255.0).
*   **L'adresse IP de RED-01 (10.1.0.100) comme passerelle par défaut (gateway/router).**
*   Une adresse de serveur DNS valide (ex: 8.8.8.8) pour que la navigation semble fonctionner.

##### **12) Démarrer le serveur ROGUE-01**
**Marche à suivre :** Activez le service DHCP sur la machine ROGUE-01.

##### **13) Redémarrez IT-01. Que se passe-t-il ? IT-01 a-t-il accès à Internet ? Pourquoi ?**
**Marche à suivre :** Redémarrez la machine IT-01 ou son interface réseau pour qu'elle demande un nouveau bail DHCP.
**Réponse :**
*   **Que se passe-t-il ?** IT-01 va obtenir une configuration IP du serveur ROGUE-01. Sa passerelle par défaut sera maintenant 10.1.0.100 (l'adresse de RED-01).
*   **Accès à Internet ?** Non.
*   **Pourquoi ?** Parce que tout son trafic destiné à l'extérieur est maintenant envoyé à RED-01, mais par défaut, la machine RED-01 ne sait pas quoi faire de ce trafic et le supprime (`drop`). Elle n'est pas configurée pour le router plus loin.

##### **14) Activez "IP forwarding" sur RED-01 et avec Wireshark interceptez le trafic de IT-01.**
**Marche à suivre :**
1.  Sur RED-01, activez le routage :
    ```bash
    # Sur RED-01
    echo 1 > /proc/sys/net/ipv4/ip_forward
    ```
2.  Lancez Wireshark sur l'interface `eth0` de RED-01.
3.  Depuis IT-01, essayez de naviguer sur un site web en HTTP ou de faire un `ping 8.8.8.8`.

**Analyse :** IT-01 a maintenant accès à Internet. Le forwarding permet à RED-01 de relayer le trafic de IT-01 vers la vraie passerelle (RT-01). Dans Wireshark, vous verrez passer tout le trafic de IT-01 en clair (requêtes DNS, HTTP, etc.), prouvant le succès de l'attaque Man-in-the-Middle.

##### **15) Quelle est l'utilité des différentes options de Yersinia (concernant l'attaque DHCP) ?**
**Réponse :**
*   `sending DISCOVER packet` : Sert à l'attaque de Starvation pour épuiser le pool d'adresses.
*   `sending RELEASE packet` : Pourrait être utilisé pour envoyer de faux messages de libération d'IP au nom de clients légitimes, les forçant à demander un nouveau bail (et donc à potentiellement tomber sur le serveur pirate).
*   `creating DHCP rogue server` : Yersinia a une fonction intégrée pour créer un serveur DHCP malveillant, bien que le TP recommande d'en utiliser un dédié pour plus de contrôle.

##### **16) Capturez du trafic provenant de IT-01 depuis RED-01.**
**Réponse :** C'est l'objectif de la question 14. La capture Wireshark sur RED-01 montre le succès de l'interception.

##### **17) Quelles sont les limitations de cette technique ?**
**Réponse :**
*   Elle ne fonctionne que sur le réseau local (segment L2).
*   Elle est bruyante et facilement détectable par des outils de supervision réseau (ex: détection de pools d'adresses épuisés, détection de plusieurs réponses DHCP).
*   Elle est inefficace contre le trafic chiffré (HTTPS, VPN). L'attaquant voit les flux mais pas le contenu.

##### **18) Quel type d'attaque est réalisé ici ?**
**Réponse :** C'est une attaque en deux temps :
1.  **DHCP Starvation (Déni de Service)**.
2.  **DHCP Spoofing** menant à une attaque **Man-in-the-Middle (MITM)**.

##### **19) Comment se protéger ?**
**Réponse :** La solution la plus efficace est d'activer le **DHCP Snooping** sur le commutateur. Cette fonctionnalité inspecte les messages DHCP et ne fait confiance qu'aux ports explicitement configurés (celui connecté au vrai serveur RT-01). Toutes les réponses DHCP provenant de ports non fiables (comme celui de ROGUE-01) sont bloquées, rendant l'attaque impossible.