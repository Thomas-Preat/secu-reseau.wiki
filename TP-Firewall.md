### **Documentation : Laboratoire Firewall pfSense**

#### **Objectif**

Ce document détaille la configuration d'un pare-feu pfSense pour segmenter un réseau en deux zones distinctes : une zone pour les utilisateurs internes (IT) et une zone pour les invités (GUEST). L'objectif est de fournir un accès contrôlé à Internet pour la zone GUEST tout en l'isolant complètement du réseau IT.

### **Étape 1 : Configuration Initiale de pfSense (via la Console)**

La première étape consiste à configurer les interfaces réseau de base du pfSense directement depuis sa console.

1. **Lancer l'option 1 "Assign Interfaces"** et s'assurer que les interfaces physiques (`em0`, `em1`, `em2`) correspondent bien à WAN, LAN, et OPT1.
2. **Lancer l'option 2 "Set interface(s) IP address"** pour configurer chaque interface (en IPv4 uniquement) :
    * **WAN (em0) :**
        * Configurer en **DHCP**.
    * **LAN (em1) :**
        * Adresse IP statique : `10.1.0.254`
        * Masque de sous-réseau : `24`
        * Activer le serveur DHCP sur cette interface.
        * Plage DHCP : `10.1.0.50` à `10.1.0.100`
    * **OPT1 (em2) :**
        * Adresse IP statique : `10.1.100.254`
        * Masque de sous-réseau : `24`
        * Activer le serveur DHCP sur cette interface.
        * Plage DHCP : `10.1.100.50` à `10.1.100.100`

### **Étape 2 : Configuration des Commutateurs (Switches)**

Les switches assurent la connectivité de couche 2 pour chaque zone. Ils ont besoin d'une configuration de base pour l'administration.

#### **Configuration de SW-1 (Zone IT)**

```cli
hostname SW-1
ip domain-name formation.lab
no ip routing

! Configuration de l'interface de management
interface Vlan1
 ip address 10.1.0.241 255.255.255.0
 no shutdown
exit

! Définir la passerelle par défaut pour que le switch puisse atteindre d'autres réseaux
ip default-gateway 10.1.0.254
```

#### **Configuration de SW-2 (Zone GUEST)**

```cli
hostname SW-2
ip domain-name formation.lab
no ip routing

! Configuration de l'interface de management
interface Vlan1
 ip address 10.1.100.241 255.255.255.0
 no shutdown
exit

! Définir la passerelle par défaut
ip default-gateway 10.1.100.254
```

**Note :** À ce stade, un ping depuis SW-2 vers l'extérieur (`1.1.1.1`) échouera. C'est normal, car aucune règle de pare-feu n'autorise encore le trafic à traverser depuis la zone GUEST.

### **Étape 3 : Configuration de Base de pfSense (Interface Web)**

1. **Connexion :** Depuis la machine **PC-01** (qui a reçu une IP du DHCP de la zone IT), ouvrez un navigateur et allez à l'adresse `https://10.1.0.254`.
    * Utilisateur : `admin`
    * Mot de passe : `pfsense`
2. **Setup Wizard :** Suivez l'assistant de configuration. Il est recommandé de changer le mot de passe `admin` à cette étape.
3. **Renommer les Interfaces :** Pour plus de clarté, allez dans **Interfaces > Assignments** et renommez les interfaces :
    * LAN -> `IT_IF`
    * OPT1 -> `GUEST_IF`
4. **Mise à jour :** Allez dans **System > Update**. Mettez à jour pfSense vers la dernière version stable (par exemple, de 2.6.0 à 2.7.0).

### **Étape 4 : Configuration des Règles du Pare-feu**

C'est ici que nous allons appliquer les politiques de sécurité définies dans le schéma.

#### **1. Création des Alias**

Les alias permettent de rendre les règles plus lisibles et faciles à maintenir. Allez dans **Firewall > Aliases**.

Créez les alias suivants :

* **IT_Network** : `Type: Network`, `Network: 10.1.0.0/24`
* **GUEST_Network** : `Type: Network`, `Network: 10.1.100.0/24`
* **DNS_External** : `Type: Host`, `IP: 1.1.1.1`

#### **2. Règles pour l'Interface IT (IT_IF)**

Allez dans **Firewall > Rules > IT_IF**. Par défaut, pfSense crée une règle "allow all" pour le LAN.

* **Nettoyage :** Supprimez la règle par défaut qui autorise le trafic IPv6 si vous ne l'utilisez pas.
* La règle par défaut "Default allow LAN to any rule" autorise tout le trafic IPv4 sortant, ce qui est suffisant pour cette zone.

![Règles par défaut pour IT](https://github.com/user-attachments/assets/00edb696-2ec4-4d62-8968-c368915c2d79)

#### **3. Règles pour l'Interface GUEST (GUEST_IF)**

Allez dans **Firewall > Rules > GUEST_IF**. Par défaut, cette interface n'a aucune règle, donc tout le trafic est bloqué. Nous allons ajouter des règles pour autoriser explicitement ce qui est permis.

**Règle 1 : Autoriser le DNS**
Cette règle permet aux clients GUEST d'interroger le résolveur DNS du pfSense et le DNS externe (1.1.1.1).

| Champ | Valeur |
| :--- | :--- |
| Action | Pass |
| Interface | GUEST_IF |
| Protocol | TCP/UDP |
| Source | Alias: `GUEST_Network` |
| Destination | `This Firewall` (pour le DNS interne) |
| Destination Port | DNS (53) |

*Cliquez sur "Add another destination" pour ajouter la seconde destination :*

| Champ | Valeur |
| :--- | :--- |
| Destination | Alias: `DNS_External` |
| Destination Port | DNS (53) |
| Description | `Allow GUEST DNS to Firewall and External` |

**Règle 2 : Autoriser le trafic Web**
Cette règle permet l'accès à Internet via HTTP et HTTPS.

| Champ | Valeur |
| :--- | :--- |
| Action | Pass |
| Interface | GUEST_IF |
| Protocol | TCP |
| Source | Alias: `GUEST_Network` |
| Destination | Any |
| Destination Port | HTTP (80), HTTPS (443) |
| Description | `Allow GUEST to Web` |

**Règle 3 : Autoriser le trafic Mail**
Cette règle permet l'utilisation des clients mail standards.

| Champ | Valeur |
| :--- | :--- |
| Action | Pass |
| Interface | GUEST_IF |
| Protocol | TCP |
| Source | Alias: `GUEST_Network` |
| Destination | Any |
| Destination Port | SMTP (25), SMTPS (465), IMAP (143), IMAPS (993) |
| Description | `Allow GUEST to Mail` |

**Politique "No Access to IT" :**
La politique la plus importante est d'empêcher les invités d'accéder au réseau IT. Cette politique est appliquée par **l'absence d'une règle l'autorisant**. Comme toutes les règles sur une interface sont évaluées de haut en bas, et qu'il y a une règle invisible "deny all" à la fin, tout trafic qui ne correspond pas aux règles ci-dessus (y compris le trafic vers `IT_Network`) sera automatiquement bloqué.

### **Étape 5 : Vérification Finale (Tests sans ICMP)**

Pour valider la configuration, nous allons effectuer des tests qui utilisent les protocoles et les ports que nous avons spécifiquement autorisés (DNS, HTTP/S), tout en vérifiant que l'accès aux zones restreintes est bien bloqué.

#### **1. Vérification depuis le Client GUEST-01**

Ces tests valident que la zone GUEST a un accès limité à Internet et est bien isolée du réseau IT.

* **A. Obtention de l'adresse IP**
  * **Action :** Ouvrez un terminal sur GUEST-01 et tapez `ip a`.
  * **Résultat attendu :** La machine doit avoir reçu une adresse IP dans la plage configurée (par exemple, `10.1.100.50`). C'est la preuve que le service DHCP du pfSense pour la zone GUEST fonctionne.

* **B. Test de la règle DNS**
  * **Action :** Dans le terminal, utilisez l'outil `dig` pour tenter de résoudre un nom de domaine.

    ```bash
    dig google.com
    ```

  * **Résultat attendu :** Vous devez recevoir une réponse avec les adresses IP de google.com. Ce succès prouve que :
        1. Le client peut communiquer avec le résolveur DNS de pfSense.
        2. pfSense peut relayer la requête vers un DNS externe (comme `1.1.1.1`).
        3. La règle autorisant le port 53 (DNS) fonctionne parfaitement.

* **C. Test de la règle Web (HTTP/HTTPS)**
  * **Action :** Ouvrez un navigateur web sur GUEST-01 et essayez d'accéder à un site sécurisé comme `https://www.google.com`.
  * **Résultat attendu :** La page doit se charger correctement. C'est la preuve que la règle autorisant les ports 80 (HTTP) et 443 (HTTPS) est efficace.

* **D. Test de l'isolation (Interdiction d'accès à IT)**
  * **Action :** Essayez d'accéder à une ressource du réseau IT. Le test le plus pertinent est de tenter d'atteindre l'interface d'administration de pfSense sur son côté IT. Ouvrez un navigateur et allez à `https://10.1.0.254`.
  * **Résultat attendu :** La connexion doit échouer par un **timeout**. Le navigateur ne parviendra jamais à établir une connexion. Cet échec est un **succès de configuration**, car il prouve que le pare-feu bloque bien le trafic initié depuis la zone GUEST vers la zone IT, appliquant ainsi notre politique de sécurité.

#### **2. Vérification depuis le Client PC-01 (Zone IT)**

Ces tests confirment que la zone IT dispose d'un accès complet et non restreint.

* **A. Obtention de l'adresse IP**
  * **Action :** Sur PC-01, vérifiez l'adresse IP avec `ip a` ou `ipconfig`.
  * **Résultat attendu :** L'adresse doit être dans la plage IT (par exemple, `10.1.0.50`).

* **B. Test de la connectivité complète**
  * **Action :** Puisque la règle par défaut pour l'interface IT est "allow all", tous les protocoles doivent fonctionner.
        1. **Ping :** Lancez un `ping 1.1.1.1`. Il doit réussir.
        2. **DNS :** Utilisez `nslookup google.com`. Il doit réussir.
        3. **Web :** Accédez à n'importe quel site web. Il doit se charger.
  * **Résultat attendu :** Tous les tests doivent réussir, confirmant que le réseau IT a un accès total à Internet, conformément à sa règle de pare-feu.
