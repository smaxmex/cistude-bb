# CISTUDE-BB-BBC

**Code d'Instruction Symbolique Tout Usage pour Débutants et Experts, dérivé du BBC BASIC pour BBC Micro**

CISTUDE-BB est une adaptation du célèbre langage **BBC BASIC**, caractérisée par la localisation des commandes en langue française. Dans son état actuel, les mots-clés et les instructions du BASIC ont été entièrement traduits, tandis que les messages d'erreur sont encore en phase de finalisation.

## Compatibilité et interchangeabilité des codes sources

Grâce à la structure interne héritée du BBC BASIC, les instructions du langage ne sont pas enregistrées sous forme de texte brut, mais sous forme de **jetons (tokens) numériques**. Cela garantit une totale compatibilité bidirectionnelle entre les programmes :

- **De BBC BASIC vers CISTUDE-BB** : Un programme enregistré en BBC BASIC peut être chargé dans CISTUDE-BB. Les mots-clés s'afficheront et seront interprétés automatiquement avec leurs commandes correspondantes en français.

- **De CISTUDE-BB vers BBC BASIC** : Un programme enregistré dans CISTUDE-BB, une fois rouvert dans l'environnement original de BBC BASIC, affichera et exécutera les commandes dans leur forme standard en anglais.

## Notes et avertissements sur les variables

Bien que la structure du code reste parfaitement compatible, il convient de prêter attention aux **noms des variables** :

1. Étant donné que CISTUDE-BB utilise des mots-clés en français, un nom de variable valide dans le BBC BASIC en anglais pourrait coïncider avec une nouvelle instruction réservée dans CISTUDE-BB (et vice versa), générant ainsi des conflits de syntaxe.

2. Il est toujours recommandé de choisir des noms de variables neutres ou de vérifier qu'ils ne coïncident pas avec les mots-clés tokenisés de la version cible.

## Prérequis et utilisation

Pour exécuter **CISTUDE-BB** sur un émulateur BBC Micro (ex. BeebEM) :

1. Télécharger le fichier `cistude.rom`

2. Configurer le fichier mentionné comme ROM BASIC dans l'émulateur BBC Micro

3. Redémarrer l'émulateur (« Reset »)

## Assembleur intégré

L'assembleur intégré fonctionne, mais présente quelques anomalies. Par exemple, l'instruction `ORA` du processeur 6502 dans l'assembleur de CISTUDE-BB est devenue `OUA`, utilisant le jeton `OR` du BBC BASIC. Il a été décidé de privilégier la traduction en français (`OU`) de la commande `OR` plutôt que de laisser intacte l'instruction `ORA` de l'assembleur.

## Propriété intellectuelle et mentions relatives aux droits

Ce projet est une modification d'une œuvre préexistante et ne revendique pas la titularité du code source ni du binaire original. La propriété intellectuelle est répartie de la manière suivante :

- **BBC BASIC (Noyau et implémentation 6502)** : Tous les droits relatifs au code original appartiennent à **Acorn Computers Ltd.** (et à ses ayants droit).

- **Localisation en français** : La traduction des jetons, l'adaptation de la syntaxe au français et la réaffectation des octets qui en découle sont à la charge de l'auteur de ce dépôt.

Le code source original et les fichiers dérivés restent soumis aux mentions de droits d'auteur respectives des titulaires des droits (**Acorn Computers** et ses ayants droit).

## Crédits

Un remerciement tout particulier à **Sophie Wilson** ainsi qu'à **Acorn Computers** pour la création du langage original.