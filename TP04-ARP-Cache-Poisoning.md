### **Analyse du Contexte du TP**

Ce laboratoire a pour but de vous montrer comment un attaquant (RED-01) sur un réseau local peut intercepter tout le trafic entre une victime (IT-01) et le routeur (RT-01), et donc Internet.

**Le principe de l'attaque ARP Poisoning :**
1.  Le protocole ARP (Address Resolution Protocol) est utilisé par les machines pour faire correspondre une adresse IP (logique, Niveau 3) à une adresse MAC (physique, Niveau 2) sur un réseau local.
2.  Quand IT-01 veut parler à RT-01, il demande "Qui a l'IP 10.1.0.254 ?". RT-01 répond avec son adresse MAC. Cette correspondance est stockée dans un "cache ARP" sur IT-01.
3.  Le protocole ARP est "sans état" et n'a pas de mécanisme de sécurité. N'importe qui peut envoyer une réponse ARP, même si personne n'a posé de question.
4.  L'attaque consiste pour RED-01 (l'attaquant) à envoyer continuellement de fausses réponses ARP à la fois à la victime et au routeur :
    *   À IT-01, il dit : "Je suis 10.1.0.254 (le routeur)".
    *   À RT-01, il dit : "Je suis 10.1.0.1 (la victime)".
5.  Les caches ARP de la victime et du routeur sont alors "empoisonnés". Tout le trafic entre eux passe désormais par l'attaquant (RED-01), qui peut l'écouter et le relayer.

---

### **Marche à Suivre et Réponses aux Questions**

Voici la procédure pour réaliser l'attaque dans GNS3.

#### **1) Vérifiez la connectivité de IT-01 et de RED-01 en générant du trafic vers Internet.**
**Marche à suivre :**
*   Sur IT-01, ouvrez un terminal et lancez un ping vers une adresse externe :
    ```bash
    # Sur IT-01
    ping 8.8.8.8
    ```
*   Sur RED-01, faites de même :
    ```bash
    # Sur RED-01
    ping 8.8.8.8
    ```
Les deux pings doivent fonctionner. Cela confirme que le réseau est opérationnel avant l'attaque.

#### **2) Affichez et analysez les tables arp de IT-01, RED-01 et de RT-01.**
**Marche à suivre :**
*   Sur IT-01 et RED-01 :
    ```bash
    # Sur IT-01 et RED-01
    arp -n
    ```
*   Sur le routeur RT-01 (console Cisco) :
    ```cli
    # Sur RT-01
    show ip arp
    ```
**Analyse attendue :**
À ce stade, toutes les correspondances IP-MAC sont correctes. La table ARP de IT-01 montrera l'adresse MAC réelle du routeur RT-01 pour l'IP 10.1.0.254. De même, la table de RT-01 montrera la véritable MAC de IT-01 pour l'IP 10.1.0.1.

#### **3) Dans un fonctionnement standard quel trafic peut être intercepté par un terminal ?**
**Réponse :**
Dans un réseau commuté (avec un switch), un terminal ne peut intercepter que trois types de trafic :
1.  Le trafic qui lui est directement destiné (unicast).
2.  Le trafic de diffusion (broadcast) envoyé à toutes les machines du réseau.
3.  Le trafic de multidiffusion (multicast) auquel il s'est abonné.
Il ne peut **pas** voir le trafic échangé entre deux autres machines (comme entre IT-01 et RT-01).

#### **4) Activez l'IPv4 forwarding sur IT-01.**
**Correction importante :** La diapositive contient une erreur. Le forwarding doit être activé sur la machine de **l'attaquant (RED-01)**, et non sur la victime. C'est ce qui permet à l'attaquant de relayer le trafic intercepté pour que la victime ne perde pas sa connexion Internet.

**Marche à suivre :**
Sur **RED-01**, exécutez la commande suivante en tant que root :
```bash
# Sur RED-01
echo 1 > /proc/sys/net/ipv4/ip_forward
```

#### **5) Utilisez arpspoof sur RED-01 pour intercepter le trafic entre IT-01 et RT-01.**
**Marche à suivre :**
`arpspoof` fait partie de la suite d'outils `dsniff`. Vous devez ouvrir deux terminaux sur RED-01 et lancer une commande dans chacun.

*   **Dans le terminal 1 (empoisonner la victime) :**
    ```bash
    # Sur RED-01
    arpspoof -i eth0 -t 10.1.0.1 10.1.0.254
    ```
    Cette commande dit à la victime (10.1.0.1) que l'adresse MAC du routeur (10.1.0.254) est celle de RED-01.

*   **Dans le terminal 2 (empoisonner le routeur) :**
    ```bash
    # Sur RED-01
    arpspoof -i eth0 -t 10.1.0.254 10.1.0.1
    ```    Cette commande dit au routeur (10.1.0.254) que l'adresse MAC de la victime (10.1.0.1) est celle de RED-01.

Pendant que ces commandes tournent, vous pouvez vérifier à nouveau les tables ARP sur IT-01 et RT-01. Vous verrez que l'adresse MAC de RED-01 apparaît maintenant à la fois pour l'IP 10.1.0.1 et 10.1.0.254. L'attaque est active ! Vous pouvez utiliser un sniffer comme `wireshark` sur RED-01 pour voir le trafic de IT-01.

#### **6) Comparez les deux types d'empoisonnement.**
**Réponse :**
Les deux commandes `arpspoof` réalisent deux empoisonnements complémentaires et nécessaires :
1.  **Empoisonnement du client (IT-01) :** Il redirige le trafic sortant (de IT-01 vers Internet) vers l'attaquant.
2.  **Empoisonnement du routeur (RT-01) :** Il redirige le trafic entrant (d'Internet vers IT-01) vers l'attaquant.

Il est crucial de réaliser les deux pour intercepter la conversation dans les deux sens (aller et retour).

#### **7) Quelles sont les limitations de cette technique ?**
**Réponse :**
*   **Locale uniquement :** L'attaque ne fonctionne que sur le même segment de réseau local (domaine de broadcast). Elle ne peut pas traverser un routeur.
*   **Détectable :** Elle génère un trafic ARP continu et inhabituel qui peut être repéré par des systèmes de détection d'intrusion (IDS) ou des outils comme `arpwatch`.
*   **Contournable :** Elle est inefficace si des contre-mesures sont en place (voir question 9).

#### **8) Quel type d'attaque est réalisé ici ?**
**Réponse :**
Il s'agit d'une attaque de type **Man-in-the-Middle (MITM)**, réalisée grâce à la technique de **l'empoisonnement du cache ARP (ARP Cache Poisoning)**.

#### **9) Comment se protéger ?**
**Réponse :**
Plusieurs solutions existent, la plus robuste étant celle vue dans le TP précédent :
1.  **Dynamic ARP Inspection (DAI) :** C'est la meilleure défense. Le commutateur vérifie la validité de chaque paquet ARP et bloque les paquets frauduleux.
2.  **Utilisation d'entrées ARP statiques :** Configurer manuellement la correspondance IP-MAC du routeur sur les postes clients. C'est très efficace mais lourd à gérer et non scalable.
3.  **Logiciels de détection :** Des outils comme `arpwatch` peuvent surveiller les changements dans les tables ARP et alerter les administrateurs en cas d'activité suspecte.
4.  **Chiffrement :** Utiliser des protocoles sécurisés comme HTTPS, SSH, et des VPNs. Même si le trafic est intercepté, son contenu reste confidentiel car il est chiffré.