# Le dépôt Github initial de PhpSecInfo

## Le dépôt initial de PhpSecInfo a été créé depuis Windows

La fin de ligne du code partagé depuis le dépôt initial ajoute une fin de ligne Windows.

Ce n'est pas adapté pour la collaboration Windows <-> Linux

## Utilisation du dépôt PhpSecInfo depuis GNU/Linux

### Utiliser Eclipse

https://wiki.visionduweb.fr/index.php?title=Utiliser_Eclipse

### Utiliser Git avec Eclipse

https://wiki.visionduweb.fr/index.php?title=Utiliser_Git_avec_Eclipse

### Délimiteur de fin de ligne Windows

Éditer un fichier depuis Linux va remplacer la fin de ligne Windows par une fin de ligne Unix.

Eclipse permet de rétablir la fin de ligne Windows mais il ne va pas être nécessaire de le faire !

<strike>Eclipse permet de rétablir les fins de ligne Windows lors de la modification d'une page du projet :</strike>

<strike>`Cliquer droit / Code source / Nettoyer le document / Remplacer le caractère de fin de ligne pour nettoyer le fichier courant. Choisir la fin de ligne Windows.`</strike>

<strike>Soit, depuis un dossier ou un fichier :</strike>

<strike>`Fichier / Convertir les délimiteurs de ligne en "Windows"`</strike>

Sous Linux l'objectif va être de passer tous les fichiers avec une fin de ligne LF.

Sous Linux et Windows Git devra être configuré localement comme indiqué ci-dessous.

Paramétrer alors le dépôt une seule fois le référentiel Git avec .gitattributes

Le dépôt devra être --renormalize et il pourra répondre correctement aux systèmes Linux Mac Windows.

## Convertir la fin de ligne en Unix

Les utilisateurs Linux utilisant le dépôt de 2007 doivent passer la fin de ligne des fichiers en LF.

Les utilisateurs Windows conservent la fin de ligne CRLF et passent à l'étape de configuration générale.

### Délimiteur de fin de ligne Unix pour tout le dépôt

Depuis la vue PHP, cliquer droit sur le dossier principale du dépôt Git qui se trouve tout en haut à gauche, dans l'explorateur de projets.

`Propriétés / Ressources / Nouveau délimiteur de ligne du fichier texte : Unix`

### Nettoyer le code en PSR-2 avec le script Php-codeSniffer

Utiliser le script Php-codeSniffer depuis le terminal Linux va réindenter le code aux normes PSR-2 mais les fins de ligne Windows vont également être supprimées pour laisser place aux fins de ligne Unix.

Le terminal étant sous Linux et le script de nettoyage PSR-2 un script python, ça laisse peu de chance à la fin de ligne Windows d'être conservée.

https://wiki.visionduweb.fr/index.php?title=Sommaire_des_tutoriels_pour_developpeur#Php-codeSniffer

### Formater le code source en PSR-2 directement depuis Eclipse

Vérifier que Eclipse est configuré pour indenter PHP en PSR-2.

`Fenêtre / Préférences / PHP / Code Style / Formatter / Active profile: PSR-2`

`Cliquer droit dans le code, Code source, Formater, pour indenter le code en PSR-2`

Utiliser PSR-2 depuis Eclipse devrait conserver la fin de ligne existante dans chaque fichier du dépôt Git.

https://wiki.visionduweb.fr/index.php?title=Utiliser_Eclipse#Indenter_le_code_en_PSR_.2F_PSR-2

## Configuration générale pour Unix / Windows

### Configurer votre programme Git !
Cette configuration est propre à votre programme Git et à votre système !

Vous devez donc avoir configuré proprement votre Git sur votre système avec les commandes :

**Pour Git sur Linux** :

Donner des fins de ligne en CRLF lors d'extraction sous Windows mais en LF sous Mac et Linux et dans le dépôt.

`git config --global core.autocrlf input`

**Pour Git sur Windows** :
```
git config --global core.autocrlf true
# Vérifier :
# git config --global core.safecrlf=true
```

### Paramétrer le référentiel Git

Le fichier .gitattributes permet de définir une bonne configuration Git multi-système.

Le fichier .gitattributes a été ajouté avec une configuration correspondante à un projet web :
La configuration pour le web est proposée ici : https://gitattributes.io/api/web

```
git add --renormalize .
git commit -m "git add --renormalize ."
git push origin phpsecinfo-zeroocool-v0.2.1
```

https://wiki.visionduweb.fr/index.php?title=Convertir_les_d%C3%A9limiteurs_de_fin_de_ligne_pour_utiliser_Git_avec_Linux_et_Windows