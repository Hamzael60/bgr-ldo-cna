# LDO : régulateur linéaire à faible chute de tension

Projet Cadence Virtuoso (technologie 180 nm). Le LDO est composé d'un amplificateur d'erreur à deux étages, d'un transistor de puissance PMOS et d'un pont diviseur résistif qui ramène l'image de la sortie vers l'amplificateur.

| Paramètre | Valeur |
|---|---|
| Alimentation VDD | 1,8 V (balayage DC de 0,6 V à 4 V) |
| Référence Vref | 700 mV |
| Sortie Vout (simulée) | ≈ 1,20 V |
| Charge | 1 mA (DC), balayage 0 à 10 mA, échelon 10 µA vers 100 µA (transitoire) |
| Transistor de puissance | PMOS, W = 10 µm, L = 180 nm, m = 50 (W total = 500 µm) |

---

## 1. Schémas

### 1.1 Schéma global du LDO

![Schéma du LDO](schematic/schematic_LDO.png)

| Composant | Valeur | Rôle |
|---|---|---|
| amp_n | amplificateur d'erreur | compare Vref (in1) à la tension de retour (in2) et pilote la grille de PM0 |
| PM0 | pmos, W = 10 µm, L = 180 nm, m = 50 | transistor de puissance : source à VDD, drain sur Vout |
| R2 | polyhres, 7,8 kΩ (W = 600 nm, L = 13,24 µm) | partie haute du pont diviseur (de Vout vers le nœud de retour) |
| R3 | polyhres, 10 kΩ (W = 600 nm, L = 16,99 µm) | partie basse du pont diviseur (du nœud de retour vers VSS) |

**Fonctionnement.** Le nœud entre R2 et R3 est relié à l'entrée in2 de l'amplificateur. Si Vout baisse, la tension de retour baisse, la sortie de l'amplificateur et donc la grille de PM0 descendent, PM0 conduit davantage et Vout remonte : c'est une contre-réaction négative.

**Tension de sortie.** Vout = Vref × (1 + R2/R3) = 0,7 × 1,78 ≈ 1,246 V en théorie. La simulation donne ≈ 1,20 V, soit un écart d'environ 43 mV (3,4 %), à relier au gain de boucle fini de l'amplificateur. Le pont consomme environ 1,2 V / 17,8 kΩ ≈ 67 µA.

### 1.2 Amplificateur d'erreur

![Amplificateur d'erreur](schematic/schematic_amp_nmos_ldo.png)

| Composant | Valeur | Rôle |
|---|---|---|
| NM2, NM3 | nmos, W = 2 µm, L = 180 nm, m = 2 | paire différentielle d'entrée (in1 sur NM2, in2 sur NM3) |
| PM0, PM1 | pmos, W = 2 µm, L = 180 nm, m = 2 et m = 1 | miroir de courant, charge active du 1er étage (PM0 monté en diode) |
| R0 | polyhres, 60 kΩ (W = 600 nm, L = 102,215 µm) | résistance de polarisation entre VDD et NM0 |
| NM0, NM1 | nmos, m = 2 et m = 1 | miroir de polarisation : NM0 en diode, NM1 source de courant de queue de la paire différentielle |
| PM2 | pmos, W = 2 µm, m = 1 | 2e étage en source commune, grille reliée à la sortie du 1er étage, drain sur out |
| NM4 | nmos, W = 2 µm, m = 2 | source de courant (charge) du 2e étage, miroir de NM0 |
| PM4, NM5, NM6 | pmos m = 3, nmos m = 4 et m = 2 | à vérifier : câblage de type capacité MOS (compensation ou découplage) |

Le rapport de miroir NM1/NM0 = 1/2 donne un courant de queue égal à la moitié du courant de polarisation, et NM4/NM0 = 1 donne au 2e étage le même courant que la branche de polarisation. Le courant de polarisation est d'environ (VDD − Vgs) / 60 kΩ, soit de l'ordre de 20 µA (estimation à confirmer par une analyse du point de fonctionnement).

### 1.3 Bancs de test

**Banc DC** (cellule test_idc_ldo) : V0 = 1,8 V, V1 (Vref) = 700 mV, charge I5 = 1 mA, C0 = 1 pF. Il sert au balayage de VDD et au balayage du courant de charge.

![Banc de test DC](schematic/schcematic_test_dc_ldo.png)

**Banc transitoire** (cellule test_trns_ldo) : V0 en impulsion de 0 à 1,8 V, V1 = 700 mV, charge I6 en impulsion de 10 µA à 100 µA (temps de montée 100 ns), C0 = 500 pF en série avec R0 = 10 Ω (ESR).

![Banc de test transitoire](schematic/schematic_testbensh_trns_ldo.png)

---

## 2. Résultats de simulation

### 2.1 Réponse DC : Vout en fonction de VDD

![Réponse DC](dc/test_dc_ldo.png)

Balayage de VDD de 0,6 V à 4 V avec une charge de 1 mA.

- Pour VDD inférieur à ≈ 1,2 V, Vout suit VDD : PM0 est saturé en conduction et la régulation est perdue (zone de dropout).
- À partir de VDD ≈ 1,2 V, Vout se stabilise sur un plateau. Marqueur M1 : VDD = 2,59 V, Vout = 1,20397 V.
- Le coude proche de 1,2 V indique une tension de dropout très faible, de l'ordre de quelques dizaines de mV à 1 mA (lecture graphique, à confirmer avec un marqueur).
- Une très légère remontée de Vout est visible vers 3,4 V à 4 V : c'est la régulation de ligne (ΔVout / ΔVDD), à quantifier avec la calculatrice.

### 2.2 Régulation de charge : Vout en fonction du courant

Balayage du courant de charge de 0 à 10 mA avec VDD = 1,8 V. La courbe rouge de la première figure est le courant balayé (axe de droite).

![Balayage du courant de charge](dc/test_idc_ldo.png)

![Balayage du courant de charge avec VDD](dc/test_stb_ldo.png)

Vout reste à ≈ 1,20 V sur toute la plage (marqueur : 1,2027 V à 1,31 mA). Les deux figures montrent le même balayage ; la seconde affiche aussi net4 = VDD = 1,8 V, ce qui confirme que l'alimentation reste constante. De petits décrochages de quelques mV sont visibles (près de 0,1 mA et vers 6 mA). La régulation de charge (ΔVout / ΔIload) est à calculer avec un zoom sur l'axe vertical.

### 2.3 Réponse transitoire

![Réponse transitoire](trans/test_trns_ldo.png)

VDD est une impulsion de 0 à 1,8 V de période 8 µs (haut pendant 4 µs, bas pendant 4 µs).

- Quand VDD monte, Vout atteint sa valeur finale : marqueur M1 à 2,757 µs, Vout = 1,20336 V.
- Au démarrage, Vout présente un dépassement d'environ 1,34 V (≈ 0,14 V au-dessus de la valeur finale) avant de se stabiliser rapidement. Un pic négatif d'environ −0,17 V est aussi visible juste avant la montée.
- Quand VDD retombe à 0 V, Vout décroît lentement : 115,2 mV à 4,416 µs (M2) et 15,57 mV à 7,777 µs (M3), par décharge dans le pont diviseur et la charge.
- Cette fenêtre montre surtout la réponse au démarrage et à la coupure de l'alimentation. L'effet de l'échelon de charge (10 µA vers 100 µA) n'est pas distinguable ici et nécessite un zoom ou une simulation dédiée à VDD constant.

### 2.4 Réponse AC

Résultat non fourni dans cette version. À ajouter dans le dossier `ac/` (gain et phase en fonction de la fréquence, bande passante).

### 2.5 Stabilité (STB)

Résultat non fourni dans cette version. À ajouter dans le dossier `stb/` (gain de boucle, marge de phase, marge de gain, fréquence de gain unité) avec le schéma du banc de test correspondant.

---

## 3. Synthèse

| Mesure | Valeur |
|---|---|
| Vout théorique Vref × (1 + R2/R3) | 1,246 V |
| Vout simulé (DC, VDD = 2,59 V) | 1,20397 V |
| Vout simulé (transitoire, 2,757 µs) | 1,20336 V |
| Vout simulé (charge 1,31 mA) | 1,2027 V |
| VDD minimal de régulation | ≈ 1,2 V |
| Plage de charge testée | 0 à 10 mA |

## 4. Organisation des fichiers

```
ldo/
├── README.md
├── schematic/   schematic_LDO.png, schematic_amp_nmos_ldo.png,
│                schcematic_test_dc_ldo.png, schematic_testbensh_trns_ldo.png
├── dc/          test_dc_ldo.png, test_idc_ldo.png, test_stb_ldo.png
├── trans/       test_trns_ldo.png
├── ac/          à compléter
└── stb/         à compléter
```
