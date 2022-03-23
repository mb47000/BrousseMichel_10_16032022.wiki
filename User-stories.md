## Connexion
* #### _En tant que_ visiteur non inscrit (bénévole ou élève), _je veux_ créer un compte _afin_ d'utiliser les services proposés par le site web.

   **Critères d'acceptation :** **Étant donné que** je suis un visiteur non inscrit, **lorsque** je remplis et envois le formulaire d'inscription avec des données valides, **alors** mon compte utilisateur est créé.
***
* #### _En tant qu_'utilisateur inscrit, _je veux_ me connecter _afin_ d'accéder à mon espace personnel et utiliser les services proposés par le site web.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur inscrit, **lorsque** je remplis et envois le formulaire de connexion avec mes données valides, **alors** je dois accéder à mon espace utilisateur.
***
* #### _En tant qu_'utilisateur inscrit, _je veux_ réinitialiser mon mot de passe _afin_ de pouvoir récupérer l'accès à mon espace personnel si je perds mon mot de passe.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur inscrit, **lorsque** j'oublie ou perds mon mot de passe, **alors** je dois pouvoir réinitialiser mon mot de passe et me reconnecter avec.
***

## Dashboard

* #### _En tant qu_'utilisateur connecté, sur la page dashboard, _je veux_ pouvoir visualiser les tâches qui me concernent _afin_ d'avoir une vue d'ensemble des tâches que j'ai à traiter.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté, **lorsque** je me rends sur la page du dashboard, **alors** une section to-do contenant le récapitulatif des tâches issu de la page de gestion des tâches est présente.
***

* #### _En tant qu_'utilisateur connecté, sur la page dashboard, _je veux_ pouvoir visualiser la liste des événements à venir qui me concernent _afin_ d'avoir une vue d'ensemble pour pouvoir m'organiser en fonction.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté, **lorsque** je me rends sur la page du dashboard, **alors** une section contenant la liste des événements à venir issue de la page calendrier est présente.
***

* #### _En tant qu_'utilisateur connecté, sur la page dashboard, _je veux_ être notifié du nombre de messages non lu _afin_ de pouvoir les lires dans les meilleurs délais.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté, **lorsque** je me rends sur la page du dashboard, **alors** une section contenant un compteur de message non lu est présent.
***

## Chat

* #### _En tant qu_'utilisateur connecté, sur la page chat, _je veux_ pouvoir visualiser la liste de mes conversations avec mes contacts _afin_ d'interagir avec.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté, **lorsque** je me rends sur la page du chat, **alors** une section contenant la liste de mes conversations ouverte avec mes contacts s'affiche.
***

* #### _En tant qu_'utilisateur connecté, sur la page chat, _je veux_ pouvoir ajouter un contact _afin_ de communiquer avec.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté sur la page de chat, **lorsque** je clique sur le bouton pour ajouter un contact et que je rentre le pseudo d'un autre utilisateur dans la modale d'ajout de contact, **alors** une nouvelle conversation avec ce contact s'ajoute à la liste de mes conversations.
***

* #### _En tant qu_'utilisateur connecté, sur la page chat, _je veux_ pouvoir supprimer un contact _afin_ d'arrêter de communiquer avec.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté sur la page de chat, **lorsque** je clique sur le bouton pour supprimer un contact, **alors** la conversation avec ce contact est retirée de la liste de mes conversations.
***

* #### _En tant qu_'utilisateur connecté, sur la page chat, _je veux_ pouvoir ouvrir une conversation _afin_ de pouvoir en visualiser l'historique.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté sur la page de chat, **lorsque** je clique sur un des contacts de la liste des conversations, **alors** la conversation avec ce contact contenant l'historique des messages horodaté s'affiche, avec la photo de profil de l'expéditeur à côté de chaque message.
***

* #### _En tant qu_'utilisateur connecté, sur la page chat, avec une conversation ouverte, _je veux_ pouvoir envoyer un message _afin_ de communiquer avec mon contact.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté sur la page de chat et qu'une conversation est ouverte, **lorsque** je remplis le champ message de la conversation et que je valide l'envoi, **alors** le message et envoyé à mon contact et il est ajouté à l'historique de la conversation.
***

* #### _En tant qu_'utilisateur connecté, sur la page chat, avec une conversation ouverte, _je veux_ savoir si le message a été vu par le destinataire _afin_ d'accuser de la bonne réception du message.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté sur la page de chat et qu'une conversation est ouverte, **lorsque** je regarde le dernier message que j'ai envoyé, **alors** un indicateur visuel type chevron ou double chevron m'informe si le message a été lu.
***

## Calendrier

* #### _En tant qu_'utilisateur connecté, sur la page calendrier, _je veux_ pouvoir visualiser mes événements et rendez-vous à venir _afin_ d'organiser mon emploi du temps.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté, **lorsque** je me rends sur la page du calendrier, **alors** une section contenant le calendrier de mes événements et échéance à venir est présent.
***

* #### _En tant qu_'utilisateur bénévole connecté, sur la page calendrier, _je veux_ pouvoir assigner des événements et rendez-vous avec mes élèves _afin_ d'organiser leurs suivi.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur bénévole connecté, sur la page calendrier, **lorsque** je clique sur le bouton pour ajouter un événement dans le calendrier, **alors** un formulaire me permet de sélectionner un de mes élèves et de choisir une date et une heure pour un événement/rendez-vous.
***

* #### _En tant qu_'utilisateur connecté, sur la page calendrier, _je veux_ pouvoir créer des événements et rendez-vous pour moi-même _afin_ de m'organiser.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté, sur la page calendrier, **lorsque** je clique sur le bouton pour ajouter un événement dans le calendrier et que je valide après avoir rempli le formulaire pour celui-ci, **alors** un évenement et rajouté à mon calendrier.
***

* #### _En tant qu_'utilisateur connecté, sur la page calendrier, _je veux_ pouvoir éditer ou supprimer des événements et rendez-vous _afin_ de mettre à jour mon emploi du temps.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté, sur la page calendrier, **lorsque** je clique sur un événement dans le calendrier, **alors** une modale du détail de l'événement s'ouvre avec la possibilité de modifier les différents champs et de les enregistrer ou de supprimer cet événement à l'aide d'un bouton de suppression.
***

## Tâches

* #### _En tant qu_'utilisateur connecté, sur la page tâche, _je veux_ pouvoir créer des tâches pour moi-même _afin_ d'organiser mon travail. 

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté, sur la page des tâches, **lorsque** je clique sur le bouton pour ajouter une tâche et que je la valide après avoir rempli le champ pour celle-ci, **alors** cette tache est ajoutée à ma liste to-do.
***

* #### _En tant qu_'utilisateur bénévole connecté, sur la page tâche, _je veux_ pouvoir attribuer des tâches à mes élèves _afin_ de définir des objectifs pour leurs suivi. 

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur bénévole connecté, sur la page des tâches, **lorsque** je clique sur le bouton pour ajouter une tâche et que je la valide après avoir rempli le champ descriptif et sélectionne un élève à qui l'attribuer, **alors** cette tache est ajoutée à la liste to-do de l'élève concerné. 
***

* #### _En tant qu_'utilisateur connecté, sur la page tâche, _je veux_ pouvoir éditer ou supprimer des tâches _afin_ de mettre à jour mon travail.

   **Critères d'acceptation :** **Étant donné que** je suis un utilisateur connecté, sur la page tâche, **lorsque** je clique sur une tâche de ma liste, **alors** une modale du détail de la tâche s'ouvre avec la possibilité de modifier les différents champs et de les enregistrer ou de supprimer cette tâche à l'aide d'un bouton de suppression.
***

