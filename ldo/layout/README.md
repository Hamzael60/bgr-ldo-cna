# Layout du LDO

Layout dessiné sous Virtuoso Layout Suite XL (cellule LDO_t du projet projet_cna_test, technologie gpdk180). Il est vérifié par un DRC (règles de dessin) et par un LVS (conformité avec le schéma, voir [../README.md](../README.md)).

| Vérification | Résultat |
|---|---|
| DRC | Total errors found: 0 |
| LVS | Schematic and Layout Match |

---

## 1. Layout

![Layout du LDO](layout_ldo.png)

Le rail vdd est en haut, VSS en bas et la sortie vout à droite. Le layout comprend :

- en haut, sur toute la largeur, un très grand transistor à nombreux doigts de grille (une cinquantaine), relié au rail vdd : le transistor de puissance PMOS PM0 (W = 10 µm, m = 50) ;
- en bas à droite, l'amplificateur d'erreur amp_n, regroupé dans un cadre :
  - à gauche, la paire différentielle d'entrée : deux rangées de transistors, avec les pins in1 et in2 ;
  - en haut à droite, un bloc de transistors relié au rail vdd (miroir de courant et 2e étage) ;
  - en bas, une rangée de transistors reliée au rail VSS (miroir de polarisation et source de courant) ;
  - à droite, un grand bloc de bandes parallèles de polysilicium : la résistance de polarisation R0 (60 kΩ) ;
- au centre, à gauche de l'amplificateur, deux longues bandes de polysilicium : les résistances R2 et R3 du pont diviseur.

Chaque groupe de transistors est entouré de ses anneaux de garde (zones vertes et oranges) et les connexions sont faites en métal 1 (bleu) et en métal 2 (rouge). Les connexions du transistor de puissance vers la sortie vout et le rail vdd utilisent de nombreuses lignes de métal verticales en parallèle, pour répartir le courant de charge.

## 2. Vérification DRC

![Résultat du DRC](drc_ldo.png)

Le DRC (Design Rule Check) contrôle que le dessin respecte les règles de la technologie : largeurs minimales, espacements, recouvrements et dimensions des contacts et des vias. Le journal de Virtuoso donne : Summary of rule violations for cell "LDO_t layout", Total errors found: 0. Le layout ne contient aucune violation de règle.

## 3. Vérification LVS

![Résultat du LVS](lvs_ldo.png)

Le LVS (Layout Versus Schematic) extrait les transistors et les résistances du layout et compare le résultat au schéma. Le message est : Schematic and Layout Match. Le rapport se décompose en deux parties :

| Partie | Contrôle | Résultat |
|---|---|---|
| Extraction | composants mal formés (mal-formed device) | 0 |
| Extraction | courts-circuits de labels (label short) | 0 |
| Extraction | circuits ouverts de labels (label open) | 0 |
| Comparaison | différences de nœuds (Net mismatches) | 0 |
| Comparaison | différences de composants (Device mismatches) | 0 |
| Comparaison | différences de pins (Pin mismatches) | 0 |
| Comparaison | différences de paramètres (Parameter mismatches) | 0 |

Les nœuds, les composants, les pins et les paramètres du layout (dimensions des transistors, valeurs des résistances) correspondent exactement à ceux du schéma du LDO.

## 4. Organisation des fichiers

```
ldo/layout/
├── README.md
├── layout_ldo.png
├── drc_ldo.png
└── lvs_ldo.png
```
