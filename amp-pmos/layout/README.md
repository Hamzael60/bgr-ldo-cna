# Layout de l'amplificateur amp_pmos

Layout dessiné sous Virtuoso Layout Suite XL (cellule amp_pmos du projet projet_cna_test, technologie gpdk180). Il est vérifié par un DRC (règles de dessin) et par un LVS (conformité avec le schéma, voir [../README.md](../README.md)).

| Vérification | Résultat |
|---|---|
| DRC | No DRC errors found |
| LVS | Schematic and Layout Match |

---

## 1. Layout

![Layout de amp_pmos](layout_amp_pmos.png)

Les entrées vin1 et vin2 sont à gauche, vdd en haut, VSS en bas et vout à droite. Le layout comprend :

- à gauche, la paire différentielle d'entrée : deux rangées de transistors à plusieurs doigts de grille, une par entrée, avec les pins vin1 et vin2 ;
- en haut à droite, une rangée de transistors à 7 doigts reliée au rail vdd ;
- en bas à gauche, une rangée de transistors à 7 contacts reliée au rail VSS, et en bas à droite un bloc de transistors à 5 doigts ;
- au centre à droite, un bloc de bandes parallèles de polysilicium : la résistance de polarisation R0 ;
- à l'extrême droite, un grand carré hachuré : le condensateur MIM C0, placé à côté de la sortie vout.

Chaque groupe de transistors est entouré de ses anneaux de garde (zones vertes et oranges) et les connexions sont faites en métal 1 (bleu) et en métal 2 (rouge).

## 2. Vérification DRC

![Résultat du DRC](drc_amp_pmos.png)

Le DRC (Design Rule Check) contrôle que le dessin respecte les règles de la technologie : largeurs minimales, espacements, recouvrements et dimensions des contacts et des vias. Le résultat est : No DRC errors found. Le layout ne contient aucune violation de règle.

## 3. Vérification LVS

![Résultat du LVS](lvs_amp_pmos.png)

Le LVS (Layout Versus Schematic) extrait les transistors, résistances et condensateurs du layout et compare le résultat au schéma. Le message est : Schematic and Layout Match. Le rapport se décompose en deux parties :

| Partie | Contrôle | Résultat |
|---|---|---|
| Extraction | composants mal formés (mal-formed device) | 0 |
| Extraction | courts-circuits de labels (label short) | 0 |
| Extraction | circuits ouverts de labels (label open) | 0 |
| Comparaison | différences de nœuds (Net mismatches) | 0 |
| Comparaison | différences de composants (Device mismatches) | 0 |
| Comparaison | différences de pins (Pin mismatches) | 0 |
| Comparaison | différences de paramètres (Parameter mismatches) | 0 |

Les nœuds, les composants, les pins et les paramètres du layout (dimensions des transistors, valeur de la résistance et du condensateur) correspondent exactement à ceux du schéma amp_pmos.

## 4. Organisation des fichiers

```
amp-pmos/layout/
├── README.md
├── layout_amp_pmos.png
├── drc_amp_pmos.png
└── lvs_amp_pmos.png
```
