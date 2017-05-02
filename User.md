# Post User

Permet de créer un utilisateur

### URL : 
url/nashi/web/user/post/
### Paramétre d'entrée dans le body : 
- email (string): Contient l'email de l'utilisateur
- token (string): Token google
- firstname (string) : prénom de l'utilisateur
- lastname (string) : nom de famille de l'utilisateur

### Paramétre de sortie: 
- En développement pour l'instant aucun
Code retour 200

### Exemple :
url/nashi/web/user/post/
{"email":"test@gmailtest.com","token":"jesuisuntokengoogle"}

# Get User

Permet de récupérer un utilisateur

### URL : 
url/nashi/web/user/get/{id}/
### Paramétre d'entrée dans le body : 
- {id} : id de l'utilisateur

### Paramétre de sortie: 
- id : id de l'utilisateur
- email : email de l'utilisateur
- googleToken :  L'id de google pour cet utilisateur

### Exemple :
url/nashi/web/user/post/1
{"id":1,"email":"test@gmailtest.com","googleToken":"JeSuisUnTokenGoogle"}