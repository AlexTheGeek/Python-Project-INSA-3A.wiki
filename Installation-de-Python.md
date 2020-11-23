Ce projet fonctionne sur un environnement Python, et de préférence sur la version Python 3.8.0 (version vérifiée pour ce projet).

# Windows
Télécharger le fichier exe sur le [site officiel Python](https://www.python.org/ftp/python/3.8.0/python-3.8.0-amd64.exe) de la version Python 3.8.0.  
Exécuter le fichier `.exe`.  
Commencez par cocher les deux cases en bas sur la première fenêtre de dialogue, comme sur l'image qui suit.  
Allez dans les `Advanced Options, cochez toutes les cases, permettant ainsi d'installer pip (un gestionnaire de paquet utile par la suite), puis revenez en arrière, et avancez jusqu'à l'installation complète.  
À la fin de l'exécution, Python est complétement installé sur votre système.  
Pour vérifier que Python est bien installer, ouvrez un Terminal est tapez la commande suivante : 
```
python --version #Vous devez obtenir le résultat suivant Python 3.8.0
```

# Mac 
Deux méthodes s'offrent à vous, soit passant par le [site officiel (méthode simple)](), soit en [ligne de commande avec Homebrew]().
## 1ère méthode : Site Officiel
Télécharger le package sur le [site officiel Python](https://www.python.org/ftp/python/3.8.0/python-3.8.0-macosx10.9.pkg) de la version Python 3.8.0.
Exécuter le fichier `.pkg`et suivez les différentes étapes sur l'écran.
À la fin de l'exécution, Python est complétement installé sur votre système.
Pour vérifier que Python est bien installer, ouvrez un Terminal est tapez la commande suivante : 
```
python --version #Vous devez obtenir le résultat suivant Python 3.8.0
```

## 2ème méthode : Homebrew
Pour installer Homebrew, ouvrez un Terminal et tapez la commande : 
````
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
````

Puis installez Python avec la commande suivante :
```
brew install python@3.8
```
À la fin de l'exécution, Python est complétement installé sur votre système.
Pour vérifier que Python est bien installer, ouvrez un Terminal est tapez la commande suivante : 
```
python --version #Vous devez obtenir le résultat suivant Python 3.8.0
```

# Linux
Dans un Terminal, tapez la commande suivante :
```
sudo apt-get install python3.8
```
Pour vérifier que Python est bien installer, tapez la commande suivante : 
```
python --version #Vous devez obtenir le résultat suivant Python 3.8.0
```
