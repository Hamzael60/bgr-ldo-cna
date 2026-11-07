# CNA : convertisseur numérique-analogique 4 bits (R-2R)

Projet Cadence Virtuoso (technologie 180 nm). Le CNA est un réseau R-2R de 4 bits suivi d'un amplificateur monté en suiveur. Dans le système complet (cellule CNA_bgr_ld), il est alimenté par un LDO dont la référence est fournie par le BGR.

| Paramètre | Valeur |
|---|---|
| Résolution | 4 bits (b0 = poids faible, b3 = poids fort) |
| Architecture | réseau R-2R + amplificateur tampon AMP_P en suiveur |
| Alimentation | VDD = 1,8 V, chaîne BGR, LDO, CNA |
| Niveaux logiques des bits | 0 V / 1,6 V |
| LSB | 1,6 V / 16 = 100 mV |
| Pleine échelle simulée (code 1111) | 1,5002 V (DC) |
| Charge de sortie | 15 pF |
| Marge de phase | 67,88° à 550,6 kHz |
| Marge de gain | 57,29 dB à 221,3 MHz |
| PSRR à basse fréquence | ≈ 91,9 dB (186 Hz) |

---

## 1. Schémas

### 1.1 Schéma du système complet

![Schéma du système](schematic-2/schematic_cna_bgr_ldo.png)

| Bloc | Rôle |
|---|---|
| BGR | référence de tension bandgap, sa sortie est reliée à l'entrée in1 du LDO (voir [bgr/README.md](../bgr/README.md)) |
| LDO | régulateur à faible chute de tension, in1 = référence, sa sortie vout alimente le CNA (voir [ldo/README.md](../ldo/README.md)) |
| CNA_R-2R | convertisseur 4 bits : entrées b0 à b3, sortie vout |

Les trois blocs partagent VDD et VSS. La chaîne est : BGR, puis LDO, puis alimentation du CNA.

### 1.2 Réseau R-2R et amplificateur tampon

![Réseau R-2R](schematic-1/schematic_R_2R_ladder.png)

| Composant | Valeur | Rôle |
|---|---|---|
| R2, R3, R4, R5 | polyhres, 2 kΩ (W = 600 nm, L = 3,35 µm) | branches 2R reliant chaque bit (b3, b2, b1, b0) à son nœud de l'échelle |
| R7, R8, R9 | polyhres, 1 kΩ (W = 600 nm, L = 1,645 µm) | résistances R en série entre les nœuds de l'échelle |
| R6 | polyhres, 2 kΩ (W = 600 nm, L = 3,35 µm) | terminaison 2R reliée à la masse, côté b0 |
| AMP_P | amplificateur | monté en suiveur (vin1 relié à vout, vin2 sur la sortie de l'échelle) : il isole l'échelle de la charge (voir [amp-pmos/README.md](../amp-pmos/README.md)) |

Le bit b0 est le poids faible (côté terminaison), b3 le poids fort (côté amplificateur). La sortie de l'échelle vaut :

Vout = VH × (b3/2 + b2/4 + b1/8 + b0/16)

où VH est le niveau haut des bits (1,6 V) et chaque bit vaut 0 ou 1. Le LSB est donc 1,6 / 16 = 100 mV et la pleine échelle (1111) vaut 1,6 × 15/16 = 1,5 V. Les résistances de 1 kΩ et de 2 kΩ ont la même largeur et des longueurs dans un rapport proche de 2, ce qui garantit le rapport 1 pour 2 nécessaire à la précision du CNA.

### 1.3 Banc de test

![Banc de test](schematic-2/schematic_testbensh_cna_ldo_bgr.png)

V1 = 1,8 V sur VDD. Les bits sont pilotés par quatre sources en impulsion de 0 à 1,6 V (temps de montée 1 ns) : V0 pour b0, V4 pour b1, V5 pour b2 et V6 pour b3. Une capacité C0 = 15 pF est placée sur vout. D'après le chronogramme, les périodes sont de 2, 4, 8 et 16 µs : les bits forment un compteur binaire de 0000 à 1111, avec un nouveau code toutes les 1 µs.

---

## 2. Résultats de simulation

### 2.1 Réponse DC : sortie en fonction de VDD (code 1111)

![Réponse DC](dc/test_dc_cna_bgr_ldo.png)

Balayage de VDD de 1,0 V à 3,3 V avec tous les bits à 1 (courbe vout_cna_1111).

- Pour VDD inférieur à ≈ 1,5 V, la sortie suit VDD.
- Un léger dépassement apparaît avant le plateau : marqueur M2 à VDD = 1,5588 V avec Vout = 1,5451 V (environ 45 mV au-dessus du plateau).
- Ensuite la sortie reste sur un plateau : marqueur M1 à VDD = 2,3310 V, Vout = 1,5002 V, constant jusqu'à 3,3 V.
- La valeur du plateau correspond à 1,6 V × 15/16 = 1,5 V : elle est fixée par l'échelle R-2R et le niveau des bits, avec une erreur de pleine échelle inférieure à 1 mV.

### 2.2 Test en température

![Test en température](temperature/test_temperature_cna_ldo_bgr.png)

Balayage de −40 °C à 125 °C, avec la sortie du CNA à code 1111 (vout_cna_1111) et la tension du BGR.

- La sortie du CNA reste à ≈ 1,50 V sur toute la plage, avec une variation de l'ordre de 1 à 2 mV (marqueur M1 : 1,5012 V à −17,84 °C).
- La tension du BGR reste autour de 1,2 V, avec une variation de l'ordre de 10 mV sur la plage (marqueur B : 1,2019 V à 38,26 °C). Le coefficient de température exact est à calculer avec la calculatrice de Virtuoso.

### 2.3 Réponse transitoire

![Réponse transitoire](trans/test_trns_cna_ldo_bgr.png)

Les quatre bits comptent de 0000 à 1111, un code par microseconde, et le cycle se répète toutes les 16 µs.

- La sortie dessine un escalier de 16 marches d'environ 100 mV chacune, qui monte jusqu'à ≈ 1,5 V.
- Au dernier code, le marqueur M1 relevé à 15,71 µs donne 1,4883 V, soit environ 12 mV (0,12 LSB) sous la valeur idéale de 1,5 V : la marche n'est pas encore complètement stabilisée à cet instant.
- Au code 0000, la sortie est à environ 40 mV (lecture graphique), probablement à cause de l'excursion d'entrée de l'amplificateur près de VSS.
- Des ondulations de quelques dizaines de mV sont visibles sur les paliers, surtout aux transitions où plusieurs bits changent en même temps.
- Au passage de 1111 à 0000 (16 µs), la sortie retombe rapidement vers 0 V.

### 2.4 Stabilité (STB)

![Analyse de stabilité](stb/test_stb_cna_bgr_ldo.png)

| Mesure | Valeur | Fréquence |
|---|---|---|
| Marge de phase | 67,88° | 550,645 kHz |
| Marge de gain | 57,29 dB | 221,336 MHz |

- Une marge de phase de 67,9° est supérieure à 60° : la boucle est très stable. La marge de gain de 57,3 dB est très large.
- La fréquence de gain unité (≈ 550 kHz) est proche de celle trouvée pour le LDO seul (442 kHz), ce qui suggère que la boucle analysée est celle du LDO chargé par le CNA. La position de la sonde est à préciser.
- Le gain de boucle est tracé en dB10 (valeurs affichées égales à la moitié des dB20) : ≈ 28 dB affichés en basse fréquence, soit ≈ 56 dB en dB20. Cela concorde avec la marge de gain de 57,3 dB lue à environ −28 dB affichés vers 221 MHz.
- La phase part de 180° en basse fréquence.

### 2.5 Réjection de l'alimentation (PSRR)

![PSRR](pssr/test_psrr_cna_bgr_ldo.png)

La courbe est le gain en dB de la sortie vers l'alimentation VDD : plus la valeur est négative, meilleure est la réjection (PSRR = valeur opposée, en supposant une source AC de 1 V sur VDD).

| Marqueur | Fréquence | Gain | PSRR |
|---|---|---|---|
| M1 | 186,3 Hz | −91,85 dB | 91,85 dB |
| M2 | 659,3 kHz | −68,23 dB | 68,23 dB (pire cas dans la bande) |
| M3 | 6,53 MHz | −78,17 dB | 78,17 dB |
| M4 | 109,6 MHz | −88,88 dB | 88,88 dB |
| M6 | 163,6 MHz | −70,36 dB | 70,36 dB |
| M5 | 238,5 MHz | −62,36 dB | 62,36 dB |

- La réjection est excellente en basse fréquence (≈ 92 dB) et reste plate jusqu'à quelques kHz.
- Elle se dégrade jusqu'à ≈ 68 dB vers 660 kHz, fréquence proche de la bande passante de la boucle (≈ 550 kHz) : c'est le comportement habituel d'un LDO.
- Au-delà de 100 MHz la courbe présente un creux à ≈ 89 dB puis remonte vers ≈ 60 dB à 1 GHz (lecture graphique).

---

## 3. Synthèse

| Mesure | Valeur |
|---|---|
| Pleine échelle DC (code 1111, VDD = 2,33 V) | 1,5002 V |
| LSB idéal | 100 mV |
| Sortie du CNA en température (−40 à 125 °C) | ≈ 1,50 V (variation de 1 à 2 mV) |
| Tension du BGR en température | ≈ 1,2 V (variation de l'ordre de 10 mV) |
| Marge de phase | 67,88° à 550,6 kHz |
| Marge de gain | 57,29 dB à 221,3 MHz |
| PSRR à 186 Hz | 91,85 dB |
| PSRR au pire point dans la bande (659 kHz) | 68,23 dB |

## 4. Organisation des fichiers

```
cna/
├── README.md
├── schematic-1/   schematic_R_2R_ladder.png
├── schematic-2/   schematic_cna_bgr_ldo.png, schematic_testbensh_cna_ldo_bgr.png
├── dc/            test_dc_cna_bgr_ldo.png
├── temperature/   test_temperature_cna_ldo_bgr.png
├── trans/         test_trns_cna_ldo_bgr.png
├── stb/           test_stb_cna_bgr_ldo.png
└── pssr/          test_psrr_cna_bgr_ldo.png
```
