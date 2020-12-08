# Explication du Code  
  
Dans cette partie nous allons expliquer les différentes actions faites par le programmes, par des blocs de lignes de code. Pour présenterons ainsi une sortie possible grâce à ces lignes.
Tout d'abord notre programme est composé de deux scripts Python :  
    - main.py : contenant le corps du programme (script python à exécuter pour lancer le programme)  
    - function.py : contenant la fonction utilisé dans main.py  

## Bloc 1 : initialisation d'un DataFram à partir un fichier csv
Récupération des données séparées par des virgules à partir d'un fichier csv pour générer un échantillon de manière aléatoire, et ainsi afficher des informations sur cet DatamFrame (dimension, statistique, utilisatioon mémoire, valeurs non nulle, colonnes, index dtype, ...).    
```python
dataset1 = pd.read_csv('weather.csv')   #Lecture d'un fichier (csv) de valeurs separées par des virgules dans un DataFrame
dataset1.sample()                       #Génération d'un échantillon aléatoires de chaque groupe d'un objet du DataFrame
dataset=dataset1.sample(1000)           #Un nouvel DataFrame (dataset) contenenant 1000 élèments echantillonnés de façon aléatoire à partir de dataset1
print(dataset.shape)                    #Affichage d'un tuple représentant la dimension du DataFrame dataset
print(dataset.describe())               #Affichage des statistiques pour chaque type de valeurs du DataFrame
print(dataset.info())                   #Affichage des informations sur le DataFrame, notamment l'index dtype et les colonnnes et les valeurs non nulles et l'utilisation de la mémoire
```

Sortie possible :  
![Sortie 1](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Sorties/Sortie_1.png)


## Bloc 2 : graphique en nuage de points de la répartition des températures 
Affichage de la répartition des températures en fonction des températures min et températures max, dans un graphique en nuage de points.  
```python
dataset.plot(x='Temp_Min', y='Temp_Max', style='o') #Création d'un trace de DataFrame, avec l'axe x réprésentant les Temp_min et l'axe y réprésentant les Temp_Max, dans un style de nuge de points
plt.title('Temp_Min vs Temp_Max')                   #Parametrage du titre du graphique
plt.xlabel('Temp_Min')                              #Parametrage du titre de l'axe x
plt.ylabel('Temp_Max')                              #Parametrage du titre de l'axe y
plt.show()                                          #Affichage du graphique/figure
```

Sortie possible :  
![Sortie 2](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Sorties/Sortie_2.png)  
  

## Bloc 3 : graphique en histogramme de la répartition des températures Max
Création d'un graphique histogramme pour visualiser la répartion des valeur de Temp_Max du DataFrame.  
```python
plt.figure(figsize=(15,10))                     #Création d'une figure de taille définie par figsize en inch soit ici 15 inch de largeur et 10 de hauteur
plt.tight_layout()                              #Ajustement des bordures entre et autour les sous trace
seabornInstance.distplot(dataset['Temp_Max'])   #Permet de dessiner un tracé de distribution sur une FacetGrid, permettant de visualiser les données de DateFrame des Temp_Max dans un format d'histogramme (par défaut)
plt.show()                                      #Affichage du graphique/figure
```

Sortie possible :  
![Sortie 3](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Sorties/Sortie_3.png)

## Bloc 4 : initialisation de la prédiction
Prédiction des Temp_Max à partir du fichier précèdent.  
```python
X = dataset['Temp_Min'].values.reshape(-1,1)                                                        #La valeur X inclut l'attribut Temp_Min
y = dataset['Temp_Max'].values.reshape(-1,1)                                                        #La valeur y includ l'attribut Temp_Max
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=0)            #Attribution de 80% des donnees a l'ensemble de formation et le reste a l'ensemble de test
regressor = LinearRegression()                                                                      #Creation un objet de regression lineaire  
regressor.fit(X_train, y_train)                                                                     #Entrainement du model en utilisant l'ensemble de formation
print(regressor.intercept_)                                                                         #Affichage de l'intersection 
print(regressor.coef_)                                                                              #Affichage du coefficient directeur de la droite de regression
y_pred = regressor.predict(X_test)                                                                  #Utilisation des donnees de test pour faire des predictions sur le Temp_Max
df = pd.DataFrame({'Actuelle(Mesurées)': y_test.flatten(), 'Prédiction(modèle)': y_pred.flatten()}) #Construction d'un DataFrame a partir des donnes predictes et de test
print(df)                                                                                           #Affichage de DataFrame
```

Sortie possible :  
![Sortie 4](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Sorties/Sortie_5.png)


## Bloc 5 : graphique à barre verticales de la répartition des valeur prédites et mesurées
Création du graphique à barre verticale montrant la répartitions des températures mesurées et prédites.  
```python
df1 = df.head(25)                                                       #Récupération des 25 dernières lignes de df pour les mettre dans df1
df1.plot(kind='bar',figsize=(16,10))                                    #Création de DataFrame, de taille 16inch de largeur et 10inch de hauteur, et le style du graphique sera des barres verticales
plt.grid(which='major', linestyle='-', linewidth='0.5', color='green')  #Création de la grille interne (makor) du graphique avec un style de trait plein, epaisseur de 0.5points, une couleur verte
plt.grid(which='minor', linestyle=':', linewidth='0.5', color='black')  #Création du cadre(minor) du graphique avec un style de trait à point, épaisseur de 0.5points, une couleur noire
plt.show()                                                              #Affichage du graphique/figure
```


Sortie possible :  
![Sortie 5](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Sorties/Sortie_6.png)


## Bloc 6 : graphique de la droite de régression
Création d'un graphique de dispersion en gris avec la droite de régréssion en rouge calculée précèdemment
```python
plt.title('Modèle ax+y')                            #Paramétrage du titre du graphique
plt.xlabel('Temp_Min')                              #Paramétrage du titre de l'axe x
plt.ylabel('Temp_Max')                              #Paramétrage du titre de l'axe y
plt.scatter(X_test, y_test,  color='gray')          #Création d'un diagramme de dispersion y_test contre X_test de couleur grise
plt.plot(X_test, y_pred, color='red', linewidth=2)  #Création d'un trace (de la fonction ax+y) de DataFrame, avec l'axe x réprésentant les X_Test et l'axe y réprésentant les y_pred, dans la couleur rouge et de largeur 2points
plt.show()                                          #Affichage du graphique/figure
```

Sortie possible :  
![Sortie 6](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Sorties/Sortie_7.png)


## Bloc 7 : Quelques valeurs de la prédiction
Affiche des valeurs en fonction des prédictions
```python
print('Mean Absolute Error:', metrics.mean_absolute_error(y_test, y_pred))              #Affichage du calcul des valeurs absolues moyennes des erreurs   
print('Mean Squared Error:', metrics.mean_squared_error(y_test, y_pred))                #Affichage du calcul de la moyenne des erreurs au carré
print('Root Mean Squared Error:', np.sqrt(metrics.mean_squared_error(y_test, y_pred)))  #Affichage du calcul de la racine carrée de la moyenne des erreurs quadratiques
```

Sortie possible :  
![Sortie 7](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Sorties/Sortie_8-1.png)


## Bloc 8 : Statistique d'un tableau de moyenne
Ajout des valeurs moyenne dans un tableau et affichage de ce tableau et des valeurs moyennes et écart-type.
```python
Means = []                                          #Création d'un tableau vide des valeurs moyennes
Means=testSamples(200, 100,dataset['Temp_Min'])     #Ajout des valeurs moyenne dans le tableau avec la fonction testSamples créée précèdemment
print(Means)                                        #Affichage du tableau des valeurs moyennes
print(np.mean(Means))                               #Affichage de la moyenne du tableau Means
print(np.mean(dataset['Temp_Min']))                 #Affichage de la moyenne du tableau dataset['Temp_Min']
print(np.std(Means))                                #Affiche l'écart-type des valeurs du tableau Means
print(np.std(dataset['Temp_Min']))                  #Affiche l'écart-type des valeurs du tableau dataset['Temp_Min']
```

Sortie possible :  
![Sortie 8](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Sorties/Sortie_8-2.png)

## Bloc 9 : Diagramme en escalier
Création d'un histogramme en escalier.
```python
plt.figure(1)                                   #Création d'un figure avec un unique identifiant égale à 1
plt.hist(Means, bins=int(10), histtype='step')  #Création d'un histogramme en escalier avec un seul trait et sans remplissage, avec 10 marches ayant la meme largeur
plt.show()                                      #Affichage du graphique/figure
```

Sortie possible :  
![Sortie 9](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Sorties/Sortie_9.png)


## Bloc 10 : Test de Shapiro-Wilk
Test de Shapiro-Wilk sur une population distribuée normalement.
```python
stat, p = stats.shapiro(Means)                          #On fait le test de Shapiro-Wilk qui vérifie l'hypothese nulle selon les données de Means, et retourne la valeur de la statistique du test et la p-value pour l'hypothése du test
print('Statistics={}, p={}'.format(stat, p))            #Affichage de la statistique et de la p-value
alpha = 0.05                                            #Iniatialisation de alpha
if p > alpha:                                           #Test entre p-value et alpha
    print('Sample looks Normal (do not reject H0)')     #Affichage si p-value > alpha
else:   
    print('Sample does not look Normal (reject H0)')    #Affichage si p-value < alpha
```

Sortie possible :  
![Sortie 10](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Sorties/Sortie_10.png)


## Bloc 11 : Boite à moustache
Diagramme en boites et en moutaches. La boîte s'étend des valeurs du quartile inférieur au quartile supérieur des données, avec une ligne à la médiane. Les moustaches s'étendent à partir de la boîte pour montrer l'étendue des données. Les points de vol sont ceux qui se trouvent après l'extrémité des moustaches.
```python
plt.boxplot(Means)  #Création d'un diagramme en boites et en moutaches de Means
plt.show()          #Affichage du graphique/figure
```

Sortie possible :  
![Sortie 11](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Sorties/Sortie_11.png)


## Bloc 12 : Courbe de probabilité
Création et affichage de la courbe de probabilité
```python
stats.probplot(Means, dist="norm", plot=pylab)  #Calcule les quantiles de la courbe de probabilité normale de Means et la trace avec pylab
pylab.show()                                    #Affichage du graphique/figure
```

Sortie possible :  
![Sortie 12](https://raw.githubusercontent.com/AlexTheGeek/Python-Project-INSA-3A/doc/Sorties/Sortie_12.png)







