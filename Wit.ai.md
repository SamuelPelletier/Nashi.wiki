# Call to Wit.ai

Permet d'appeller wit.ai avec une phrase

### URL : 
url/nashi/web/wit/?message=''&langue=''
### Paramétre d'entrée: 
- message : Chaîne de texte interpréter par wit.ai
- language : La langue dans laquelle la chaîne sera interpréter. Par défault : EN (English)

### Paramétre de sortie: 
- array(json) : structuré | vide si aucun résultat

### Structure : 
- ingredient (array):
  
  [
  '-> suggested (bool)
  
  '-> confidence (number)
  
  '-> value (string)
  
  '-> type (string)
  
  ],
  
  [
  
  '-> confidence (number)
  
  '-> value (string)
  
  '-> type (string)
  
  ]
  
- suggested (optionnel): certifie si la valeur correspond
- confidence : détermine la sureté du résultat de 0 à 1
- value : l'ingrédient trouver
- type : type de donnée

### Exemple :
url/nashi/web/wit/?message=i%20have%20some%20milk%20and%20beacon