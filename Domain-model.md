En majuscule : les entités.
En majuscule entourré par des crochets [] : les composants.

# ORGANISATION :
    nom
    adresse
    TYPE (université, bibliothèque, associations, école de formation professionnelle)
    telephone,
    mail

**************************** Pour les universités ****************************

Les universités (organisations dont le type est 'université') proposent des ENSEIGNEMENTS. Champs :

    DISCIPLINE (exemple : droit, économie, physique).
    NIVEAU minimum (A1, A2, etc...)
    conditions (age, etc...)
    master : oui / non.
    licence : oui / non.
    lien d'information.

Les réfugiés peuvent CHERCHER des enseignements (par discipline, par niveau) mais pas d'inscriptions.

Le personnel de l'université met à jour les enseignements qu'il dispensent. Ainsi il faudra pour chaque ORGANISATION une liste de [COMPTE D'ACCES] (champs : prénom, nom, mail, mot de passe).

Il y a aussi des écoles de formation professionnels. Elles dispensent des enseignements professionnels ou préprofessionnels.
    Une formation professionnelle est définie par :
        Domaine
        NIVEAU minimum (A1, A2, etc...).
        conditions (age, etc...).
        lien d'information.
    Une formation pre-professionnelle est définie par :
        lien d'information.

**************************** Bibliothèques ****************************

Les bibliothèques (organisations dont le type est 'bibliothèque') organisent des SESSIONS DE CONVERSATION. Ces SESSIONS DE CONVERSATION sont des EVENEMENTS.

Champs d'un EVENEMENT
    date
    [adresse]

Champs spécifiques à une SESSION DE CONVERSATION :
    ORGANISATION
    contact mail pour l'inscription
    date et heure
    NIVEAU prérequis
    NIVEAU du cours

**************************** Association ****************************

Les associations (organisations dont le type est 'associations') organisent des COURS. Ceux-ci s'inscrivent dans des CURSUS.

Champ d'un CURSUS
    TYPE : FLE (français langue étrangère), alpha (alphabétisation), ASL (atelier socio linguistique), emploi (français à visée professionnelle).
    NIVEAU (A1, A2, B1, B2)
    date du premier cours,
    date du dernier cours
    ville
    des conditions d'admission (age, lieu d'habitation, etc...).
    un nombre maximum de participants
    le mode d'inscription : automatique ou après entretien.
    date début inscription
    date fin inscription.
    frais d'inscription.

Un CURSUS donne donc lieu à des COURS. Les COURS sont des évenements. Il n'y a pas de champs supplémentaires.

Les réfugiés peuvent s'inscrire à un CURSUS. Cela donne lieu à une INSCRIPTION. Champs d'une INSCRIPTION :
    REFUGIE
    CURSUS

Pour chaque COURS du CURSUS auquel le réfugié est inscrit, il s'agira de savoir s'il était présent ou pas.



Bibliothèque  (est une organisation) :
    méthode de langue : oui* ou nom.
    présentation de l'utilisation des méthodes : toujours* ou à un moment précis dans la semaine
    présentation de l'utilisation des méthodes ouverte au visite de groupe : oui* ou non
