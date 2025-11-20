```markdown
# Attaque CDP Flooding — Synthèse du TP

## 1. Objectif
Démontrer comment un équipement Cisco peut subir un Déni de Service en étant submergé par des paquets CDP falsifiés.

---

## 2. Rappel rapide sur CDP et l’attaque
- CDP est activé par défaut sur les équipements Cisco et diffuse des informations détaillées sur les voisins.
- Chaque paquet CDP reçu consomme CPU et mémoire.
- Le CDP Flooding consiste à envoyer un grand nombre de paquets CDP falsifiés pour saturer la table CDP et épuiser les ressources du switch.
- Résultat : ralentissements importants, instabilité, voire redémarrage.

---

## 3. Vérification de la connectivité (RED-01)

```

ping 8.8.8.8

```

La connectivité doit être fonctionnelle avant de lancer l’attaque.

---

## 4. Capture Wireshark
Démarrer une capture sur le lien entre RED-01 et SW-01.  
Les paquets CDP périodiques de SW-01 devraient déjà apparaître.

---

## 5. Reconnaissance CDP via Yersinia

```

yersinia -G

```

- Interface : eth0  
- Menu : CDP  
- Yersinia détecte automatiquement SW-01 et affiche ses informations.

### Informations observables
- Nom du switch  
- Modèle et capacités  
- Version IOS  
- Port d’attachement  
- Adresse IP de management  

Ces données permettent d’identifier précisément l’équipement et ses éventuelles vulnérabilités.

---

## 6. Lancement du CDP Flooding
Dans Yersinia :

- Launch attack  
- CDP  
- flooding CDP table  
- OK

Yersinia commence à envoyer des milliers de faux paquets CDP.

---

## 7. Analyse côté switch

```

show processes cpu history
show cdp neighbors

```

### CPU
- Utilisation montant souvent à 99–100%.  
- Symptomatique d’un DoS dû au traitement massif des paquets CDP.

### Table CDP
- Contient des centaines ou milliers de faux voisins.  
- La console peut devenir lente et difficile à utiliser.

---

## 8. Limitations de l’attaque
- Fonctionne uniquement contre des équipements Cisco utilisant CDP.  
- L’attaquant doit être sur le même segment réseau (L2).  
- Très visible dans les systèmes de supervision (CPU anormalement élevé).

---

## 9. Nature de l’attaque
Déni de Service par saturation CPU/mémoire.

---

## 10. Contre-mesures

### Désactivation globale (rarement recommandée)
```

no cdp run

```

### Désactivation par interface (méthode recommandée)
À appliquer sur les ports d’accès, là où CDP n’est pas utile :

```

interface GigabitEthernet0/2
no cdp enable

```

---

## Conclusion
Le CDP Flooding montre qu’un protocole d’administration peut devenir une surface d’attaque si laissé activé sans nécessité. Désactiver CDP sur les ports non nécessaires suffit à neutraliser cette attaque.
```
