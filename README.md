# CISTUDE-BB-C64

**Code d'Instruction Symbolique Tout Usage pour Débutants et Experts, dérivé du BBC BASIC pour BBC Commodore 64**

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

Pour exécuter **CISTUDE-BB-C64** sur un émulateur Commodore 64 (par exemple VICE) ou un vrai Commodore 64/128:

1. Téléchargez le fichier PRG système.
2. Chargez-le et exécutez-le à l'aide de la commande:
```basic
LOAD "CISTUDE-BB",8
RUN
```

## Utilitaire DISQUE et gestion de fichiers

Le langage original ne dispose pas de commandes natives pour les opérations d'E/S sur disque (telles que la lecture du répertoire, le renommage de fichiers, l'initialisation ou le formatage d'une disquette). Pour pallier cette lacune, l'utilitaire **DISQUE** est inclus dans le dépôt; il intègre toutes les fonctionnalités nécessaires à la gestion des fichiers.

## Assembleur intégré

L'utilitaire DISQUE est entièrement développé en langage assembleur, en tirant parti de l'**assembleur intégré** hérité de BBC BASIC. Lors de la programmation en assembleur au sein de l'environnement CISTUDE-BB, il convient de prendre en compte certaines particularités syntaxiques et architecturales :

* **Mnémonique ORA** : L'instruction `ORA` (Logical OR with Accumulator) s'exprime par le mnémonique **`OUA`**.
* **Notation hexadécimale** : Le préfixe utilisé pour les valeurs hexadécimales est **`&`** (au lieu du symbole classique `$` couramment employé dans les assembleurs pour C64).
* **Accès aux registres vidéo/E/S (`&D020` / `&D021`)** : Pour modifier directement les couleurs de la bordure et de l'arrière-plan via les emplacements mémoire `&D020` et `&D021`, il est indispensable de modifier au préalable la configuration mémoire du registre CPU `&01`, afin de rendre visibles les registres d'E/S à la place de la ROM. Le bloc de code doit être structuré comme suit :

```assembly
SEI          ; Désactive les interruptions
LDA &01
PHA          ; Sauvegarde la configuration mémoire actuelle sur la pile
LDA #&36     ; Sélectionne la carte mémoire avec les E/S activées
STA &01

; --- Début du code de modification des registres d'E/S (ex. &D020 / &D021) ---
; ...
; --- Fin du code de modification ---

PLA          ; Restaure la configuration mémoire d'origine
STA &01
CLI          ; Réactive les interruptions
```
## Propriété intellectuelle et mentions relatives aux droits

Ce projet est une modification d'une œuvre préexistante et ne revendique pas la titularité du code source ni du binaire original. La propriété intellectuelle est répartie de la manière suivante :

- **BBC BASIC (Noyau et implémentation 6502)** : Tous les droits relatifs au code original appartiennent à **Acorn Computers Ltd.** (et à ses ayants droit).

- **Localisation en français** : La traduction des jetons, l'adaptation de la syntaxe au français et la réaffectation des octets qui en découle sont à la charge de l'auteur de ce dépôt.

Le code source original et les fichiers dérivés restent soumis aux mentions de droits d'auteur respectives des titulaires des droits (**Acorn Computers** et ses ayants droit).

## Crédits

Un remerciement tout particulier à **Sophie Wilson** ainsi qu'à **Acorn Computers** pour la création du langage original.
