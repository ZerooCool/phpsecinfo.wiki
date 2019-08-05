# Le dépôt Github de PhpSecInfo

## Le dépôt initial de PhpSecInfo a été créé depuis Windows

La fin de ligne du code partagé sur le dépôt doit finir avec une fin de ligne Windows.

## Utilisation du dépôt PhpSecInfo depuis GNU/Linux

### Utiliser Eclipse

https://wiki.visionduweb.fr/index.php?title=Utiliser_Eclipse

### Utiliser Git avec Eclipse

https://wiki.visionduweb.fr/index.php?title=Utiliser_Git_avec_Eclipse

### Délimiteur de fin de ligne au cas par cas

Éditer un fichier depuis Linux va remplacer la fin de ligne Windows par une fin de ligne Unix.

Eclipse permet de rétablir les fins de ligne Windows lors de la modification d'une page du projet PhpSecInfo qui serait effectuée sous Linux.

`Pour rétablir une fin de ligne Windows, supprimer le dernier caractère visible d'un document depuis le code source d'une page ouverte avec Eclipse puis le ressaisir.`

`Cliquer droit / Code source / Nettoyer le document / Remplacer le caractère de fin de ligne pour nettoyer le fichier courant. Choisir la fin de ligne Windows.`

https://wiki.visionduweb.fr/index.php?title=Utiliser_Git_avec_Eclipse#Convertir_les_d.C3.A9limiteurs_de_fin_de_ligne

### Délimiteur de fin de ligne pour tout le dépôt

Depuis la vue PHP, cliquer droit sur le dossier principale du dépôt Git qui se trouve tout en haut à gauche, dans l'explorateur de projets.

`Propriétés / Ressources / Nouveau délimiteur de ligne du fichier texte : Windows`

### Nettoyer le code en PSR-2 avec le script Php-codeSniffer

<strike>Utiliser le script Php-codeSniffer depuis le terminal Linux va réindenter le code aux normes PSR-2 mais les fins de ligne Windows vont également être supprimées pour laisser place à des fins de ligne Unix.

Le terminal étant sous Linux et le script de nettoyage PSR-2 un script python, ça laisse peu de chance à la fin de ligne Windows d'être conservée.</strike>

`Pour rétablir une fin de ligne Windows, supprimer le dernier caractère visible d'un document depuis le code source d'une page ouverte avec Eclipse puis le ressaisir.`

`Cliquer droit / Code source / Nettoyer le document / Remplacer le caractère de fin de ligne pour nettoyer le fichier courant. Choisir la fin de ligne Windows.`

https://wiki.visionduweb.fr/index.php?title=Sommaire_des_tutoriels_pour_developpeur#Php-codeSniffer

### Formater le code source en PSR-2 directement depuis Eclipse

Vérifier que Eclipse est configuré pour l'indentation de PHP en PSR-2.

`Fenêtre / Préférences / PHP / Code Style / Formatter / Active profile: PSR-2`

`Cliquer droit dans le code, Code source, Formater, pour indenter ce code en PSR-2`

Utiliser PSR-2 depuis Eclipse conserve la fin actuelle dans chaque fichier du dépôt Git.

Relancer la méthode suivante en cas de doute sur le type de fin de ligne appliqué au fichier.

`Pour rétablir une fin de ligne Windows, supprimer le dernier caractère visible d'un document depuis le code source d'une page ouverte avec Eclipse puis le ressaisir.`

`Cliquer droit / Code source / Nettoyer le document / Remplacer le caractère de fin de ligne pour nettoyer le fichier courant. Choisir la fin de ligne Windows.`