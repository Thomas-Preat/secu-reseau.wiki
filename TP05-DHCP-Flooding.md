# TP – DHCP Starvation & Rogue DHCP Server

## Analyse du contexte

Le TP illustre une attaque en deux étapes :

1. **DHCP Starvation**
   L’attaquant (RED-01) envoie massivement des `DHCP DISCOVER` avec des MAC aléatoires pour remplir totalement le pool DHCP de RT-01, empêchant les clients légitimes d’obtenir une adresse.

2. **Rogue DHCP Server**
   Une fois le serveur légitime neutralisé, l’attaquant lance son propre serveur DHCP (ROGUE-01) et fournit de fausses configurations réseau, notamment une passerelle frauduleuse, permettant l'interception du trafic.

---

# Phase 1 — DHCP Starvation

## 1) Vérification de la connectivité de RED-01

```bash
ip a
ping 8.8.8.8
```

RED-01 doit disposer d’une IP valide et joindre Internet.

---

## 2) Affichage des binding DHCP

```cli
show ip dhcp binding
```

Affiche les réservations DHCP actuellement attribuées.

---

## 3) Réalisation de l’attaque (Yersinia)

1. Lancer Yersinia :

   ```bash
   yersinia -G
   ```
2. Onglet **DHCP** → activer **sending DISCOVER packet**.
3. Laisser tourner quelques secondes puis arrêter l’attaque.
4. Vérifier à nouveau :

   ```cli
   show ip dhcp binding
   ```

Le pool est saturé par des MAC aléatoires.

---

## 4) Analyse CPU + Wireshark

* **CPU** : pic visible sur RT-01 lors du traitement des nombreuses requêtes.
* **Wireshark** : rafales de `DHCP DISCOVER` avec MAC aléatoires. (Pas observable sur CML)

---

## 5) Type de requête utilisée

`DHCP DISCOVER` — indispensable pour forcer le serveur à réserver une IP à chaque demande.

---

## 6) Différence entre paquet légitime et paquet d’attaque

* Paquet légitime → MAC réelle.
* Paquet d’attaque → MAC aléatoire et générée artificiellement.

---

## 7) Type d’attaque

**DHCP Starvation**, forme de **DoS**.

---

# Phase 2 — Rogue DHCP Server

## 8) Redémarrage de PC-02

Le serveur légitime étant saturé, PC-02 ne reçoit aucune IP → obtient une adresse APIPA (169.254.x.x).

---

## 9) Protection

* **Port Security** (limiter le nombre de MAC par port).
* **DHCP Snooping** avec limitation de débit → contre-mesure efficace.

---

## 10) Comportement d’un réseau avec plusieurs serveurs DHCP

Le client accepte la **première** offre reçue.
L’attaquant prend l’avantage en saturant le serveur légitime.

---

## 11) Configuration nécessaire du serveur ROGUE-01

Le serveur DHCP malveillant doit fournir :

* une plage IP (ex : 10.1.0.101-150)
* le masque correct
* **RED-01 comme passerelle** (ex : 10.1.0.100)
* un DNS fonctionnel

---

## 12) Démarrage du serveur Rogue

Activer simplement le service DHCP sur ROGUE-01.

---

## 13) Redémarrage d’IT-01

* IT-01 reçoit une IP du serveur pirate.
* Passerelle = 10.1.0.100 (RED-01).
* Pas d’accès Internet, car RED-01 ne route rien → trafic supprimé.

---

## 14) Activation du forwarding + interception

Activer le routage sur RED-01 :

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

Résultat :

* IT-01 retrouve un accès Internet.
* Wireshark (Pas sur CML) sur RED-01 montre le trafic clair de IT-01 → interception réussie.

---

## 15) Utilité des options Yersinia (attaque DHCP)

* **sending DISCOVER** : saturer le pool.
* **sending RELEASE** : forcer des clients à libérer leurs IP.
* **rogue DHCP server** : créer un faux serveur DHCP intégré.

---

## 17) Limitations

* Fonctionne uniquement en L2.
* Bruyant et détectable via monitoring.
* Inefficace sur trafic chiffré (HTTPS, VPN).

---

## 18) Type d’attaque

1. **DoS par DHCP Starvation**
2. **DHCP Spoofing** → **Man-in-the-Middle**

---

## 19) Protection recommandée

**DHCP Snooping**, qui filtre les réponses DHCP et n’autorise que celles venant des ports de confiance.