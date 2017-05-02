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
- id (integer) : id de l'utilisateur
Code retour 200

### Exemple :
url/nashi/web/user/post/
{"id":"3"}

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