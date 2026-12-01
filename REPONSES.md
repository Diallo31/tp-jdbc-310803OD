# Réponses - TP JDBC IsepCash

## Partie 1 : projet Maven

### Question 1
`groupId` identifie l'organisation, `artifactId` le nom du projet et `version` sa version. Ensemble, ils identifient un projet ou une bibliothèque dans Maven.

### Question 2
`C:\Users\DELL\.m2\repository\com\mysql\mysql-connector-j\9.1.0\mysql-connector-j-9.1.0.jar`

### Question 3
`com.google.protobuf:protobuf-java:4.26.1` apparaît. C'est une dépendance transitive : le pilote MySQL en a besoin, donc Maven la télécharge automatiquement.

### Question 4
`target` contient les classes compilées (`classes`, avec la copie de `db.properties`) et des fichiers de travail de Maven. On ne le pousse pas, car il est recréé à chaque compilation.

## Partie 2 : connexion

### Question 5
`Access denied for user 'isep'@'localhost' (using password: YES)`

### Question 6
`No suitable driver found for jdbc:mysql://localhost:3306/isepcash?allowPublicKeyRetrieval=true&useSSL=false`

Sans la dépendance, le pilote MySQL est absent. `DriverManager` ne trouve aucun pilote capable de traiter cette URL.

### Question 7
Toute personne ayant accès au dépôt pourrait lire le mot de passe. Il resterait aussi dans l'historique Git, même après suppression.

## Partie 3 : CREATE TABLE

### Question 8
`DROP TABLE IF EXISTS` supprime l'ancienne table pour pouvoir relancer le programme. Sans cette ligne, le deuxième lancement échoue car la table `compte` existe déjà.

### Question 9
`SHOW COLUMNS` renvoie des lignes à lire : `executeQuery` retourne un `ResultSet`. `executeUpdate` retourne seulement un nombre.

## Partie 4 : INSERT

### Question 10
`java.sql.SQLIntegrityConstraintViolationException : Duplicate entry '771234567' for key 'compte.PRIMARY'`

### Question 11
`java.sql.SQLSyntaxErrorException : You have an error in your SQL syntax ... near 'Diaye', 'STD', 0)'`

L'apostrophe de `N'Diaye` ferme la chaîne SQL trop tôt, et MySQL lit la suite comme du code SQL.

## Partie 5 : SELECT

### Question 12
Une `SQLException` (`Before start of result set`) : le curseur est placé avant la première ligne tant qu'on n'a pas appelé `rs.next()`.

### Question 13
`numero` est la clé primaire : la requête renvoie au maximum une ligne.

### Question 14
MySQL calcule la somme et n'envoie que le résultat. Cela consomme moins de mémoire et de réseau, et c'est plus rapide.

## Partie 6 : UPDATE

### Question 15
MySQL fait le calcul en une seule requête. En lisant puis réécrivant le solde depuis Java, on pourrait écraser une modification faite entre-temps.

### Question 16
Sans `WHERE`, tous les comptes auraient reçu le bonus. La méthode aurait renvoyé 5 au lieu de 2.

## Partie 7 : DELETE

### Question 17
`DELETE FROM compte` supprime les lignes (un `WHERE` est possible). `TRUNCATE TABLE compte` vide toute la table, sans `WHERE` ni annulation possible. `DROP TABLE compte` supprime les données et la table.

### Question 18
Un `SELECT` avec le même `WHERE`, pour voir les lignes concernées avant de les supprimer.

## Partie 8 : ALTER TABLE

### Question 19
`ville` est créée avec `NOT NULL DEFAULT 'Dakar'` : les lignes existantes reçoivent cette valeur. `courriel` n'a pas de valeur par défaut et accepte `NULL`.

### Question 20
com.mysql.cj.jdbc.exceptions.MysqlDataTruncation: Data truncation: Data too long for column 'titulaire' at row 1

MySQL refuse la modification car des noms dépassent 5 caractères. 
### Question 21
`lister()` n'utilise pas la colonne `courriel`. Sans `solde`, `rs.getString` fonctionnerait encore pour les autres colonnes, mais `rs.getLong("solde")` provoquerait une `SQLException` dans `selectionner` et `trouver`. Les requêtes SQL qui utilisent `solde` (ajout, dépôt, bonus, statistiques) échoueraient aussi.
