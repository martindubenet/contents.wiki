# FR — Feuille de calcul

## Menu

1. <kbd>Afficher</kbd> > <kbd>Figer</kbd> > <kbd>Jusqu'à la Xe ligne</kbd>.
1. <kbd>Format</kbd> > <kbd>Fusionner les cellules</kbd> > <kbd>Tout fusionner</kbd>.

## Trucs et Astuces

### Exemples de calcul

* **`=(D2+F2+G2)`** : Addition simpliste de chaque cellule individuellement.
* **`=SUM(C3:G3)`** : Addition l’ensemble des cellules à partir de la colonne `C` à la colonne `G` de la ligne `3`.
* **`=SUM(Sheet1!B2, Sheet2!C3:G3)`** : Additionner la cellule `B2` de la feuille (_onglet du bas_) nommée `Sheet1` et l’ensemble des cellules à partir `C3` à `G3` de la feuille nommée `Sheet2`.
* **`=(C2*26)/12`** : Pour obtenir un salaire mensuel à partir d’une **paie bi-hebdomadaire** (_aux 2 semaines_). Je multiplie donc le montant de la paie par la moitié du nombre de semaine que contient une année (`26`) puis je divise le tout par le nombre de mois (`12`).

### Fonction custom

* [`=GetSheetName()`](https://spreadsheetpoint.com/get-sheet-name-google-sheets/) : Affiche le nom de la feuille (_onglet du bas_) dans la cellule.

### [Insérer automatiquement la date du jour](https://www.pcastuces.com/pratique/astuces/5165.htm#:~:text=Pour%20définir%20quand%20la%20date,après%20une%20modification%20du%20document.)

1. **`=TODAY()`** : Affiche la date (`YYYY-MM-DD`) du jour courant.
1. **`=NOW()`** : Affiche la date et le temps (`YYYY-MM-DD HH:MM:SS`) de la journée courante.