# Le dépôt Github de PhpSecInfo

## Configurer l'éditeur

### Avec Eclipse installé sous Linux

Fenêtre / Général / Espace de travail / "Nouveau délimiteur de ligne du fichier texte" / Unix.

### Avec Eclipse installé sous Windows

Fenêtre / Général / Espace de travail / "Nouveau délimiteur de ligne du fichier texte" / Windows.

### Lire la documentation pour Eclipse

Utiliser Eclipse : https://wiki.visionduweb.fr/index.php?title=Utiliser_Eclipse

Utiliser Git avec Eclipse : https://wiki.visionduweb.fr/index.php?title=Utiliser_Git_avec_Eclipse

## Obtenir les bonnes fins de ligne pour le dépôt

Depuis Linux :<br/>
Pour utiliser le dépôt original de 2007 formater les fichiers avec Code-PhpSniffer.

Depuis Windows :<br/>
La fin de ligne devrait être en CRLF. (Sinon ajouter une ligne vide à la fin de tous les fichiers.)

Passer à l'étape de configuration globale de Git.

## Formater le code en PSR-2

### Avec Linux et le script Php-codeSniffer

Le script Php-codeSniffer utilisé depuis un terminal Linux va réindenter le code aux normes PSR-2 et ajouter une fin de ligne vide à la fin du code source.

Le terminal étant sous Linux et le script de nettoyage PSR-2 un script python, je suppose que celaça laisse peu de chance à une fin de ligne Windows d'être conservée.

https://wiki.visionduweb.fr/index.php?title=Sommaire_des_tutoriels_pour_developpeur#Php-codeSniffer

### Avec Eclipse et son implémentation de Php-codeSniffer

Vérifier que Eclipse est configuré pour indenter PHP en PSR-2.

`Fenêtre / Préférences / PHP / Code Style / Formatter / Active profile: PSR-2`

Cliquer droit dans le code, Code source, Formater, pour indenter le code en PSR-2

**Si il n'y a pas de ligne vide à la fin du fichier, en rajouter une !**

https://wiki.visionduweb.fr/index.php?title=Utiliser_Eclipse#Indenter_le_code_en_PSR_.2F_PSR-2

## Configuration générale pour Unix / Windows

### Configurer votre programme Git !
Configurer proprement le programme Git sur votre système Linux ou Windows.

**Pour Git sur Linux** :

Permet la fin de ligne CRLF lors d'extraction sous Windows et LF sous Mac, Linux et dans le dépôt.

```
git config --global core.autocrlf input
git config --local core.autocrlf input
```

**Pour Git sur Windows** :
```
git config --global core.autocrlf true
git config --local core.autocrlf true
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

Récapitulatif : https://wiki.visionduweb.fr/index.php?title=Convertir_les_d%C3%A9limiteurs_de_fin_de_ligne_pour_utiliser_Git_avec_Linux_et_Windows