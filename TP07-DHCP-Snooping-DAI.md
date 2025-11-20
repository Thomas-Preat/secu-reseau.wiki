# TP – DHCP Snooping & Dynamic ARP Inspection (DAI)

## Partie 1 — DHCP Snooping

### Contexte

Le réseau possède :

* un serveur DHCP légitime (**RT-01**)
* un serveur DHCP malveillant (**ROGUE-01**)

Objectif : empêcher les réponses DHCP venant de ports non fiables.

---

## 1) Activation du DHCP Snooping

```cli
configure terminal
ip dhcp snooping
no ip dhcp snooping information option
ip dhcp snooping vlan 1

interface GigabitEthernet3/3
 ip dhcp snooping trust

interface range GigabitEthernet0/1 - 2
 ip dhcp snooping limit rate 100
end
```

Port de confiance : **G3/3** (vers RT-01).

---

## 2) Le service DHCP de ROGUE-01 est-il actif ?

Oui, mais ses réponses sont bloquées par le switch.

---

## 3) Pourquoi les clients ne l’utilisent-ils plus ?

Les réponses DHCP venant d’un port non fiable sont supprimées.

---

## 4) Libération des baux DHCP

```cli
enable
clear ip dhcp binding *
```

---

## 5) Fonctionnement

* Ports **trusted** : serveurs DHCP légitimes.
* Ports **untrusted** : clients + serveurs non autorisés.
  Le switch bloque les réponses DHCP sur les ports non fiables.

---

## 6) Rôle de `no ip dhcp snooping information option`

Supprime l’Option 82 pour éviter l’incompatibilité avec certains serveurs DHCP.

---

## 7) Rôle de `ip dhcp snooping limit rate`

Limite les paquets DHCP/s pour éviter les attaques DoS.

---

## 8) Analyse des commandes

```cli
show ip dhcp snooping
show ip dhcp snooping binding
```

* Affiche ports de confiance, VLAN protégés.
* Montre la table IP/MAC/Port des clients légitimes (binding table).

---

## 9) Limitations

* Ne protège pas les IP statiques.
* Charge CPU supplémentaire.
* Gestion complexe à grande échelle.

---

# Partie 2 — Dynamic ARP Inspection (DAI)

## Contexte

DAI vérifie que chaque ARP correspond à une entrée valide de la table DHCP Snooping.
Bloque l’ARP Spoofing.

---

## 1) Activation du DAI

```cli
configure terminal
ip arp inspection vlan 1

interface GigabitEthernet3/3
 ip arp inspection trust
end
```

---

## 2) Rôle

* Activation du DAI sur VLAN 1.
* Port de confiance : G3/3 (routeur).

---

## 3) Reset de l'interface de RED-01

```cli
interface GigabitEthernet0/2
 shutdown
 no shutdown
```

---

## 4) Vérification

RED-01 peut joindre la passerelle → DAI valide ses ARP (car entrée DHCP légitime).

---

## 5) ccc

Non pertinent.

---

## 6) Autorisation d’une machine en IP statique

### Création d’une ARP ACL

```cli
configure terminal

arp access-list MAC_ALLOWED_VLAN1
 permit ip host 10.1.0.20 mac host <mac_red01>

ip arp inspection filter MAC_ALLOWED_VLAN1 vlan 1
end
```

---

## 7) Rôle

* ACL ARP : autorise IP/MAC statique.
* Filtre appliqué au DAI : complète la base DHCP Snooping.

---

## 8) Résultat

RED-01 retrouve sa connectivité.
DAI protège les IP DHCP et les IP statiques autorisées.