Documentation antérieure : https://redmine.larhra.fr/issues/909.

Les numéros non cliquables renvoient vers une demande ouverte dans Redmine : https://redmine.larhra.fr/projects/symogih-cidoc-crm/issues.

## Anonyme

### Commentaires

* Peut lire les commentaires.

### Projets

* Peut lire les projets.

### Espaces de noms

* Peut lire les espaces de noms publiés.
* Peut lire les espaces de noms ongoing rendus visibles.

### Profils

* Peut lire les profils publiés.
* Peut lire les profils ongoing rendus visibles.

### Domaines

* Peut lire les domaines publiés.
* Peut lire les domaines rendus visibles ([#144](../../issues/144)).

## Utilisateur enregistré

A les droits de l'utilisateur anonyme et :

### Commentaires

* Peut déposer des commentaires.

### Projets

* Peut créer un projet (#883)
* Peut sélectionner un projet actif et gérer l'affichage des espaces de noms (#804)

### Espaces de noms

* Peut exporter un espace de noms publié en docx ou rdfs/owl.
* Peut exporter un espace de noms ongoing rendu visible par le projet.

### Profils

* Peut exporter un profil publié en rdfs/owl ou json.
* Peut exporter un profil ongoing rendu visible par le projet.

### Domaines

* Peut exporter un domaine publié en rdfs/owl ou json.
* Peut exporter un domaine ongoing rendu visible par le projet ([#144](../../issues/144)).

## Observateur [Observer] [id 4]

A les droits de l'utilisateur enregistré et :

### Espaces de noms

* Peut lire l'espace de noms ongoing caché associé au projet ([#15](../../issues/15)).
* Peut sélectionner l'espace de noms ongoing caché associé au projet dans son tableau de bord ([#14](../../issues/14)).
* Peut exporter l'espace de noms ongoing caché du projet en docx ou owl.
* Peut lire les notes internes associées aux espaces de noms du projet (#1007).

### Profils

* Peut lire un profil caché associé au projet ([#15](../../issues/15)).
* Peut exporter les profils ongoing cachés du projet en rdfs/owl ou json.
* Peut lire les notes internes associées aux profils du projet.

### Domaines

* Peut lire un domaine ongoing non rendu visible associé au projet ([#144](../../issues/144)).
* Peut lire les notes internes associées aux domaines du projet.

## Membre d'un projet (non créateur, non gestionnaire) [Member] [id 3]

A les droits de l'observateur et :

### Espaces de noms

* Peut écrire dans l'espace de noms ongoing associé au projet.

### Profils

* Peut écrire dans le ou les profils ongoing associés au projet.

### Domaines

* Peut écrire dans le ou les domaines ongoing associés au projet ([#144](../../issues/144)).

## Gestionnaire d'un projet (non créateur) [Manager] [id 2]

A les droits d'un membre d'un projet et :

### Projets

* Peut ajouter/supprimer des membres non gestionnaires (#816).
* Ne peut pas donner de droits supplémentaires à un autre membre.

### Espaces de noms

* Peut créer un espace de noms (#884).
* Peut gérer les identifiants d'un espace de noms (#981).
* Peut gérer les URI d'un espace de noms (#967 - #985).
* Peut modifier les propriétés texte et labels d'un espace de noms publié.
* Peut modifier les propriétés texte et labels d'un espace noms obsolète ([#86](../../issues/86)).
* Peut supprimer une relation (hiérarchie, autres relations) de l'espace de noms ongoing associé au projet (#918).
* Peut valider/dévalider les entités de l'espace de noms ongoing associé au projet ([#121](../../issues/121)).

### Profils

* Peut créer un profil (#885).
* Peut modifier les propriétés texte et labels d'un profil publié.
* Peut modifier les propriétés texte et labels d'un profil obsolète ([#17](../../issues/17)).

### Domaines

* Peut créer un domaine ([#141](../../issues/141)).
* Peut modifier les propriétés texte et labels d'un domaine publié.
* Peut modifier les propriétés texte et labels d'un domaine obsolète.

## Administrateur d'un projet [Administrator] [id 1]

Par défaut, l'administrateur d'un projet est son créateur.

A les droits d'un gestionnaire d'un projet et :

### Projets

* Peut créer un sous-projet ([#85](../../issues/85)).
* Peut ajouter/supprimer des membres en leur accordant tous les statuts (#816).
* Peut ajouter/supprimer des droits de gestionnaire à un membre (#816).
* Peut ajouter/supprimer des droits d'administrateur à un membre avec la restriction suivante : l'administrateur d'un sous-projet ne peut pas supprimer les droits d'administration à un administrateur du projet racine (#816).

### Espaces de noms

* Peut autoriser la visibilité d'un espace de noms ongoing (#975).
* Peut changer le statut de l'espace de noms ongoing associé au projet (#904).

### Profils

* Peut modifier le projet d'appartenance d'un profil root (#1016).
* Peut associer un profil à l'API du projet (#936).
* Peut changer le statut du ou des profils ongoing associés au projet (#893).
* Peut créer un nouveau profil ongoing à partir d'un profil publié (#905).
* Peut autoriser la visibilité d'un profil ongoing (#975).

### Domaines

* Peut modifier le projet d'appartenance d'un domaine ([#159](../../issues/159)).
* Peut forcer la connexion d'un domaine ongoing à l'API ([#144](../../issues/144)).
* Peut associer un domaine à l'API du projet ([#143](../../issues/143)).
* Peut changer le statut du ou des domaines ongoing associés au projet.
* Peut créer un nouveau domaine ongoing à partir d'un domaine publié.
* Peut autoriser la visibilité d'un domaine ongoing ([#144](../../issues/144)).

### Vocabulaires

* Peut paramétrer la connexion à un thésaurus Opentheso (#1047).