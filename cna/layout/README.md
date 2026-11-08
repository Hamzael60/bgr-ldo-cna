# Layout du réseau R-2R (cna_R_2R)

Layout dessiné sous Virtuoso Layout Suite XL (cellule cna_R_2R du projet projet_cna_test, technologie gpdk180). Cette cellule contient le réseau de résistances R-2R et l'amplificateur tampon AMP_P (voir [../README.md](../README.md)). Elle est vérifiée par un DRC (règles de dessin) et par un LVS (conformité avec le schéma).

| Vérification | Résultat |
|---|---|
| DRC | No DRC errors found |
| LVS | Schematic and Layout Match |

---

## 1. Layout

![Layout de cna_R_2R](layout_R_2R.png)

Les entrées b0 à b3 sont en haut à gauche, vin1 et vin2 à gauche au centre, vdd en haut, VSS en bas et vout à droite. Le layout comprend :

- en haut à gauche, un bloc de 5 bandes de polysilicium : les 5 résistances de 2 kΩ du réseau (R2 à R6), avec les entrées b0 à b3 au-dessus ;
- en dessous, un bloc de 3 bandes plus courtes : les 3 résistances de 1 kΩ (R7 à R9), dont la longueur est environ la moitié de celle des 2 kΩ ;
- au centre, la paire différentielle d'entrée de l'amplificateur : deux rangées de transistors à plusieurs doigts de grille, avec les pins vin1 et vin2 ;
- en haut à droite, une rangée de transistors à 7 doigts reliée au rail vdd ;
- en bas, une rangée de transistors à 7 contacts reliée au rail VSS, et en bas à droite un bloc de transistors à 5 doigts ;
- au centre à droite, un bloc de bandes parallèles de polysilicium : la résistance de polarisation de l'amplificateur ;
- à l'extrême droite, un grand carré hachuré : le condensateur MIM de l'amplificateur, placé à côté de la sortie vout.

On y retrouve les mêmes blocs que dans le layout de l'amplificateur amp_pmos (voir [../../amp-pmos/layout/README.md](../../amp-pmos/layout/README.md)), auxquels s'ajoutent les deux blocs de résistances du réseau R-2R. Les connexions sont faites en métal 1 (bleu) et en métal 2 (rouge).

## 2. Vérification DRC

![Résultat du DRC](drc_r_2R.png)

Le DRC (Design Rule Check) contrôle que le dessin respecte les règles de la technologie : largeurs minimales, espacements, recouvrements et dimensions des contacts et des vias. Le résultat est : No DRC errors found. Le layout ne contient aucune violation de règle.

## 3. Vérification LVS

![Résultat du LVS](lvs_r_2r.png)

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

Les nœuds, les composants, les pins et les paramètres du layout (valeurs des résistances de 1 kΩ et de 2 kΩ, dimensions des transistors, condensateur) correspondent exactement à ceux du schéma cna_R_2R.

## 4. Organisation des fichiers

```
cna/layout/
├── README.md
├── layout_R_2R.png
├── drc_r_2R.png
└── lvs_r_2r.png
```
