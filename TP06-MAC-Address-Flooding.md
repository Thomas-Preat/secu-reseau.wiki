### **Analyse du Contexte du TP**

Ce laboratoire vise à vous faire comprendre et mettre en pratique une attaque de type "MAC Address Flooding". L'objectif de l'attaquant (la machine RED-01) est de saturer la table d'adresses MAC du commutateur (SW-01).

**Le principe de l'attaque est le suivant :**

1. Un commutateur réseau (switch) apprend les adresses MAC des appareils connectés à chacun de ses ports et les stocke dans une table (appelée table CAM).
2. Cette table a une taille limitée (dans l'exemple, un Catalyst 2960 peut en stocker 8192).
3. L'attaque consiste à envoyer au commutateur un très grand nombre de trames Ethernet avec des adresses MAC source différentes et factices.
4. Le commutateur remplit sa table CAM avec ces fausses adresses jusqu'à saturation.
5. Une fois la table pleine, le commutateur ne sait plus à quel port est associé une adresse MAC. Il entre alors en mode "fail-open" et se comporte comme un concentrateur (hub) : il diffuse toutes les trames qu'il reçoit sur tous ses ports (sauf celui d'origine).
6. L'attaquant, en se mettant en mode "écoute" (promiscuous mode), peut alors capturer tout le trafic du réseau qui n'était pas pour lui à l'origine.

---

### **Marche à Suivre et Réponses aux Questions**

Voici la procédure détaillée pour réaliser le laboratoire dans GNS3.

#### **1) Vérifiez la connectivité de RED-01.**

**Marche à suivre :**
Depuis la machine RED-01 (généralement une machine Kali Linux ou similaire), ouvrez un terminal et vérifiez que vous obtenez bien une adresse IP du serveur DHCP (qui est sur RT-01).

```bash
# Sur RED-01
ip a
```

Vous devriez voir une adresse IP dans la plage 10.1.0.51-99. Ensuite, testez la connectivité en envoyant un ping à la passerelle (le routeur RT-01) et à la machine IT-01 (qui devrait avoir l'adresse 10.1.0.1 si elle est configurée manuellement, ou une autre adresse DHCP).

```bash
# Sur RED-01
ping 10.1.0.254  # Ping vers la passerelle (RT-01)
ping <adresse_IP_de_IT-01> # Ping vers l'autre machine
```

La connectivité doit être fonctionnelle.

#### **2) Affichez la table d'adresses MAC du commutateur SW-01 via la commande `sh mac-address-table dynamic`.**

**Marche à suivre :**
Connectez-vous à la console du commutateur SW-01 dans GNS3. Exécutez la commande suivante :

```cli
# Sur SW-01
enable
show mac-address-table dynamic
```

**Réponse attendue :**
Vous devriez voir les adresses MAC des machines IT-01 et RED-01, associées aux ports sur lesquels elles sont connectées (respectivement G0/1 et G0/2). Vous pourriez aussi voir l'adresse MAC du routeur sur le port G3/3. La table ne contiendra que quelques entrées légitimes.

#### **3) La commande `sh mac-address table count` permet d'afficher le nombre d'adresse MAC enregistré.**

**Marche à suivre :**
Sur le commutateur SW-01, exécutez cette commande :

```cli
# Sur SW-01
show mac-address-table count
```

**Réponse attendue :**
Le nombre affiché sera très faible, correspondant aux quelques appareils connectés au réseau (probablement 2 ou 3).

#### **4) En utilisant `macof` (via le mode DHCP) réalisez une tentative d'attaque de type DHCP Starvation.**

**Marche à suivre :**
Sur la machine attaquante RED-01, ouvrez un terminal et lancez l'outil `macof`. `macof` fait partie de la suite d'outils `dsniff`.

```bash
# Sur RED-01
macof -i eth0
```

* `-i eth0` spécifie l'interface réseau à utiliser.

`macof` va immédiatement commencer à générer et envoyer des milliers de trames avec des adresses MAC source aléatoires.

**Pendant que l'attaque tourne :**
Ré-exécutez rapidement les commandes sur le switch SW-01 :

```cli
# Sur SW-01
show mac-address-table dynamic
show mac-address-table count
```

Vous verrez la table se remplir à une vitesse fulgurante avec des milliers d'adresses MAC aléatoires, jusqu'à atteindre sa limite.

#### **5) Qu'est-ce qui différencie une trame légitime d'une autre ?**

**Réponse :**
Une trame légitime contient l'adresse MAC source réelle de l'équipement qui l'a émise. Lors de l'attaque `macof`, les trames illégitimes contiennent des adresses MAC source qui sont générées de manière complètement aléatoire et ne correspondent à aucun appareil physique existant sur le réseau.

#### **6) Quel type d'attaque est réalisé ici ?**

**Réponse :**
Deux attaques sont réalisées simultanément :

1. **MAC Address Flooding (Inondation d'adresses MAC)** : C'est l'attaque principale qui vise à saturer la table CAM du commutateur pour le forcer à agir comme un hub.
2. **DHCP Starvation (Épuisement des adresses DHCP)** : En envoyant de nombreuses requêtes DHCP avec des adresses MAC usurpées, l'attaquant épuise rapidement toutes les adresses IP disponibles dans le pool du serveur DHCP (le scope 51-99 sur RT-01). Cela empêche les nouveaux utilisateurs légitimes de se connecter au réseau.

#### **7) Comment se protéger ?**

**Réponse :**
La principale contre-mesure pour se protéger contre l'inondation d'adresses MAC est la fonctionnalité de **sécurité des ports (Port Security)** sur le commutateur.

**Marche à suivre pour configurer la protection :**
Vous pouvez configurer `port-security` sur les ports d'accès du commutateur (ici, G0/1 et G0/2) pour limiter le nombre d'adresses MAC autorisées sur chaque port.

Voici un exemple de configuration sur le port G0/2 (où est connecté l'attaquant) :

```cli
# Sur SW-01
configure terminal
interface GigabitEthernet0/2
  switchport mode access
  switchport port-security          ! Active la sécurité sur le port
  switchport port-security maximum 1  ! N'autorise qu'une seule adresse MAC
  switchport port-security violation shutdown ! En cas de violation, éteint le port
  switchport port-security mac-address sticky ! Apprend dynamiquement la première MAC et la rend "collante"
end
```

**Explication de la protection :**

* `maximum 1` : Le port n'apprendra que l'adresse MAC du premier appareil qui s'y connecte.
* `violation shutdown` : Si une deuxième adresse MAC (comme celles envoyées par `macof`) apparaît sur le port, celui-ci se mettra en état "err-disabled" (désactivé pour erreur), bloquant ainsi l'attaque immédiatement.
* `mac-address sticky` : Cette commande convertit les adresses MAC apprises dynamiquement en adresses sécurisées et les ajoute à la configuration en cours.

En mettant en place cette configuration, vous pourrez relancer l'attaque depuis RED-01 et constater que le port G0/2 du switch se désactive, neutralisant ainsi la tentative.
