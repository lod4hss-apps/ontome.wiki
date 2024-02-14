Former documentation: https://redmine.larhra.fr/issues/909

## Anonyme

* Droit de lecture uniquement, membre du Projet public. 

## Utilisateur enregistré

* Peut sélectionner un projet actif et gérer l'affichage des espaces de noms (#804)
* Peut créer un projet (#883)
* Peut déposer des commentaires.
* Peut exporter un espace de noms publié en docx ou rdfs/owl.
* Peut exporter un profil publié en rdfs/owl ou json.
* Peut exporter un domaine en rdfs/owl ou json.

## Administrateur d'un projet [Administrator] [id 1]

* Par défaut, l'administrateur d'un projet est son créateur.

### Projets

* Peut créer un sous-projet (#914).
* Peut ajouter/supprimer des membres (#816).
* Peut ajouter/supprimer des droits de gestionnaire à un membre (#816).
* Peut ajouter/supprimer des droits d'administrateur à un membre avec la restriction suivante : l'administrateur d'un sous-projet ne peut pas supprimer les droits d'administration à un administrateur du projet racine (#816).

### Espaces de noms

* Peut créer un espace de noms (#884).
* Peut écrire dans l'espace de noms ongoing associé au projet.
* Peut gérer les identifiants d'un espace de noms (#981).
* Peut gérer les URI d'un espace de noms (#967 - #985 - [#19](../../issues/19)).
* Peut gérer la liste des espaces de noms associés (#816).
* Peut valider/dévalider les entités de l'espace de noms ongoing associé au projet (#911).
* Peut modifier les propriétés texte et labels d'un espace de noms publié.
* Peut modifier les propriétés texte et labels d'un espace noms obsolète ([#86](../../issues/86)).
* Peut supprimer une relation (hiérarchie, autres relations) de l'espace de noms ongoing associé au projet (#918).
* Peut voir les notes internes associées aux espaces de noms du projet (#1007).
* Peut autoriser la visibilité d'un espace de noms ongoing (#975).
* Peut sélectionner l'espace de noms ongoing caché du projet dans son tableau de bord [#14](../../issues/14).
* Peut changer le statut de l'espace de noms ongoing associé au projet (#904).
* Peut exporter l'espace de noms ongoing du projet en docx ou owl.

### Profils

* Peut créer un profil (#885).
* Peut écrire dans le ou les profils ongoing associés au projet.
* Peut modifier le projet d'appartenance d'un profil root (#1016).
* Peut associer un profil à l'API du projet (#936).
* Peut changer le statut du ou des profils ongoing associés au projet (#893).
* Peut créer un nouveau profil ongoing à partir d'un profil publié (#905).
* Peut autoriser la visibilité d'un profil ongoing (#975).
* Peut exporter un profil ongoing en rdfs/owl ou json.

### Domaines

### Vocabulaires

* Peut paramétrer la connexion à un thésaurus Opentheso (#1047).

## Gestionnaire d'un projet (non créateur) [Manager] [id 2]

### Projets

* Peut ajouter/supprimer des membres non gestionnaires (#816).
* Ne peut pas donner de droits supplémentaires à un autre membre.

### Espaces de noms

* Peut créer un espace de noms (#884).
* Peut écrire dans l'espace de noms ongoing associé au projet.
* Peut gérer les identifiants d'un espace de noms (#981).
* Peut gérer les URI d'un espace de noms (#967 - #985).
* Peut modifier les propriétés texte et labels d'un espace de noms publié.
* Peut modifier les propriétés texte et labels d'un espace noms obsolète ([#86](../../issues/86)).
* Peut supprimer une relation (hiérarchie, autres relations) de l'espace de noms ongoing associé au projet (#918).
* Peut voir les notes internes associées aux espaces de noms du projet (#1007).
* Peut valider/dévalider les entités de l'espace de noms ongoing associé au projet (#911).
* Peut sélectionner l'espace de noms ongoing caché associé au projet dans son tableau de bord [#14](../../issues/14).
* Peut exporter l'espace de noms ongoing du projet en docx ou owl.

### Profils

* Peut créer un profil (#885).
* Peut écrire dans le ou les profils ongoing associés au projet.
* Peut exporter un profil ongoing en rdfs/owl ou json.

### Domaines

### Vocabulaires

* Peut paramétrer la connexion à un thésaurus Opentheso (#1047).

## Membre d'un projet (non créateur, non gestionnaire) [Member] [id 3]

### Projet

### Espaces de noms

* Peut écrire dans l'espace de noms ongoing associé au projet.
* Peut voir les notes internes associées aux espaces de noms du projet (#1007).
* Peut sélectionner l'espace de noms ongoing caché associé au projet dans son tableau de bord [#14](../../issues/14).
* Peut exporter l'espace de noms ongoing du projet en docx ou owl.

### Profils

* Peut écrire dans le ou les profils ongoing associés au projet.
* Peut exporter un profil ongoing en rdfs/owl ou json.

### Domaines

## Observateur [Observer] [id 4]

### Espaces de noms

* Peut lire l'espace de noms ongoing caché associé au projet.
* Peut sélectionner l'espace de noms ongoing caché associé au projet dans son tableau de bord [#14](../../issues/14).
* Peut exporter l'espace de noms ongoing du projet en docx ou owl.
* Peut voir les notes internes associées aux espaces de noms du projet (#1007).

### Profils

* Peut lire un profil caché.
* Peut exporter un profil ongoing en rdfs/owl ou json.
