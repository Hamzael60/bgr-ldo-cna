# BGR : référence de tension bandgap

Projet Cadence Virtuoso (technologie 180 nm). Référence bandgap en mode courant : un amplificateur d'erreur à un étage (amp_diff) force l'égalité de deux nœuds (m et p) pour générer un courant PTAT, recopié par trois branches PMOS identiques. La tension de sortie additionne une tension PTAT (chute dans R0) et une tension CTAT (Vbe de Q3).

| Paramètre | Valeur |
|---|---|
| Alimentation VDD | 1,8 V (balayage DC jusqu'à 5 V) |
| Tension de sortie Vbgr (simulée) | ≈ 1,20 V (1,2014 V à VDD = 2,53 V) |
| Plage de température testée | −50 °C à 125 °C |
| Variation de Vbgr en température | à calculer (voir section 2.2) |
| Marge de phase | 59,59° à 34,15 MHz |
| Marge de gain | 25,46 dB à 233,4 MHz |

---

## 1. Schémas

### 1.1 Schéma global du BGR

![Schéma du BGR](schematic/shcematic_bgr.png)

| Composant | Valeur | Rôle |
|---|---|---|
| PM0, PM1, PM2 | pmos, W = 10 µm, L = 3 µm, m = 5 | miroir de courant PMOS : trois branches de même courant, grilles reliées à gate_cum |
| NM0, NM1 | nmos, W = 5 µm, L = 3 µm, m = 10 | NM0 monté en diode, grilles communes : les deux branches ont le même Vgs |
| Q0 | npn, m = 1, area 360m | bipolaire de la branche m (monté en diode) |
| Q1, Q2 | npn, m = 9 chacun, area 360m | bipolaires de la branche p, en parallèle (18 au total, soit N = 18, à vérifier) |
| R1 | polyhres, 1,8 kΩ (W = 600 nm, L = 3,01 µm) | convertit la différence de Vbe (ΔVBE) en courant PTAT |
| R0 | polyhres, 13 kΩ (W = 600 nm, L = 22,1 µm) | convertit le courant PTAT en tension PTAT sur la 3e branche |
| Q3 | npn, m = 1, area 360m | bipolaire de la 3e branche, apporte la tension CTAT (Vbe) |
| amp_diff | amplificateur d'erreur à un étage (voir 1.2) | entrées in1 = p (non inverseuse) et in2 = m (inverseuse), sortie gate_cum qui pilote les grilles de PM0, PM1, PM2 |
| PM13, NM2, NM3 | PM13 : pmos W = 1 µm, L = 10 µm, m = 5 ; NM2, NM3 : nmos W = 2 µm, L = 500 nm, m = 10 | circuit de démarrage (à confirmer sur le schéma) |

**Principe de fonctionnement.**

1. L'amplificateur force V(m) = V(p). Les deux branches ont le même courant et le même Vgs sur NM0/NM1, donc la chute dans R1 vaut exactement la différence des Vbe : R1 × I = Vbe(Q0) − Vbe(Q1//Q2) = VT × ln(N).
2. Le courant est donc PTAT : I = VT × ln(N) / R1 ≈ 0,0259 × ln(18) / 1,8 kΩ ≈ 41,6 µA à 27 °C (estimation).
3. La 3e branche (PM2, R0, Q3) recopie ce courant : Vbgr = Vbe(Q3) + R0 × I = Vbe(Q3) + (R0/R1) × VT × ln(N). Le terme PTAT vaut environ 0,54 V, et avec Vbe(Q3) ≈ 0,65 V on trouve ≈ 1,19 V, cohérent avec les 1,20 V simulés.

**Circuit de démarrage.** Tant que les branches ne conduisent pas, le nœud m est bas : PM13 conduit, active NM2, qui tire gate_cum vers le bas et allume les miroirs PMOS. Quand m monte, PM13 se bloque et le circuit se désactive. Sans lui, le courant nul serait un point de fonctionnement stable.

### 1.2 Amplificateur d'erreur amp_diff

![Amplificateur amp_diff](schematic/schematic_pair_diff.png)

Amplificateur à un seul étage : paire différentielle NMOS avec miroir PMOS en charge, qui remplace l'ancien amplificateur à deux étages.

| Composant | Valeur | Rôle |
|---|---|---|
| NM0, NM1 | nmos, W = 2 µm, L = 180 nm, m = 1 | paire différentielle d'entrée (in1 sur NM0, in2 sur NM1) |
| PM1, PM0 | pmos, W = 2 µm, L = 180 nm, m = 1 | miroir de courant servant de charge active : PM1 monté en diode, PM0 recopie le courant vers la sortie |
| NM2 | nmos, W = 2 µm, L = 180 nm, m = 1 | source de courant de queue de la paire |
| NM3 | nmos, W = 2 µm, L = 180 nm, m = 2 | transistor de polarisation monté en diode, miroir de NM2 |
| R0 | polyhres, 20 kΩ (W = 600 nm, L = 34,035 µm) | résistance de polarisation entre VDD et NM3 |
| R1q, C0 | R1q : polyhres, 1,3 kΩ (W = 600 nm, L = 2,16 µm) ; C0 : mimcap, 912 fF, m = 7 | réseau RC en série entre la sortie et VDD, qui intervient dans la compensation de la boucle |

**Fonctionnement.** R0 fixe le courant de polarisation I = (VDD − Vgs de NM3) / 20 kΩ. Le rapport NM2/NM3 = 1/2 donne un courant de queue égal à la moitié de ce courant. Quand in1 monte, plus de courant passe dans PM1, PM0 en recopie davantage vers la sortie et out monte. Quand in2 monte, NM1 absorbe plus de courant et out descend. in1 est donc l'entrée non inverseuse et in2 l'entrée inverseuse, ce qui explique le branchement p sur in1 et m sur in2 dans le BGR (contre-réaction négative).

### 1.3 Banc de test transitoire

Cellule test_trns_BGR : V0 en impulsion de 0 à 1,8 V (temps de montée 20 ps) sur VDD, et C0 = 1 pF sur la sortie bgr.

![Banc de test transitoire](schematic/schimatic_testbensh_trns_bgr.png)

Les simulations DC et de stabilité utilisent la cellule test_ac_bgr. Le balayage en température a été lancé depuis la cellule test_BGR du projet projet_BGR.

---

## 2. Résultats de simulation

### 2.1 Réponse DC : Vbgr en fonction de VDD

![Réponse DC](dc/test_dc_bgr.png)

La courbe rouge en pointillés est VDD (net3), la jaune est la sortie.

- À faible VDD, la sortie suit l'alimentation : le bandgap n'est pas encore polarisé.
- Un léger dépassement apparaît avant la régulation : marqueur M2 à VDD = 1,421 V avec Vout = 1,2613 V (environ 60 mV au-dessus du plateau).
- À partir de VDD ≈ 1,6 V (lecture graphique), la sortie se stabilise sur un plateau. Marqueur M1 : VDD = 2,5254 V, Vout = 1,2014 V.
- Le plateau reste plat jusqu'à 5 V. La régulation de ligne (ΔVout / ΔVDD) est à quantifier avec la calculatrice.

### 2.2 Test en température

![Test en température](temperature/test_temperature_bgr.png)

Balayage de −50 °C à 125 °C. Les trois courbes sont :

- **ctat** (rouge) : tension décroissante, d'environ 0,78 V à −50 °C à environ 0,49 V à 125 °C ;
- **ptat** (jaune) : tension croissante, d'environ 0,36 V à environ 0,71 V ;
- **bgr** (bleu) : leur somme, quasi constante autour de 1,2 V sur toute la plage.

Les courbes ctat et ptat se croisent vers 60 °C à environ 0,6 V. Le coefficient de température de Vbgr est à calculer avec la calculatrice de Virtuoso : TC = (Vmax − Vmin) / (Vmoyen × ΔT), avec ΔT = 175 °C, exprimé en ppm/°C.

### 2.3 Réponse transitoire

![Réponse transitoire](trans/test_trns_bgr.png)

VDD est une impulsion de 0 à 1,8 V de période 4 µs (2 µs à l'état haut, 2 µs à l'état bas).

- Quand VDD monte, Vbgr atteint sa valeur finale : marqueur M1 à 1,14 µs, Vbgr = 1,2021 V, avec un temps de stabilisation inférieur à 0,5 µs (lecture graphique).
- Au premier démarrage, un dépassement atteint environ 1,53 V. Aux démarrages suivants il est plus faible, environ 1,3 V, probablement parce que la sortie part alors d'une valeur résiduelle non nulle au lieu de 0 V.
- Quand VDD retombe à 0 V, Vbgr décroît lentement : 87,1 mV à 3,618 µs (marqueur M2), avec la capacité de 1 pF qui se décharge.

### 2.4 Stabilité (STB)

![Résumé de stabilité](ac/test_stb_bgr.png)

L'analyse stb de Spectre utilise une sonde de courant IPRB0 insérée dans la boucle, entre la sortie de l'amplificateur amp_diff et la ligne gate_cum (grilles des miroirs PMOS). Le résumé (Stability Summary) donne :

| Mesure | Valeur | Fréquence |
|---|---|---|
| Marge de phase | 59,59° | 34,1538 MHz |
| Marge de gain | 25,46 dB | 233,414 MHz |

![Gain de boucle et phase](ac/test_stb_graph_bgr.png)

La courbe rose est le gain de boucle (axe de gauche), la rouge est sa phase en degrés (axe de droite).

- Le gain de boucle est tracé en dB10, soit la moitié des dB20 : environ 30 dB affichés en basse fréquence, donc environ 59 dB en dB20. Cela concorde avec la marge de gain de 25,5 dB, lue à environ −12,7 dB affichés vers 233 MHz.
- Le gain passe par 0 dB vers 34 MHz : c'est la fréquence de gain unité, où l'on lit la marge de phase.
- La phase part de 180° en basse fréquence, descend à environ 45° vers 7 MHz, remonte légèrement puis redescend ; elle vaut environ 60° à la fréquence de gain unité.
- Une marge de phase de 59,6° est correcte (proche de 60°) et une marge de gain de 25,5 dB est confortable : la boucle est stable.
- Comparaison avec l'ancien amplificateur à deux étages : la marge de phase reste du même ordre (58,10° avant), la marge de gain passe de 9,73 dB à 25,46 dB, la fréquence de gain unité de 95,5 MHz à 34,2 MHz et le gain de boucle DC d'environ 82 dB à environ 59 dB.

---

## 3. Synthèse

| Mesure | Valeur |
|---|---|
| Vbgr (DC, VDD = 2,53 V) | 1,2014 V |
| Vbgr (transitoire, 1,14 µs) | 1,2021 V |
| Dépassement DC avant régulation | 1,2613 V à VDD = 1,421 V |
| Régulation atteinte à partir de | VDD ≈ 1,6 V |
| Vbgr en température (−50 à 125 °C) | ≈ 1,2 V (coefficient de température à calculer) |
| Gain de boucle DC | ≈ 59 dB (dB20) |
| Fréquence de gain unité | ≈ 34,2 MHz |
| Marge de phase | 59,59° à 34,15 MHz |
| Marge de gain | 25,46 dB à 233,4 MHz |

## 4. Organisation des fichiers

```
bgr/
├── README.md
├── schematic/     shcematic_bgr.png, schematic_pair_diff.png,
│                  schimatic_testbensh_trns_bgr.png
├── dc/            test_dc_bgr.png
├── temperature/   test_temperature_bgr.png
├── trans/         test_trns_bgr.png
└── ac/            test_stb_bgr.png, test_stb_graph_bgr.png (stabilité)
```
