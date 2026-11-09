# Layout de l'amplificateur amp_nmos

Layout dessiné sous Virtuoso Layout Suite XL (cellule amp_nmos_ldo du projet projet_cna_test, technologie gpdk180). Il est vérifié par un DRC (règles de dessin) et par un LVS (conformité avec le schéma, voir [../README.md](../README.md)).

| Vérification | Résultat |
|---|---|
| DRC | No DRC errors found |
| LVS | Schematic and Layout Match |

---

## 1. Layout

![Layout de amp_nmos](layout_amp_nmos.png)

Les entrées in2 et in1 sont à gauche, vdd en haut, VSS en bas et out à droite. Le layout comprend :

- en haut à gauche, la paire différentielle d'entrée NMOS : deux rangées de 4 doigts de grille, la rangée du haut reliée à in2 et celle du bas à in1 ;
- en haut à droite, une rangée de transistors PMOS à plusieurs doigts, placée dans un caisson N (Nwell, bordure orange) et reliée au rail vdd ;
- en bas à gauche, une rangée de transistors NMOS reliée au rail VSS ;
- à droite, un grand bloc de 9 bandes horizontales de polysilicium reliées en série : la résistance de polarisation R0 de 60 kΩ, dont la longueur de 102 µm est repliée en serpentin.

Chaque groupe de transistors est entouré de ses anneaux de garde (zones vertes et jaunes) et les connexions sont faites en métal 1 (bleu) et en métal 2 (rouge).

## 2. Vérification DRC

![Résultat du DRC](drc_amp_nmos.png)

Le DRC (Design Rule Check) contrôle que le dessin respecte les règles de la technologie : largeurs minimales, espacements, recouvrements et dimensions des contacts et des vias. Le résultat est : No DRC errors found. Le layout ne contient aucune violation de règle.

## 3. Vérification LVS

![Résultat du LVS](lvs_amp_nmos.png)

Le LVS (Layout Versus Schematic) extrait les transistors et la résistance du layout et compare le résultat au schéma. Le message est : Schematic and Layout Match. Le rapport se décompose en deux parties :

| Partie | Contrôle | Résultat |
|---|---|---|
| Extraction | composants mal formés (mal-formed device) | 0 |
| Extraction | courts-circuits de labels (label short) | 0 |
| Extraction | circuits ouverts de labels (label open) | 0 |
| Comparaison | différences de nœuds (Net mismatches) | 0 |
| Comparaison | différences de composants (Device mismatches) | 0 |
| Comparaison | différences de pins (Pin mismatches) | 0 |
| Comparaison | différences de paramètres (Parameter mismatches) | 0 |

Les nœuds, les composants, les pins et les paramètres du layout (dimensions des transistors, valeur de la résistance R0) correspondent exactement à ceux du schéma amp_nmos_ldo.

## 4. Organisation des fichiers

```
amp-nmos/layout/
├── README.md
├── layout_amp_nmos.png
├── drc_amp_nmos.png
└── lvs_amp_nmos.png
```
