# Structure de la base EcoViz

La base de données est de type *MongoDB*.

## Liste des entités

### Location 

| Nom du champ  | Type     |
| :------------ |:---------|
| id            | String   |
| street        | String   | 
| city          | String   |
| zip_code      | String   |
| country       | String   |
| longitude     | Double   |
| latitude      | Double   |

### Tag 

| Nom du champ  | Type     |
| :------------ |:---------|
| id            | String   | 
| name          | String   |

### User 

| Nom du champ  | Type                  |
| :------------ |:----------------------|
| id            | String                | 
| username      | String                |
| password      | String `(encrypted)`  | 
| roles         | String[]              |

Je suppose que `roles` est un array de chaînes de caractères brut 
(sans se baser sur une Enum).

### Organization

| Nom du champ  | Type     |
| :------------ |:---------|
| id            | String   | 
| name          | String   |
| description   | String   |
| locations     | String[] |
| tags          | String[] |

Je suppose que `locations` et `tags` sont des array
contenant les `id` des entités `Location` et `Tag`.

