# Layout complet du système (CNA_bgr_ld)

Layout final qui regroupe tout le projet : BGR, LDO et CNA (réseau R-2R avec amplificateur tampon) dans une seule cellule, CNA_bgr_ld. Il est dessiné sous Virtuoso Layout Suite XL (projet projet_cna_test, technologie gpdk180) et vérifié par un DRC (règles de dessin) et par un LVS (conformité avec le schéma du système, voir [../README.md](../README.md)).

| Vérification | Résultat |
|---|---|
| DRC | No DRC errors found |
| LVS | Schematic and Layout Match |

---

## 1. Layout

![Layout complet CNA_bgr_ld](layout_cna_bgr_ldo.png)

Le layout assemble les trois blocs du schéma (voir [../README.md](../README.md), section 1.1) : la référence BGR ([../../bgr/README.md](../../bgr/README.md)), le LDO ([../../ldo/layout/README.md](../../ldo/layout/README.md)) et le CNA R-2R avec l'amplificateur AMP_P ([../../amp-pmos/layout/README.md](../../amp-pmos/layout/README.md)). Il comprend :

- au centre bas, le LDO, reconnaissable à son grand transistor de puissance PMOS à nombreux doigts de grille (rail vdd au-dessus) et, juste en dessous, à son amplificateur d'erreur et à ses deux bandes de polysilicium du pont diviseur (R2 et R3), avec les labels vout et vss ;
- au centre haut, de larges rangées de transistors et des résistances en polysilicium reliées entre elles par de nombreuses connexions en métal 1 et 2 : le BGR et ses circuits de polarisation ;
- à gauche, un grand carré hachuré (label vout) puis, en dessous, des petits blocs de transistors et de résistances : le réseau R-2R et l'amplificateur tampon du CNA ;
- à droite, huit grands carrés hachurés répartis sur deux rangées de quatre : des condensateurs MIM, qui occupent à eux seuls près de la moitié de la surface du layout.

Les groupes de transistors sont entourés de leurs anneaux de garde (zones vertes et oranges) et les connexions sont faites en métal 1 (bleu) et en métal 2 (rouge). Les rails vdd et VSS sont partagés par les trois blocs, comme dans le schéma.

## 2. Vérification DRC

![Résultat du DRC](drc_cna_ldo_bgr.png)

Le DRC (Design Rule Check) contrôle que le dessin respecte les règles de la technologie : largeurs minimales, espacements, recouvrements et dimensions des contacts et des vias. Le résultat est : No DRC errors found. Le layout complet ne contient aucune violation de règle.

## 3. Vérification LVS

![Résultat du LVS](lvs_cna_ldo_bgr.png)

Le LVS (Layout Versus Schematic) extrait les transistors, résistances et condensateurs du layout et compare le résultat au schéma du système complet. Le message est : Schematic and Layout Match. Le rapport se décompose en deux parties :

| Partie | Contrôle | Résultat |
|---|---|---|
| Extraction | composants mal formés (mal-formed device) | 0 |
| Extraction | courts-circuits de labels (label short) | 0 |
| Extraction | circuits ouverts de labels (label open) | 0 |
| Comparaison | différences de nœuds (Net mismatches) | 0 |
| Comparaison | différences de composants (Device mismatches) | 0 |
| Comparaison | différences de pins (Pin mismatches) | 0 |
| Comparaison | différences de paramètres (Parameter mismatches) | 0 |

Les nœuds, les composants, les pins et les paramètres du layout correspondent exactement à ceux du schéma du système complet (BGR, LDO et CNA).

## 4. Organisation des fichiers

```
cna/layout-complet/
├── README.md
├── layout_cna_bgr_ldo.png
├── drc_cna_ldo_bgr.png
└── lvs_cna_ldo_bgr.png
```
