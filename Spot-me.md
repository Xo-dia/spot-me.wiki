Le chef d'œuvre n'est pas un concours de start-up, pas une innovation, pas non plus un produit fini, pas même un MVP. C'est plutôt un prototype 

## A Project spot-me

Le projet sport me permet de géolocaliser des événement des bons plans des bonnes Tables pour les partager avec ma communauté. L'application s'adresse au grand public et qui utilisera majoritairement son téléphone portable. Cependant elle sera utilisable avec un ordinateur de bureau.

## Principales fonctionnalités
Les utilisateur pourrons :
- Créer un compte (visiteur)
- S'authentifier (Anonyme)
- Modifier un mot de passe (Spoter)
- Ajouter des spots (Spoter)
- Modifier des spots (Spoter)
- Supprimer des spots (Spoter)
- Consulter ses propres spots (Spoter)
- Accéder au spots des autre utilisateurs (Tout le monde)
- Ajouter des spots en favoris (Spoter)
- Retrouver des spots favoris (Spoter)

## Acteurs (rôles)
- Visiteur : un futur utilisateur (prospect) qui n'a pas créer de compte 
- Anonyme : un utilisateur enregistrer qui n'est pas encore authentifier
- Membre (Spoter): Utilisateur authentifier et qui partage ses spots.

## Divers
- Persona : utilisateur idéal avec son identité, culture, objectifs ( raison pour laquelle il utilise l'application) et frustrations
- Benchmark, SNOT, MOSCOW
- Gestion de projet
- A partir du moment où des fonctionnalités sont détaillés: maquettage, charte graphique, (couleurs, iconographie, polices)

## Conception et modélisation de la Base De Donnée

### Dictionnaire de données

#### Entité :  spot

| Attribut | Type | Longueur/précision | Obligatoire | Exemple
| --- | --- | ---- | --- | --- |
| **Nom** | Texte | 200 | Oui | Bowling des Dunes
| Description | Texte | 2000 | Non | Super Bowling en famille
| Image | texte | 60 finalement 41 | Non | Bla-bla-bla.png
| **Latitude** | Décimal | 9,6 | Oui | 48.862725
| **Longitude** | Décimal | 9,6 | Oui | 2.287592
#### Entité : catégorie

| Attribut | Type | Longueur/précision | Obligatoire | Exemple 
| --- | --- | --- | --- | --- |
| Nom | Texte | A00 | Oui | Restaurant

### Modèle conceptuel des Données (MCD)
![EA spot](https://github.com/DeHemCe/spot-me/assets/153816916/f56fa354-6d54-4088-8a18-af1dacecbbc7)

### Modèle conceptuel de Données Relationnels (MLD - R)
![MLD spot](https://github.com/DeHemCe/spot-me/assets/153816916/46bee709-aff8-4d00-8dd1-283eb6453f6c)

### Modèle physique des données
``` SQL
CREATE TABLE t_spots(
   spot_name VARCHAR(200),
   spot_lat DECIMAL(9,6),
   spot_lng DECIMAL(9,6),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(60 / 41),
   CONSTRAINT t_spots_pkey PRIMARY KEY(spot_name, spot_lat, spot_lng)
);
```

## Implémentation de la base de donnée

### Script DDL de mise en place de la base de données

``` sql
DROP TABLE IF exists t_spots;

CREATE TABLE t_spots(
	id_spot INT GENERATED ALWAYS AS IDENTITY, 
  	spot_name VARCHAR(200),
  	spot_lat DECIMAL(9,6),
  	spot_lng DECIMAL(9,6),
  	spot_desc VARCHAR(2000),
  	spot_img VARCHAR(60),
  	CONSTRAINT t_spots_pkey PRIMARY KEY(id_spot),
  	CONSTRAINT t_spots_ukey UNIQUE (spot_name, spot_lat, spot_lng)
);
```

### SCRIPT D4INITIALISATION DES DONN2ES
```SQL
DELETE FROM t_spots;

INSERT INTO t_spots (spot_name, spot_lat, spot_lng) values
("CLUB DE TIR JEANNE D'ARC", 48.839888, 2.3456723);
```
