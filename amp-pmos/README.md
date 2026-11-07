# Amplificateur à entrée PMOS (amp_pmos)

Amplificateur à deux étages de type Miller, avec paire différentielle PMOS et condensateur de compensation de 912 fF. Son symbole AMP_P est celui utilisé comme tampon dans le réseau R-2R du CNA (voir [cna/README.md](../cna/README.md)). Il est testé en comparateur (DC et transitoire), puis en boucle ouverte (AC).

| Paramètre | Valeur |
|---|---|
| Alimentation VDD | 1,8 V |
| Entrées | vin1 = vn (inverseuse), vin2 = vp (non inverseuse), d'après les tests DC et transitoire |
| Niveaux de sortie en comparateur | ≈ 1,8 V (haut) et ≈ 0 V (bas) |
| Gain DC en boucle ouverte | ≈ 62 dB (lecture graphique) |
| Fréquence de gain unité | ≈ 80 kHz avec la charge du banc AC (lecture graphique) |
| Marge de phase | 88,72° |
| Marge de gain | 65,85 dB |

---

## 1. Schémas

### 1.1 Schéma de l'amplificateur

![Schéma de l'amplificateur](schematic/schematic_amp_pmos.png)

| Composant | Valeur | Rôle |
|---|---|---|
| R0 | polyhres, 20 kΩ (W = 600 nm, L = 34,035 µm) | résistance de polarisation entre le drain de PM0 et VSS |
| PM0 | pmos, W = 3 µm, L = 180 nm, m = 1 | transistor de polarisation monté en diode |
| PM4 | pmos, W = 3 µm, L = 180 nm, m = 2 | source de courant de queue de la paire différentielle (miroir de PM0, rapport 2) |
| PM7, PM6 | pmos, W = 4 µm, L = 180 nm, m = 2 | paire différentielle d'entrée (vin1 sur PM7, vin2 sur PM6) |
| NM2, NM3 | nmos, W = 450 nm, L = 300 nm, m = 2 | miroir de courant servant de charge active du 1er étage (NM2 monté en diode) |
| NM4 | nmos, W = 3 µm, L = 180 nm, m = 2 | 2e étage en source commune, grille reliée à la sortie du 1er étage |
| PM1 | pmos, W = 3 µm, L = 180 nm, m = 1 | source de courant du 2e étage (miroir de PM0, rapport 1) |
| C0 | mimcap, 912 fF | condensateur de compensation de Miller entre la sortie du 1er étage et vout |

**Fonctionnement.** R0 fixe le courant de polarisation I = (VDD − Vsg de PM0) / 20 kΩ. PM4 en recopie le double pour la paire d'entrée, PM1 en recopie une fois pour le 2e étage. Quand vin2 monte, PM6 conduit moins, la sortie du 1er étage descend, NM4 conduit moins et vout monte : vin2 est l'entrée non inverseuse et vin1 l'entrée inverseuse. La paire PMOS permet des tensions d'entrée proches de VSS.

### 1.2 Bancs de test

**Banc DC** (cellule test_dc_amp_pmos) : V0 = 1,8 V, vn pilotée par V2 (1 V, balayée), vp pilotée par V3 = 1,2 V, charge C0q = 100 fF.

![Banc de test DC](schematic/schematic_testbanshl_dc_amp_pmos.png)

**Banc transitoire** (cellule test_trns_amp_pmos) : V1 (vn) en impulsion de 200 mV à 1 V (période 4 µs, délai 2 µs, front 4 ps), V2 (vp) en impulsion de 0 à 1,2 V (front 1 ps), charge C0q = 100 fF.

![Banc de test transitoire](schematic/schematic_testbensh_trns_amp_pmos.png)

**Banc AC** (cellule test_ac_amp_pmos) : V0 = 1,8 V ; vin2 est pilotée par V3 (0,9 V en DC, avec une amplitude AC) ; vin1 (vn) est reliée à vout par la résistance R0 = 200 MΩ et à la masse par C0 = 1 µF. Cet ensemble ferme la boucle en DC pour fixer le point de fonctionnement et la laisse ouverte en AC : on mesure donc le gain en boucle ouverte. La charge de sortie C0q est de 100 nF (valeur lue sur le schéma). R0 et C0 du banc ne sont pas ceux de l'amplificateur.

![Banc de test AC](schematic/schematic_ac_amp_pmos.png)

---

## 2. Résultats de simulation

### 2.1 Réponse DC en comparateur

![Réponse DC](dc/test_dc_amp_pmos.png)

vn est balayée (courbe oblique, de ≈ −1,7 V à 3,4 V) et vp reste fixe à 1,2 V.

- Tant que vn est inférieure à ≈ 1 V, la sortie reste en haut, à ≈ 1,8 V.
- Elle chute ensuite : ≈ 0,3 V pour vn = 1,2 V (égale à vp), puis ≈ 0 V dès vn ≈ 1,4 V.
- Le pas de balayage est grossier (quelques points seulement dans la transition). Pour mesurer l'offset d'entrée et le gain, il faut affiner le pas (par exemple 1 mV) autour de vn = vp.

### 2.2 Réponse transitoire

![Réponse transitoire](trans/test_trns_amp_pmos.png)

vn est une impulsion entre 0,2 V et 1,0 V, vp une impulsion entre 0 V et 1,2 V en opposition de phase, toutes deux de période 4 µs.

- Quand vp = 1,2 V et vn = 0,2 V, la sortie est à ≈ 1,8 V.
- Quand vp = 0 V et vn = 1,0 V, la sortie tombe à ≈ 0 V.
- Des pics apparaissent aux transitions, jusqu'à ≈ 2,0 V au-dessus et ≈ −0,15 V en dessous des niveaux stables (lecture graphique).
- La commutation est très rapide à l'échelle de 20 µs affichée ; la durée des fronts est à mesurer avec un zoom.

### 2.3 Réponse AC en boucle ouverte

![Réponse AC](ac/test_ac_amp_pmos.png)

La courbe jaune est le gain en dB (axe de gauche), la rouge est la phase en degrés (axe de droite).

- Le gain vaut ≈ 62 dB en basse fréquence, puis décroît avec une pente d'environ −20 dB par décade (un pôle dominant).
- Il passe par 0 dB vers 80 kHz.
- La phase est d'environ −90° au voisinage de cette fréquence, puis atteint ≈ −270° vers 1 GHz.

### 2.4 Marges de phase et de gain

Elles sont calculées avec la calculatrice de Virtuoso à partir de la réponse VF de vout.

| Mesure | Expression | Valeur |
|---|---|---|
| Marge de phase | phaseMargin(VF(/vout)) | 88,72° |
| Marge de gain | -gainMargin(VF(/vout)) | 65,85 dB |

![Marge de phase](ac/test_ac_pm_amp_pmos.png)

![Marge de gain](ac/test_ac_gm_amp_pmos.png)

Une marge de phase de 88,7° indique une réponse dominée par un seul pôle, très stable. À noter : la charge de 100 nF du banc AC place probablement le pôle dominant très bas, ce qui favorise cette marge ; avec la charge réelle (100 fF ou celle du CNA), il est utile de refaire la mesure.

---

## 3. Synthèse

| Mesure | Valeur |
|---|---|
| Niveau haut de la sortie (comparateur) | ≈ 1,8 V |
| Niveau bas de la sortie (comparateur) | ≈ 0 V |
| Gain DC en boucle ouverte | ≈ 62 dB |
| Fréquence de gain unité | ≈ 80 kHz (charge 100 nF) |
| Marge de phase | 88,72° |
| Marge de gain | 65,85 dB |

## 4. Organisation des fichiers

```
amp-pmos/
├── README.md
├── schematic/   schematic_amp_pmos.png, schematic_testbanshl_dc_amp_pmos.png,
│                schematic_testbensh_trns_amp_pmos.png, schematic_ac_amp_pmos.png
├── dc/          test_dc_amp_pmos.png
├── trans/       test_trns_amp_pmos.png
└── ac/          test_ac_amp_pmos.png, test_ac_pm_amp_pmos.png, test_ac_gm_amp_pmos.png
```
