# Layout du BGR

Layout dessiné sous Virtuoso Layout Suite XL (cellule BGR_t du projet projet_cna_test, technologie gpdk180). Il comprend le layout de l'amplificateur amp_diff. Il est vérifié par un DRC (règles de dessin) et par un LVS (conformité avec le schéma, voir [../README.md](../README.md)).

| Vérification | Résultat |
|---|---|
| DRC | No DRC errors found |
| LVS | Schematic and Layout Match |

---

## 1. Layout du BGR

### 1.1 Vue d'ensemble

![Vue d'ensemble du layout du BGR](layoout_bgr.png)

La vue d'ensemble montre toute la cellule : les transistors, les résistances et l'amplificateur sont regroupés à gauche, et huit grands carrés hachurés occupent la partie droite.

### 1.2 Vue détaillée

![Vue détaillée du layout du BGR](layout_bgr.png)

Les pins vdd (en haut), VSS (en bas) et BGR (la sortie) sont visibles. Le layout comprend :

- en haut, une très grande rangée de transistors PMOS à plusieurs doigts de grille larges, placée dans un caisson N (Nwell, bordure orange) : ce sont les transistors PMOS de grande dimension du miroir de courant (PM0, PM1, PM2, W = 10 µm, L = 3 µm, m = 5) ;
- en bas, une longue rangée de transistors NMOS à plusieurs doigts de grille, qui s'étend sur presque toute la largeur : ce sont les transistors NMOS de grande dimension (NM0 et NM1, W = 5 µm, L = 3 µm, m = 10) ;
- au centre, des blocs plus petits : des bandes parallèles de polysilicium (résistances) et des groupes de petits transistors, chacun entouré de ses anneaux de garde ;
- en haut à droite, les blocs de l'amplificateur amp_diff ;
- à l'extrême droite, les carrés hachurés du condensateur MIM de l'amplificateur.

Les connexions sont faites en métal 1 (bleu) et en métal 2 (rouge).

## 2. Layout de l'amplificateur amp_diff

![Layout de amp_diff](layout_amp_premier_etage.png)

Layout de la cellule amp_diff, l'amplificateur d'erreur à un étage du BGR (voir [../README.md](../README.md)). Il comprend :

- à gauche, en haut, un bloc de bandes parallèles de polysilicium (résistance) et un groupe de transistors PMOS dans un caisson N (bordure orange) ;
- à gauche, en dessous, un petit bloc de résistance et deux groupes de transistors NMOS ;
- à droite, huit grands carrés hachurés : le condensateur MIM C0 (912 fF, m = 7), qui occupe l'essentiel de la surface de la cellule.

On retrouve ces huit carrés à droite du layout du BGR.

## 3. Vérification DRC

![Résultat du DRC](drc_bgr.png)

Le DRC (Design Rule Check) contrôle que le dessin respecte les règles de la technologie : largeurs minimales, espacements, recouvrements et dimensions des contacts et des vias. Le résultat est : No DRC errors found. Le layout ne contient aucune violation de règle.

## 4. Vérification LVS

![Résultat du LVS](lvs_bgr.png)

Le LVS (Layout Versus Schematic) extrait les transistors, résistances, bipolaires et condensateurs du layout et compare le résultat au schéma. Le message est : Schematic and Layout Match. Le rapport se décompose en deux parties :

| Partie | Contrôle | Résultat |
|---|---|---|
| Extraction | composants mal formés (mal-formed device) | 0 |
| Extraction | courts-circuits de labels (label short) | 0 |
| Extraction | circuits ouverts de labels (label open) | 0 |
| Comparaison | différences de nœuds (Net mismatches) | 0 |
| Comparaison | différences de composants (Device mismatches) | 0 |
| Comparaison | différences de pins (Pin mismatches) | 0 |
| Comparaison | différences de paramètres (Parameter mismatches) | 0 |

Les nœuds, les composants, les pins et les paramètres du layout correspondent exactement à ceux du schéma BGR_t.

## 5. Organisation des fichiers

```
bgr/layout/
├── README.md
├── layoout_bgr.png
├── layout_bgr.png
├── layout_amp_premier_etage.png
├── drc_bgr.png
└── lvs_bgr.png
```
