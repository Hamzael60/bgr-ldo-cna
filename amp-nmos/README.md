# Amplificateur d'erreur à entrée NMOS (amp_nmos)

Amplificateur à deux étages avec paire différentielle NMOS (cellule amp_nmos_ldo). C'est l'amplificateur d'erreur du LDO (voir [ldo/README.md](../ldo/README.md)). Il est testé ici seul : en comparateur (tests DC et transitoire), puis en suiveur pour la stabilité.

| Paramètre | Valeur |
|---|---|
| Alimentation VDD | 1,8 V |
| Entrées | in1 = entrée inverseuse (vn), in2 = entrée non inverseuse (vp), d'après les tests DC et transitoire |
| Niveaux de sortie en comparateur | ≈ 1,77 V (haut) et ≈ 0 V (bas) |
| Gain de boucle DC (montage suiveur) | ≈ 50 dB (lecture graphique) |
| Marge de phase | 69,75° à 13,95 MHz |
| Marge de gain | 43,17 dB à 282,5 MHz |

---

## 1. Schéma

![Schéma de l'amplificateur](schematic/schematic_amp_nmos.png)

| Composant | Valeur | Rôle |
|---|---|---|
| NM2, NM3 | nmos, W = 2 µm, L = 180 nm, m = 2 | paire différentielle d'entrée (in1 sur NM2, in2 sur NM3) |
| PM0, PM1 | pmos, W = 2 µm, L = 180 nm, m = 2 et m = 1 | miroir de courant, charge active du 1er étage (PM0 monté en diode) |
| R0 | polyhres, 60 kΩ (W = 600 nm, L = 102,215 µm) | résistance de polarisation entre VDD et NM0 |
| NM0, NM1 | nmos, W = 2 µm, L = 180 nm, m = 2 et m = 1 | miroir de polarisation : NM0 en diode, NM1 source de courant de queue de la paire |
| PM2 | pmos, W = 2 µm, L = 180 nm, m = 1 | 2e étage en source commune, grille reliée à la sortie du 1er étage, drain sur out |
| NM4 | nmos, W = 2 µm, L = 180 nm, m = 2 | source de courant (charge) du 2e étage, miroir de NM0 |
| PM4, NM5, NM6 | pmos m = 3, nmos m = 4 et m = 2 (W = 2 µm, L = 180 nm) | à vérifier : câblage de type capacité MOS (compensation ou découplage) |

Le rapport de miroir NM1/NM0 = 1/2 donne un courant de queue égal à la moitié du courant de polarisation, et NM4/NM0 = 1 donne au 2e étage le même courant que la branche de polarisation. Le courant de polarisation est d'environ (VDD − Vgs) / 60 kΩ, soit de l'ordre de 20 µA (estimation à confirmer par une analyse du point de fonctionnement).

Quand in2 dépasse in1, la sortie du 1er étage monte, PM2 conduit moins et out monte : l'amplificateur est non inverseur sur in2 et inverseur sur in1.

---

## 2. Résultats de simulation

### 2.1 Réponse DC en comparateur

![Réponse DC](dc/test_dc_amp_nmos.png)

vn est balayée (courbe oblique, de ≈ −3,6 V à 5 V) et vp reste fixe à ≈ 1,2 V.

- Tant que vn est inférieure à vp, la sortie reste en haut, à ≈ 1,77 V.
- La sortie commence à baisser légèrement vers vn ≈ 0,9 V, puis chute entre ≈ 1,2 V et ≈ 1,4 V pour atteindre ≈ 0 V.
- Au-delà, elle reste à ≈ 0 V jusqu'à 5 V.
- Le pas de balayage est grossier : la transition est tracée avec quelques points seulement. Pour mesurer l'offset d'entrée et le gain, il faut affiner le pas (par exemple 1 mV) autour de vn = vp.

### 2.2 Réponse transitoire

![Réponse transitoire](trans/test_trns_amp_nmos.png)

vn est une impulsion entre 0,2 V et 1,0 V, vp une impulsion entre 0 V et 1,2 V en opposition de phase, toutes deux de période 4 µs.

- Quand vp = 1,2 V et vn = 0,2 V, la sortie est à ≈ 1,77 V.
- Quand vp = 0 V et vn = 1,0 V, la sortie tombe à ≈ 0 V.
- La commutation est très rapide à l'échelle de 20 µs affichée ; la durée des fronts est à mesurer avec un zoom.
- De petits pics sont visibles aux changements d'état.

### 2.3 Stabilité (STB)

![Résumé de stabilité](ac/test_stb_amp_nmos.png)

Banc de test : V0 = 1,8 V sur VDD ; l'amplificateur est monté en suiveur (sortie reliée à in1 par la sonde de courant IPRB0) ; in2 est pilotée par V3 (0,9 V en DC) ; la charge est C0 = 50 pF.

| Mesure | Valeur | Fréquence |
|---|---|---|
| Marge de phase | 69,75° | 13,9529 MHz |
| Marge de gain | 43,17 dB | 282,545 MHz |

![Gain de boucle et phase](ac/test_stb_graph_amp_nmos.png)

La courbe rose est le gain de boucle en dB (axe de gauche), la rouge est sa phase en degrés (axe de droite).

- Le gain de boucle vaut ≈ 50 dB en basse fréquence et commence à décroître à partir de quelques dizaines de kHz.
- Il passe par 0 dB vers 14 MHz : c'est la fréquence de gain unité, où l'on lit la marge de phase.
- La phase part de 180° en basse fréquence.
- Une marge de phase de 69,7° est supérieure à 60° et une marge de gain de 43 dB est très large : l'amplificateur est stable en suiveur avec 50 pF de charge.

---

## 3. Synthèse

| Mesure | Valeur |
|---|---|
| Niveau haut de la sortie (comparateur) | ≈ 1,77 V |
| Niveau bas de la sortie (comparateur) | ≈ 0 V |
| Gain de boucle DC | ≈ 50 dB |
| Fréquence de gain unité | ≈ 13,95 MHz |
| Marge de phase | 69,75° |
| Marge de gain | 43,17 dB |

## 4. Organisation des fichiers

```
amp-nmos/
├── README.md
├── schematic/   schematic_amp_nmos.png
├── dc/          test_dc_amp_nmos.png
├── trans/       test_trns_amp_nmos.png
└── ac/          test_stb_amp_nmos.png, test_stb_graph_amp_nmos.png
```
