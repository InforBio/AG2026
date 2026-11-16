# 5. Annexes

Cette page regroupe différentes solutions utilisées dans Galaxy au cours des travaux pratiques 



--------------------------------------------------------------------------------
## Modifier le type des données

Il peut arriver qu'un fichier, pourtant présent dans votre historique, ne soit pas visible en entrée d'un outil Galaxy. Par exemple il peut arriver que le fichier fastq que vous avez chargé dans votre historique n’apparait pas comme disponible dans l’outil Bowtie.

Pour régler ce problème, vous devez réaliser une conversion du type de fichier. L’outil attend un fichier au format fastqsanger et il est pour le moment seulement fastq.gz. 

Pour changer le type d’un fichier, il faut cliquer sur l’icône en forme de crayon. Puis aller dans l’onglet « Datatype ».

![Changer le type des données](img/annexes/change_datatype1.png "Changer le type des données")

Dans le menu déroulant remplacer « fastq.gz », le type actuel, par « fastqsanger.gz ». Puis cliquer sur "Changer le format des données"

![Changer le type des données](img/annexes/change_datatype2.png "Changer le type des données")


--------------------------------------------------------------------------------
## Copier des fichiers entre histoires

Pour utiliser dans votre histoire actuel un fichier situé dans un autre histoire il faut procéder de la façon suivante :

1. Choisir "Copier les jeux de données" depuis le menu "roue crantée" en haut à droite
2. Sélectionner les fichiers qui vous intéressent depuis l'histoire source vers l'histoire de destination, vous pouvez aussi indiquer le nom d'une nouvelle histoire
3. Cliquez sur "Copy History Items"

![Copie entre histoires](img/annexes/history_copie.png "Copie de données entre histoires")


--------------------------------------------------------------------------------
## Extraire des éléments d'une collection

Pour extraire des éléments d'une collection, utilisez l'outil ***Extract dataset*** en sélectionnant les fichiers à extraire les un après les autre grâce à leur numéro d'index dans la collection.
	
![Extraire un élément d'une collection](img/annexes/extract_dataset.png "Extraire un élément d'une collection")


--------------------------------------------------------------------------------
## Partage de fichiers dans Galaxy

### Isoler les données à partager dans une histoire dédidée

La première étape consiste à copier les données à partager dans une nouvelle histoire.

![Nouvelle histoire](img/annexes/history_new.png "Nouvelle histoire")

Sélectionnez cette nouvelle histoire, supprimez la collection, affichez les éléments invisibles et rendez-les visibles

![Suppression d'une collection](img/annexes/history_collection_delete.png "Suppression d'une collection")
![Affichage des éléments invisibles](img/annexes/history_unhidde.png "Affichage des éléments invisibles")

Renommez vos éléments pour les rendre plus facile à trouver.

### Partager votre histoire

Pour partager votre histoire, il faut tout d'abord sélectionner « Partager et Publier » dans le menu d'option tout en haut à droite puis choisir « Make History Accessible ».

![Partage d'historique](img/annexes/history_share1.png "Partage d'historique")
![Partage d'historique](img/annexes/history_share2.png "Partage d'historique")

Retournez de nouveau dans le menu en haut à droite, cliquez sur « Exporter l’historique dans un fichier » puis sur le lien "Click here to generate a new archive for this history".

![Export d'historique](img/annexes/history_export.png "Export d'historique")

**Conserver ce lien car c'est lui qui vous permet de partager votre histoire avec d'autres serveurs Galaxy.** Vous pouvez aussi cliquer sur le lien pour récupérer l'historique en local. Attention les données génomiques peuvent être volumineuses !

![URL de l'historique](img/annexes/history_url.png "URL de l'historique")

### Importer une histoire partagée

Pour importer une histoire partagé, allez dans le menu "Utilisateur" puis choisir "Histories". Cliquez sur "Import history" en haut à droite.

![Import d'histoire](img/annexes/history_import.png "Import d'histoire")

Sélectionnez "Export URL from another Galaxy instance" puis collez l'URL de l'histoire que vous voulez récupérer dans le champ "Archived History URL".

![Import d'histoire](img/annexes/history_upload1.png "Import d'histoire")
![Import d'histoire](img/annexes/history_upload2.png "Import d'histoire")

Une fois importé, pensez à le renommer pour lui donner un nom plus explicite.

