Pour le bon fonctionnement du projet, vous avez besoin d'installer plusieurs dépendances.
  
Vous avez besoin des dépendances suivantes : 
- **numpy** sert à créer et manipuler des tableaux multidimensionnels et permet l'utilisation de fonctions mathématiques dans les dits tableaux. 
- **pandas** nous permet la manipulation et l'analyse de données numériques et de séries temporelles.
- **seaborn** nous sert d'interface permettant d'afficher les résultats sous forme de graphiques statistiques.
- **statsmodels** regroupe les modèles mathématiques statistiques existants afin de faire des prévisions.
- **mlxtend** est un module de machine learning analysant les données pour pouvoir ensuite se développer et affiner les prévisions. 

1. [Installation sur Windows](https://github.com/AlexTheGeek/Projet-Python-INSA-3A/wiki/Installation-des-d%C3%A9pendances#windows)
2. [Installation sur Mac](https://github.com/AlexTheGeek/Projet-Python-INSA-3A/wiki/Installation-des-d%C3%A9pendances#mac)
3. [Installation sur Linux](https://github.com/AlexTheGeek/Projet-Python-INSA-3A/wiki/Installation-des-d%C3%A9pendances#linux)

## Windows
Vous pouvez installer les dépendances soit avec [Anaconda (méthode 1)](https://github.com/AlexTheGeek/Projet-Python-INSA-3A/wiki/Installation-des-d%C3%A9pendances#m%C3%A9thode-1--anaconda), soit avec [pip (méthode 2)](https://github.com/AlexTheGeek/Projet-Python-INSA-3A/wiki/Installation-des-d%C3%A9pendances#m%C3%A9thode-2--pip).  
### Méthode 1 : Anaconda
Cette méthode est plus simple, car vous aller installer Anaconda qui installera une partie des autres dépendances (Numpy, Pandas) nécessaires au projet.  
Télécharger la dernier version de Anaconda pour Windows sur le [site](https://www.anaconda.com/products/individual).  
Exécuter le fichier .exe, suivez les instructions qui apparaissent à l'écran jusqu'à terminer l'installation.  
![Anaconda](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Anaconda_Windows/A_1.png)    
![Anaconda](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Anaconda_Windows/A_2.png)  
![Anaconda](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Anaconda_Windows/A_3.png)  
![Anaconda](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Anaconda_Windows/A_4.png)  
![Anaconda](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Anaconda_Windows/A_5.png)  
![Anaconda](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Anaconda_Windows/A_6.png)  
Ensuite nous allons installer la dernière dépendance nécessaire mlxtend, donc ouvrir un Terminal d'Anaconda par l'outil de recherche Windows en tapant "Anaconda Powershell Prompt", et copiez la commande suivante : 
```shell
conda install mlxtend --channel conda-forge
```
![Anaconda mlxtend](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Anaconda_Windows/A_7.png)  
![Anaconda mlxtend](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Anaconda_Windows/A_8.png)  
![Anaconda mlxtend](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Anaconda_Windows/A_9.png)   
  
Maintenant toutes les dépendances nécessaires sont installées.


### Méthode 2 : pip
Vérifiez que pip est installé avec la commande :
```shell
pip -V
```

S'il n'est pas installé, télécharger le [fichier python get-pip.py](https://bootstrap.pypa.io/get-pip.py).
Placez ce fichier python dans le dossier d'installation, le chemin d'accès à ce dossier ressemble à `C:\Users\XXX\AppData\Local\Programs\Python\Python-38\`  
Python-38 correspond à la version de votre Python, que vous pouvez connaitre en ouvrant un cmd et tapant la commande `python --version`.  
XXX correspond à votre nom d'utilisateur Windows.  
Ensuite ouvrez un cmd, et naviguez jusqu'à ce dossier Python avec la commande `cd C:\Users\XXXX\AppData\Local\Programs\Python\Python-38\`  
Puis ensuite exécutez le script : `python get-pip.py`  
Et voila ! pip est maintenant installé sur votre système. Vous pouvez vérifier de nouveau avec la commande :
```shell
pip -V
```
Maintenant vous pouvez installer les dépendances. Tout d'abord, téléchargez le [zip du projet](https://github.com/AlexTheGeek/Projet-Python-INSA-3A/archive/main.zip). Dézipper-le, et ouvez un cmd et tapez les commandes suivantes :
```shell
cd C:\Users\XXX\Documents\Projet-Python-INSA-3A #Par exemple, dépend de là où vous l'avez mis, ici c'est dans les Documents
pip install -r requirements.txt
```  

Maintenant toutes les dépendances nécessaires sont installées.

## Mac
Pour installer c'est dépendance, nous allons utiliser pip un gestionnaire de paquets Python. Installez pip avec les commandes suivante : 
```shell
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3 get-pip.py
```
pip est normalement installé, pour vérifiez, tapez :
```shell
pip --version
```

Maintenant vous pouvez installer les dépendances. Tout d'abord cloner le répertoire Github (si vous possèdez Homebrew, sinon passez au paragraphe suivant) :
```shell
brew install git
sudo git clone https://github.com/AlexTheGeek/Projet-Python-INSA-3A/
cd Projet-Python-INSA-3A
pip install -r requirements.txt
```

Sans Homebrew, télécharger le [zip du projet](https://github.com/AlexTheGeek/Projet-Python-INSA-3A/archive/main.zip). Dézipper-le, et ouvez un Terminal et tapez les commandes suivantes :
```shell
cd Projet-Python-INSA-3A
pip install -r requirements_mac-linux.txt
```

Maintenant toutes les dépendances nécessaires sont installées.

## Linux
Pour installer les dépendances, il faut que pip soit installer sur votre système :
Sur Ubuntu, vous pouvez taper la commande suivante, pour installer pip : `sudo apt-get install python3-pip`. Dans la suite nous utilisons la commande `pip` mais en passant par le gestionnaire de paquet apt, il faut taper la commande `pip3`.
```shell
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python3 get-pip.py
```
Pip est normalement installé, pour vérifiez sa version en tapant :
```shell
pip --version
```

Maintenant vous pouvez installer les dépendances. Tout d'abord cloner le répertoire Github puis tapez les commandes suivantes :
```shell
sudo apt-get install git
sudo git clone https://github.com/AlexTheGeek/Projet-Python-INSA-3A/
cd Projet-Python-INSA-3A
pip install -r requirements.txt
```

Maintenant toutes les dépendances nécessaires sont installées.
