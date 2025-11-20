### **Analyse du Contexte du TP**

Ce laboratoire vise à démontrer une vulnérabilité liée au protocole propriétaire de Cisco, le **Cisco Discovery Protocol (CDP)**.

**Le principe de l'attaque CDP Flooding :**
1.  **CDP** est un protocole de couche 2 activé par défaut sur tous les équipements Cisco. Il permet à un appareil de découvrir des informations sur les équipements Cisco directement connectés (voisins), comme leur nom d'hôte, leur modèle, la version de leur système d'exploitation (IOS), et leurs adresses IP. C'est très utile pour les administrateurs réseau.
2.  Lorsqu'un équipement Cisco reçoit un paquet CDP, il le traite et stocke les informations dans une table en mémoire (la table des voisins CDP).
3.  Le traitement de chaque paquet CDP consomme des ressources CPU, et le stockage de l'information consomme de la mémoire.
4.  L'attaque **CDP Flooding** consiste à forger et envoyer des milliers de paquets CDP avec des informations de voisins factices à un équipement Cisco (ici, le switch SW-01).
5.  L'équipement cible est alors submergé :
    *   Sa table de voisins CDP se remplit jusqu'à saturation.
    *   Son processeur (CPU) est surchargé par le traitement de ce flot incessant de paquets.
6.  Le résultat est une attaque par **Déni de Service (DoS)** : l'équipement peut devenir très lent, instable, ou même redémarrer.

---

### **Marche à Suivre et Réponses aux Questions**

#### **1) Vérifiez la connectivité de RED-01 en générant du trafic vers Internet.**
**Marche à suivre :**
Depuis la machine RED-01, ouvrez un terminal et lancez un ping vers une adresse externe pour confirmer que la configuration réseau de base est fonctionnelle.
```bash
# Sur RED-01
ping 8.8.8.8
```
Le ping doit réussir.

#### **2) Lancez une capture Wireshark sur le lien du conteneur RED-01.**
**Marche à suivre :**
Dans GNS3, faites un clic droit sur le lien qui relie RED-01 à SW-01 et sélectionnez "Start capture". Wireshark se lancera. Laissez-le tourner en arrière-plan. Vous devriez déjà voir des paquets CDP périodiques envoyés par SW-01.

#### **3) En utilisant yersinia (via le mode CDP) envoyer un paquet CDP et attendez quelques instants.**
Cette étape est une phase de reconnaissance. Yersinia va écouter les paquets CDP existants pour afficher les informations des voisins.
**Marche à suivre :**
1.  Sur RED-01, lancez Yersinia en mode graphique :
    ```bash
    # Sur RED-01
    yersinia -G
    ```
2.  Dans l'interface de Yersinia, sélectionnez l'interface (`eth0`), puis dans le menu de gauche, cliquez sur "CDP".
3.  Yersinia va automatiquement commencer à écouter et affichera les informations du voisin qu'il détecte : le switch SW-01.

#### **4) Que pouvez-vous déduire des informations ?**
**Réponse :**
En observant la sortie de Yersinia ou les paquets CDP dans Wireshark, vous pouvez déduire des informations critiques sur l'équipement voisin (SW-01) :
*   **Device ID :** Le nom d'hôte du switch (ex: "SW-01").
*   **Platform :** Le modèle matériel (ex: "cisco Catalyst 2960").
*   **Capabilities :** S'il s'agit d'un routeur, d'un switch, etc.
*   **Software :** La version exacte de l'IOS Cisco.
*   **Port ID :** Le port du switch sur lequel vous êtes connecté (ex: "GigabitEthernet0/2").
*   **IP Address :** L'adresse IP de management du switch.

Ces informations sont extrêmement précieuses pour un attaquant qui peut alors rechercher des vulnérabilités connues pour la version spécifique de l'IOS identifiée.

#### **5) Réalisez une attaque de type CDP flooding.**
**Marche à suivre :**
1.  Dans la fenêtre de Yersinia, cliquez sur le bouton "Launch attack".
2.  Sélectionnez l'onglet "CDP".
3.  Cochez la case **"flooding CDP table"** (option 1 dans le panneau d'attaque).
4.  Cliquez sur "OK" pour démarrer l'attaque. Laissez-la tourner.

#### **6) Que pouvez-vous déduire des commandes `show processes cpu history` et `sh cdp neighbors`?**
**Marche à suivre :**
Pendant que l'attaque de Yersinia est en cours, connectez-vous rapidement à la console du switch SW-01 et exécutez ces deux commandes.
```cli
# Sur SW-01
show processes cpu history
show cdp neighbors
```
**Analyse et déduction :**
*   **`show processes cpu history` :** Vous verrez un graphique montrant que **l'utilisation du CPU a grimpé en flèche pour atteindre 99% ou 100%**. Cela prouve que le switch est submergé et n'a plus de ressources pour effectuer ses tâches normales. C'est le symptôme direct du déni de service.
*   **`show cdp neighbors` :** La sortie de cette commande sera une très longue liste de **centaines ou de milliers de faux voisins**, tous générés par Yersinia. Cela montre que la table CDP en mémoire est complètement saturée. La console du switch peut même devenir très lente et difficile à utiliser.

#### **7) Quelles sont les limitations de cette technique ?**
**Réponse :**
*   **Spécifique à Cisco :** L'attaque ne fonctionne que contre les appareils utilisant CDP, qui est un protocole propriétaire de Cisco. Elle est inefficace contre les équipements d'autres marques (qui utilisent souvent LLDP, un protocole standard qui peut être sujet à des attaques similaires).
*   **Réseau Local Uniquement :** CDP est un protocole de couche 2 qui ne traverse pas les routeurs. L'attaquant doit donc être sur le même segment de réseau local que sa cible.
*   **Facilement détectable :** L'attaque est très "bruyante". Un pic de CPU à 100% est une alerte immédiate pour tout système de supervision réseau.

#### **8) Quel type d'attaque est réalisé ici ?**
**Réponse :**
Il s'agit d'une attaque de **Déni de Service (DoS)** par épuisement de ressources (CPU et mémoire).

#### **9) Comment se protéger ?**
**Réponse :**
La protection est simple et relève des bonnes pratiques de sécurisation. Comme le suggère la diapositive, il faut désactiver CDP là où il n'est pas nécessaire.

1.  **Désactivation Globale (méthode radicale) :**
    ```cli
    # Sur SW-01
    configure terminal
    no cdp run
    ```
2.  **Désactivation par Interface (méthode recommandée) :** C'est la meilleure approche. On désactive CDP uniquement sur les ports qui ne sont pas connectés à d'autres équipements réseau Cisco (comme les ports d'accès où sont branchés les postes utilisateurs).
    ```cli
    # Sur SW-01
    configure terminal
    interface GigabitEthernet0/2  ! Le port où est connecté l'attaquant RED-01
     no cdp enable
    end
    ```

En appliquant cette configuration, le switch ignorera tout simplement les paquets CDP reçus sur ce port, rendant l'attaque de Yersinia totalement inefficace.