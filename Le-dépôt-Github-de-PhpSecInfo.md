# Le dépôt Github de PhpSecInfo

## Le dépôt initial de PhpSecInfo a été créé depuis Windows

La fin de ligne du code partagé sur le dépôt doit finir avec une fin de ligne Windows.

## Utilisation du dépôt PhpSecInfo depuis GNU/Linux

### Utiliser l'IDE Eclipse

Éditer un fichier depuis Linux va remplacer la fin de ligne Windows par une fin de ligne Unix.

Eclipse permet de rétablir les fins de ligne Windows lors de la modification d'une page du projet PhpSecInfo qui serait effectuée sous Linux.

> Pour rétablir une fin de ligne Windows, j'ai supprimé les deux dernières lignes d'un document depuis le code source d'une page ouverte avec Eclipse et j'ai refermé la parenthèse fermante "}" du code source.

> Clic droit / Code source / Nettoyer le document / On peut choisir de remplacer le caractère de fin de ligne pour nettoyer le fichier courant. Choisir la fin de ligne Windows.

https://wiki.visionduweb.fr/index.php?title=Utiliser_Git_avec_Eclipse#Convertir_les_d.C3.A9limiteurs_de_ligne

### Nettoyer le code en PSR-2

<strike>Utiliser le script Php-codeSniffer depuis le terminal Linux va réindenter le code aux normes PSR-2 mais les fins de ligne Windows vont également être supprimées pour laisser place à des fins de ligne Unix.

Le terminal étant sous Linux et le script de nettoyage PSR-2 un script python, ça laisse peu de chance à la fin de ligne Windows d'être conservée.</strike>

> <strike>Pour rétablir une fin de ligne Windows, j'ai supprimé les deux dernières lignes d'un document depuis le code source d'une page ouverte avec Eclipse et j'ai refermé la parenthèse fermante "}" du code source.</strike>

> <strike>Clic droit / Code source / Nettoyer le document / On peut choisir de remplacer le caractère de fin de ligne pour nettoyer le fichier courant. Choisir la fin de ligne Windows.</strike>

https://wiki.visionduweb.fr/index.php?title=Sommaire_des_tutoriels_pour_developpeur#Php-codeSniffer

### Formater le code source en PSR-2 directement depuis Eclipse

Vérifier que Eclipse est configuré pour l'indentation de PHP en PSR-2.

`Fenêtre / Préférences / PHP / Code Style / Formatter / Active profile: PSR-2`

Indenter le code PHP en PSR-2 depuis le fichier ouvert en faisant un clic droit sur le code, Code source, Formater.

Utiliser PSR-2 depuis Eclipse permet de conserver la fin de ligne Windows dans chaque fichier du projet.