Dans cette partie nous allons expliquer les différentes actions faites par le programmes, par des blocs de lignes de code. Pour présenterons ainsi une sortie possible grâce à ces lignes.
Tout d'abord notre programme est composé de deux scripts Python :
- main.py : comtenant le corps du programme (script python à exécuter pour lancer le programme)
- function.py : contenant la fonction utilisé dans main.py

## Bloc 1
```python
dataset1 = pd.read_csv('weather.csv')
dataset1.sample()
dataset=dataset1.sample(1000)
print(dataset.shape)
print(dataset.describe())
print(dataset.info())
```


