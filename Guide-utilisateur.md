Ce guide est destiné aux utilisateurs du logiciel.

## **But du logiciel**

Ce logiciel est un utilitaire en ligne de commande conçu pour faciliter la création et la gestion de tests au format GIFT, spécifiquement pour le ministère de l'Éducation nationale de la République de Sealand (SRYEM). 

Il permet aux enseignants de rechercher et de visualiser des questions à partir d'une banque de données certifiée. Ils peuvent composer et créer des examens en respectant des critères de qualité (nombre de questions et unicité). Ils peuvent aussi vérifier la validité d'une collection (liste de questions déjà sélectionnée), compter le nombre de questions d'une collection, générer les statistiques d'un examen à partir du fichier GIFT et générer des fichiers d'identification au format VCard.

Pour connaître les différentes commandes, il suffit de taper node .\caporalCli.js help dans le terminal.

Les différentes commandes ainsi que leur fonction s'affiche : 

    check                                Vérifier si la collection sélectionnée est valide
    list                                 Afficher toutes les questions
    explore                              Afficher les questions dans la collection
    countain                             Affiche si la question est comprise dans la collection
    count                                Compter le nombre de questions dans une collection
    search                               Rechercher des questions par mot-clé
    select                               Sélectionner des ID et charger les questions
    clear-selected                       Vider le contenu du fichier temporaire sans le
                                         supprimer
    add-selected                         Ajouter les questions sélectionnées d'une collection
                                         spécifique
    remove-selected                      Retirer les questions sélectionnées d'une collection
                                         spécifique
    create-collection                    Créer un fichier GIFT à partir des questions
                                         sélectionnées
    create-vcard                         Générer un fichier vCard pour un enseignant
    stats                                Générer les statistiques d'un examen à partir du
                                         fichier GIFT

  GLOBAL OPTIONS

    -h, --help                           Display global help or command-related help.
    -V, --version                        Display version.
    --no-color                           Disable use of colors in output.
    -v, --verbose                        Verbose mode: will also output debug messages.
    --quiet                              Quiet mode - only displays warn and error messages.
    --silent                             Silent mode: does not output anything, giving no
                                         indication of success or failure other than the exit
                                         code.

  L'utilisation des commandes sera aussi noté : caporalCli.js <command> [ARGUMENTS...] [OPTIONS...]

  Par exemple, pour connaître les différentes options de la commande list, il suffira de taper caporalCli.js list --help dans le terminal.
