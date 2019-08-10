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

Paramétrer alors le référentiel avec .gitattributes

Utiliser --renormalize et le dépôt devrait fonctionner correctement pour Linux Mac Windows.

## Convertir la fin de ligne en Unix

Les utilisateurs Linux utilisant le dépôt de 2007 doivent passer la fin de ligne des fichiers en LF.

Les utilisateurs Windows avec la fin de ligne CRLF doivent passer à l'étape de configuration globale.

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

Si il n'y a pas de ligne vide à la fin du fichier, en rajouter une !

https://wiki.visionduweb.fr/index.php?title=Utiliser_Eclipse#Indenter_le_code_en_PSR_.2F_PSR-2

## Configuration générale pour Unix / Windows

### Configurer votre programme Git !
Configurer proprement votre programme Git sur votre système Linux ou Windows :

**Pour Git sur Linux** :

Donner des fins de ligne en CRLF lors d'extraction sous Windows mais en LF sous Mac et Linux et dans le dépôt.

`git config --global core.autocrlf input`

**Pour Git sur Windows** :
```
git config --global core.autocrlf true
```

### Paramétrer le référentiel Git

Le fichier .gitattributes permet de définir une bonne configuration Git multi-système.

Le fichier .gitattributes a été ajouté avec une configuration correspondante à un projet web :
La configuration pour le web est proposée ici : https://gitattributes.io/api/web

```
# Afficher les fichiers qui ne sont pas encore commit.
git status

# Ajouter les fichiers actuels dans le référentiel Git de sorte que le travail ne soit pas perdu.
git add . -u
git commit -m "Sauvegarder vos modifications en cours"

# Supprimer tous les fichiers versionnés dans git
git rm -r --cached .

# C'est avec cette commande que git va changer toutes les EOF avec ce que l'on a spécifié dans le .gitattributes :
# Les caractères -- correspondent à la branche courante.
git checkout -- .

# Réinitialiser l'index local et sur le dépôt. ### Vérifier si cette commande est indispensable.
# git reset --hard

# Ajouter tous les fichiers modifiés en normalisant les fins de ligne.
git add --renormalize .

# Ajouter les modifications dans le référentiel.
git commit -m "git add --renormalize ."

# Tous les fichiers qui, à tort, ont été archivés avec des fins de ligne de style Windows seront désormais "renormalisés" pour avoir des fins de ligne de style Unix.
```

https://wiki.visionduweb.fr/index.php?title=Convertir_les_d%C3%A9limiteurs_de_fin_de_ligne_pour_utiliser_Git_avec_Linux_et_Windows