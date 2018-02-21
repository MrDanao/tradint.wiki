# Trad'INT
## Présentation
Ce site Web est le résultat du produit à fournir dans le cadre du projet de base de données de la FIPA de Télécom SudParis.

Ce site permet la vente, l'achat, l'échange et le don d'objets entre les étudiants et le personnel du campus de TMSP. Il est inspiré du principe de Leboncoin. Etant un Minimal Viable Product, ce site n'a pas pour objectif d'être mis en production (pour le moment...).

Le site est principalement codé en HTML, PHP, CSS (Bootstrap) et JavaScript.

URL du site : [https://tradint.dantran.fr](https://tradint.dantran.fr)

## Base de données
### Schéma conceptuel
![schéma conceptuel de donnée](https://raw.githubusercontent.com/MrDanao/tradint/master/bdd_backup/schema.png)
### Script SQL de création de la base de données
[Voir le code source du script SQL.](https://github.com/MrDanao/tradint/blob/master/bdd_backup/sql_script_build_db_from_scratch.sql)   
Ce script SQL met en place la base de données `tradint` sans données additionnelles.
### PhpMyAdmin
Pour visualiser la base de données `tradint` avec le droit SELECT seulement :   
URL : [https://dantran.fr/phpmyadmin](https://dantran.fr/phpmyadmin)   
Username & Password : `reviewtradint`
## Fonctions PHP
>**Fichier concerné** : `includes/functions.php`
>
Ce fichier rassemble la plupart des fonctions PHP utilisées dans l'ensemble de ce site Web. Le tableau suivant rappelle le nom des fonctions et leur objectif :

|Nom de la fonction|Paramètre(s)|Valeur(s) retournée(s)|Objectif|Description|
|--|--|--|--|--|
|`isLogged()`|Aucuns|`true` ou `false`|Détermine si une session utilisateur est en cours.|Lorsque l'utilisateur se connecte avec succès, le nom de l'utilisateur est stocké dans la variable `$_SESSION['pseudo']`. Cette fonction détermine qu'une session est établie si `isset($_SESSION['pseudo'])`|
|`connectDB()`|Aucuns|Un objet représentant la connexion au serveur MySQL.|Établie une connexion à la base de données.|La fonction `mysqli_connect()` est utilisée en y précisant l'adresse IP du serveur MySQL, l'utilisateur avec lequel les requêtes seront exécutées, son mot de passe et le base de donneés sélectionnée. Cette fonction est appelée pour chaque connexion à la base de données : `$select_db = connectDB();`|
|`checkUserInexistance()`|`$new_user`|`true` ou `false`|Vérifie l’inexistence d'un utilisateur Trad'INT dans la base de données.|Utilise une requête SQL de type SELECT pour vérifier l'existence de `$new_user` dans la base de données. Cette fonction est notamment utilisée pour la page d'inscription et de connexion.|
|`HashAndSalting()`|`$passwd_clair`|Une liste contenant le mot de passe haché sécurisé et son salt associé : `array($hashed_passwd, $salt)`|Hache un mot de passe et génère un salt.|Hache un mot de passe renseigné en clair en paramètre, de façon sécurisée, et génère un salt associé à l'aide de la fonction `password_hash()`. Cette fonction est utilisée dans la page d'inscription.|
|`insertUserDB()`|`$pseudo`, `$email`, `$phone`, `$localisation`, `$passwd`|`true` ou `false`|Crée un nouvel utilisateur Trad'INT.|Ajoute un nouvel utilisateur dans la base de données. Les variables indiquées en paramètres proviennent du formulaire d'inscription. Un mot de passe sécurisé et un salt sont créés à l'aide de `HashAndSalting()`. Cette fonction est utilisée dans la page d'inscription.|
|`rmUser()`|`$pseudo`|`true` ou `false`|Supprime un utilisateur Trad'INT.|Supprime toutes les images associées aux annonces de l'utilisateur, toutes les annonces associées à l'utilisateur et son identifiant et coordonnées de la base de données. Cette fonction est utilisée dans la page des paramètres du compte utilisateur où l'utilisateur a la possibilité de supprimer son compte.|
|`checkPassword()`|`$pseudo`, `$passwd_clair`|`true` ou `false`|Vérifie la validité du mot de passe d'un utilisateur par rapport à la base de données.|Récupère le salt associé à l'utilisateur. Hache le mot de passe renseigné en clair avec la fonction `password_hash()` en utilisant le salt récupéré. L'authentification est valide si le mot de passe haché correspond à celui stocké dans la base de données. Cette fonction est utilisée dans la page de connexion, dans les modules de changement de mot de passe et de suppression d'un compte utilisateur.|
|`changePassword()`|`$pseudo`, `$new_passwd`, `$new_passwd_confirm`|`true` ou `false`|Change le mot de passe d'un utilisateur.|Appelle `HashAndSalting()` et insère le nouveau mot de passe d'un utilisateur dans la base de données. Cette fonction est utilisée dans le module de changement de mot de passe dans la page des paramètres du compte utilisateur.|
|`connectUser()`|`$pseudo`, `$passwd_clair`|`true` ou `false`|Connecte un utilisateur (session).|Appelle les fonctions `checkUserInexistence()` et `checkPassword()` pour valider les bons identifiants renseignés dans la page de connexion.|
|`showAccueilAnnonce()`|Aucuns|Code HTML avec `echo`.|Affiche les dernières annonces postées et un navigateur de page.|Le début de la fonction récupère toutes les bonnes valeurs permettant une bonne pagination. Ensuite, elle récupère les dernières annonces par tranche (page) via une requête SQL. Cette fonction est utilisée dans la page d'accueil.|
|`showAnnonce()`|Aucuns|Code HTML avec `echo`.|Affiche une page dédiée à une annonce.|Via une requête SQL, toutes les coordonnées et images associées à l'annonce sont récupérées.|
|`isPhoto()`|`$photo`|String|Retourne le nom du fichier photo si le fichier existe.|Lors de l'ajout d'une annonce, la photo2 et photo3 sont facultatives. Si elles sont uploadées, alors la fonction retourne le nom du fichier, sinon la chaîne de caractère `"NULL"`. Cette distinction permettra à la fonction `addAnnonce()` de savoir si un fichier photo doit être uploadé et stocké dans le serveur et la base de données.|
|`UploadInsertPhoto()`|`$photo`, `$id`, `$number`, `$link`|`true` ou `false`|Stocke une photo dans le serveur, met à jour les images associées à une annonce de la base de données.|Lors de l'ajout d'annonce ou modification d'une annonce, cette fonction stocke l'image dans le serveur. Selon l'identifiant de l'annonce et le format de la l'image (png ou jpg), le nom du fichier photo stocké possède une syntaxe particulière : `<$id>_p<$number>.<png/jpg>`. Le paramètre `$link` permet seulement de modifier un chemin relatif en fonction du répertoire courant à partir duquel la fonction est appelée.|
|`addAnnonce()`|`$utilisateur`, `$titre`, `$typeAnnonce`, `$categorie`, `$description`, `$prix`, `$photo1`, `$photo2`, `$photo3`|Redirection `header()` ou message de debug.|Ajoute une nouvelle annonce.|Ajoute une nouvelle annonce dans la base de données et stocke les images uploadées dans le serveur via la fonction `UploadInsertPhoto()`. Cette fonction est utilisée dans la page pour poster une annonce.|
|`rmAnnonce()`|`$pseudo`, `$reference`|`true` ou `false`|Supprime une annonce.|Supprime une annonce de la base de données et les images associées à l'annonce. Cette fonction est utilisée dans la page de gestion des annonces dans laquelle l'utilisateur a la possibilité de supprimer une ou plusieurs annonces.|
|`showUserAnnonce()`|Aucuns|Code HTML via `echo`.|Affiche les annonces d'un utilisateur.|Cette fonction est utilisée dans la page de gestion des annonces d'un utilisateur. Elle ressemble à `showAccueilAnnonce()` mais elle est ajoute un bouton de suppression et de modification.|
|`isFileUp()`|`$filePhoto`|Type `file` ou string `"NULL"`.|Détermine si un fichier photo est uploadé.|Si une photo2 ou photo3 n'est pas uploadée alors la fonction retourne le string `"NULL"`. Ce string est utilisé pour compléter les requêtes SQL.|
|`usedForSearch()`|`$critere`|String|Complète une variable qui sera utilisée dans l'URL (GET).|Cette fonction est utilisée dans le module de recherche d'annonce. Les critères de recherche n'étant pas tous obligatoires, si un champ tel que Catégorie n'est pas précisé, alors la variable contiendra le string `"%"` qui sera utilisé dans la requête SQL.|
|`recherche()`|`$getRecherche`, `$getCategorie`, `$getTypeAnnonce`, `$getLocalisation`|Code HTML avec `echo`.|Affiche les annonces correspondant aux critères de recherche.|Cette fonction est utilisée dans le module de recherche d'annonce du site. Elle récupère les variables contenues dans l'URL (GET) et effectue une requête SQL récupérant toutes les annonces répondant aux critères de recherche. La fonction ajoute en plus au navigateur de page.|
|`showOptions()`|`$table`|Code HTML avec `echo`|Liste dynamiquement les différentes options.|Certains formulaires du site contiennent les listes Catégories, Localisation et Type d'Annonce. Cette fonction permet de générer le code HTML `<select><option>` en fonction du contenu des tables de la base de données.|
|`showOptionsModify()`|`$table`, `$selected`|Code HTML avec `echo`.|Liste dynamiquement les différentes options et positionne directement l'élément selectionné par défaut.|Certains formulaires du site contiennent les listes Catégories, Localisation et Type d'Annonce. Cette fonction permet de générer le code HTML `<select><option>` avec l'attribut `selected` en fonction de informations de la base de données.|
|`getDataAnnonce()`|`$pseudo`, `$reference`|Liste de variables : `array($nom, $description, $typeAnnonce, $typeAnnonceID, $categorie, $categorieID, $prix, $photo1, $photo2, $photo3)`.|Récupère les données d'une annonce.|Cette fonction est utilisée dans la page de modification d'une annonce qui nécessite toutes les données d'une annonce.|
|`modAnnonce()`|`$reference`, `$titre`, `$typeAnnonce`, `$categorie`, `$description`, `$prix`|Redirection `header()` ou message de debug.|Modifier une annonce.|Le contenu des paramètres provient du formulaire de modification d'annonce. Cette fonction est utilisée dans la page de modification d'une annonce.|
|`rmPhoto()`|`$reference`, `$photoToDel`, `$number`|Rien|Supprime une image.|Supprime une image du serveur et de la base de données. Cette fonction est utilisée dans la page de modification d'une annonce.|
|`getUserLocalisation()`|`$pseudo`|String|Donne la localisation d'un utilisateur.|Retourne l'identifiant de la localisation d'un utilisateur via une requête SQL.|
|`changeLocalisation()`|`$pseudo`, `$newLocalisation`|`true` ou `false`|Change la localisation d'un utilisateur.|Change la localisation d'un utilisateur via une requête SQL.|

## Guide d'utilisation du site et remarques techniques

### Couverture

>**Fichier concerné** : `index.html`

Cette page est la couverture du site Trad'INT.

***

### Accueil

>**Fichier concerné** : `accueil.php`

Cette page fait office d'accueil pour le site. Elle inclut une barre de navigation tout en haut de l'écran permettant d'être redirigé vers cet accueil et la page permettant de poster une annonce. Cette barre est présente sur l'ensemble des pages du site Trad'INT. Des redirections sont ajoutées en fonction de l'état d'une session utilisateur :
* Si aucun utilisateur n'est connecté : redirections vers les pages d'inscription et connexion.
* Si un utilisateur est connecté : redirection vers son gestionnaire de compte et d'annonce et un bouton de déconnexion.
> La fonction `isLogged()` est exploitée pour vérifier l’existence d'une session utilisateur.

Enfin, les annonces postées sont affichées et triées par date d'ajout (les plus récentes en premier). Le nombre d'annonces affichées est délimité par un navigateur de page.
> La fonction `showAccueilAnnonce()` est exploitée ici.

Un moteur de recherche d'annonce figure également dans l'accueil. Il permet de rechercher des annonces selon plusieurs critères : le titre, la catégorie, la localisation et le type d'annonce.
> La fonction `recherche()` est utilisée. Cette fonction redirige l'utilisateur dans la page `recherche.php` avec une URL contenant les variables associées aux critères de recherche. Ces variables sont récupérées avec `GET`.
> Le critère par titre impose que la chaîne de caractères renseignée doit être présent dans un enregistrement de la base de données : `LIKE %chassures taille 42%`.

***

### Recherche

>**Fichier concerné** : `recherche.php`

Cette page est dédiée au moteur de recherche d'annonce. Sa structure est presque semblable à la page d'accueil.
> La fonction `recherche()` est utilisée.

***

### Inscription

>**Fichier concerné** : `inscription/index.php`

Cette page permet à un internaute de s'inscrire sur Trad'INT. Les informations demandées sont : pseudo, email, numéro de téléphone, localisation (U1, U2, ... , externe) et un mot de passe.
> Les principales fonctions exploitées :
> *  `checkUserInexistance()` :
> Pour vérifier l'inexistence d'un utilisateur dans la base de données. 
> * `HashAndSalting()` :
> Pour générer un salt unique à ce mot de passe et hacher une combinaison du mot de passe en clair et du salt (au format binaire) pour ne stocker aucunes traces du mot de passe en clair ou simplement hacher dans le serveur/base de données.
> * `insertUserDB()` :
> Pour ajouter l'utilisateur dans la base de données.
> 
> Une fonction JavaScript teste les caractères inscrits dans le formulaire. En effet, le pseudo ne doit posséder que des lettres minuscules ou majuscules, des chiffres, des tirets ou des underscores. Le mot de passe doit avoir une longueur de X caractères minimum.

Si une session utilisateur est déjà établie, alors l'utilisateur qui tentera d'accéder à cette page sera redirigé vers la page d'accueil.
> La fonction `isLogged()` est vérifiée au tout début du code PHP de la page.

***

### Connexion

>**Fichier concerné** : `connexion/index.php`

Cette page permet à un internaute de se connecter à l'aide de son pseudo et mot de passe.
> Les principales fonctions exploitées :
> *  `connectUser()` :
> Pour vérifier les bons identifiants renseignés par l'internaute.
> * `checkUserInexistance()` :
> Pour vérifier l'existence de l'utilisateur.
> * `checkPassword()` :
> Dans le cas où l'utilisateur existe, le mot de passe renseigné est traité (hashing et salting) et comparé au mot de passe stocké dans la base de données.

 Si une session utilisateur est déjà établie, alors l'utilisateur qui tentera d'accéder à cette page sera redirigé vers la page d'accueil.
> La fonction `isLogged()` est vérifiée au tout début du code PHP de la page.

***

### Poster une annonce

>**Fichier concerné** : `poster/index.php`

Cette page permet à un utilisateur connecté de poster une nouvelle annonce. Les champs à renseigner sont les suivants : titre, type d'annonce, catégorie, description, prix (si type Vente), une image obligatoire et deux autres images facultatives.
> La fonction `addAnnonce()` est principalement utilisée. Sachant que deux autres images sont facultatives,  cette fonction repose également sur `isFileUp()`, `isPhoto()` et `UploadInsertPhoto()` qui permettent le traitement et stockage des images chargées dans le formulaire.

Si une session utilisateur n'est pas établie, alors l'utilisateur qui tentera d'accéder à cette page sera redirigé vers la page de connexion.
> La fonction `isLogged()` est vérifiée au tout début du code PHP de la page.

***

### Annonce

>**Fichier concerné** : `annonce.php`

Cette page est la fiche dédiée à une annonce. Elle y présente le titre, les images ainsi que toutes les autres informations concernant l'annonce.
> Cette page exploite la fonction `showAnnonce()` qui récupère toutes les informations de l'annonce dans la base de données et génère un code HTML pour la mise en page de l'annonce. L'affichage d'une annonce spécifique s'effectue grâce au renseignement de la référence de l'annonce dans l'URL : `annonce.php?ref=1234`.

Un bouton figure en-dessous de l'annonce afin de montrer les cordonnées du vendeur uniquement si l'internaute est connecté.
> Cette vérification est faite avec la fonction `isLogged()`.

***

### Gestion du compte : Paramètres

>**Fichier concerné** : `compte/parametres/index.php`

Cette page offre la possibilité à l'utilisateur connecté de changer sa localisation (en imaginant un déménagement à l'intérieur ou hors du campus), de modifier son mot de passe et supprimer son compte (impliquant la suppression de ses annonces dans un premier temps).
> Les principales fonctions exploitées :
> * `changeLocalisation()` :
> Pour modifier sa localisation.
> * `changePassword()` :
> Pour modifier son mot de passe.
> * `rmUser()` :
> Pour supprimer les annonces de l'utilisateur, les images stockées dans le serveur puis son compte de la base de données.

Si une session utilisateur n'est pas établie, alors l'utilisateur qui tentera d'accéder à cette page sera redirigé vers la page de connexion. Cette vérification est effectué dans toute la partie Gestion du compte.
> La fonction `isLogged()` est vérifiée au tout début du code PHP de la page.

***

### Gestion du compte : Mes annonces

>**Fichier concerné** : `compte/mesannonces/index.php`

Cette page liste toutes les annonces de l'utilisateur connecté. Pour chaque annonce, un bouton Supprimer et Modifier apparaissent.
> La fonction `showUserAnnonce()` est utilisée. Elle inclut également un navigateur de page. 

***

### Gestion du compte : Modification et Suppression d'une annonce

>**Fichiers concernés** :
> - `compte/mesannonces/modify.php`
> - `compte/mesannonces/delete.php`

Lors de la suppression d'une annonce, toutes ses photos sont supprimées du serveur ainsi que l'enregistrement de la base de données.
> La fonction `rmAnnonce()` est utilisée. La suppression d'une annonce fait appel à l'ajout de la référence de l'annonce dans l'URL : `delete.php?ref=1234`.

La page de modification d'une annonce permet de modifier toutes les informations d'une annonce.
> Les principales fonctions exploitées :
> * `modAnnonce()` :
> Pour modifier les champs texte.
> * `modPhoto()` :
> Pour échanger de photo.
> * `rmPhoto()` :
> Pour supprimer une photo (ex : une photo facultative).
>
> Cette page cible la bonne annonce avec l'URL : `modify.php?ref=1234`.