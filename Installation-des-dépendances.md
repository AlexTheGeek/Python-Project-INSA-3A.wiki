Pour le bon fonctionnement du projet, vous avez besoin d'installer plusieurs dépendances.
  
Vous avez besoin des dépendances suivantes : 
- numpy
- pandas
- seaborn
- statsmodels
- mlxtend

1. [Installation sur Windows](https://github.com/AlexTheGeek/Projet-Python-INSA-3A/wiki/Installation-des-d%C3%A9pendances#windows)
2. [Installation sur Mac](https://github.com/AlexTheGeek/Projet-Python-INSA-3A/wiki/Installation-des-d%C3%A9pendances#windows)
3. [Installation sur Linux](https://github.com/AlexTheGeek/Projet-Python-INSA-3A/wiki/Installation-des-d%C3%A9pendances#windows)

## Windows
Nous allons commencer par installer numpy 





## Mac
Pour installer c'est dépendance, nous allons utiliser pipn un gestionnaire de paquets Python. Installez pip avec les commandes suivante : 
````
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3 get-pip.py
`````
Pip est normalement installé, pour vérifiez sa version en tapant :
````
pip --version
````

Maintenant vous pouvez installer les dépendances. Tout d'abord cloner le répertoire Github (si vous possèdez Homebrew, sinon passez au paragraphe suivant) :
````
brew install git
sudo git clone https://github.com/AlexTheGeek/Projet-Python-INSA-3A/
cd Projet-Python-INSA-3A
pip install -r requirements_mac-linux.txt
````

Sans Homebrew, télécharger le [zip du projet](https://github.com/AlexTheGeek/Projet-Python-INSA-3A/archive/main.zip). Dézipper-le, et ouvez un Terminal et tapez les commandes suivantes :
```
cd Projet-Python-INSA-3A
pip install -r requirements_mac-linux.txt
```

Maintenant toutes les dépendances nécessaires sont installées.

## Linux
Dans ce projet vous avez besoin des dépendances suivantes : 
- numpy
- pandas
- seaborn
- statsmodels
- mlxtend

Pour les installer, il faut que pip soit installer sur votre système :
````
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3 get-pip.py
`````
Pip est normalement installé, pour vérifiez sa version en tapant :
````
pip --version
````

Maintenant vous pouvez installer les dépendances. Tout d'abord cloner le répertoire Github puis tapez les commandes suivantes :
````
sudo apt-get install git
sudo git clone https://github.com/AlexTheGeek/Projet-Python-INSA-3A/
cd Projet-Python-INSA-3A
pip install -r requirements_mac-linux.txt
````

Maintenant toutes les dépendances nécessaires sont installées.
