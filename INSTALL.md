<!--
DOCUMENT INFORMATION
Document Name: INSTALL.md
Author: Bruno Delnoz
Email: bruno.delnoz@protonmail.com
Version: CTX268 / SCRIPT501 / OP170 / CI018 / TODO027
Date / Time: 2026-12-22 02:39:27 +0100
Project: NoXoZ-SOLO-AI-Contextualization-Framework
Short description: Installation générique du framework
-->

## Distribution OP170

README.md global est en clair à la racine. CHANGELOG.md et les documents associés aux règles et modes restent protégés, sauf CTX et SCRIPTING. Le .gitignore exclut spécifiquement README.md.zip.

## Installation OP169

Extraire le ZIP de livraison dans un dossier temporaire puis lancer l’installateur fourni avec les chemins du package et du dépôt local. Sous Windows, utiliser PowerShell 5.1. L’installateur copie les archives chiffrées sans les déchiffrer, vérifie les empreintes et conserve le .gitignore existant. Les sources remplacées sont retirées uniquement si leur empreinte correspond. Les anciens fichiers de version sont archivés localement. Utiliser Control Center pour déchiffrer et injecter explicitement les fichiers souhaités.

## Distribution OP167

- ETNIC 003 SOLO269 : quatre archives individuelles `.md.zip` AES-256 ; alias classés 001–014. Le mode standard reste 001.
- Système et mot de passe de chiffrement confirmés explicitement avant livraison concernée. Les sources non chiffrées et le MASTER restent locaux.
- Windows : CMD natif sans Python, PowerShell, WSL, Git Bash ni dépendance tierce ; Linux : Zsh inchangé. Aucun accès Git. Le bloc de commandes clôt obligatoirement la livraison, après le lien, le bilan et les limites.


# Installation générique SOLO

## 1. Prérequis

Un dépôt local, un outil de lecture Markdown, un assistant conversationnel et, pour les packages, un outil ZIP. Git et GitHub sont facultatifs pour un usage local. L'utilisateur choisit et contrôle toute écriture distante.

## 2. Structure et copie

1. Créer un dossier de projet local. Reproduire `SOLO_rules_main/`, `SOLO_rules_sub/`, `SOLO_rules_custom-instructions/` et `SOLOLAST/` selon ARCHITECTURE.md. Les fichiers de règles réellement autorisés sont fournis séparément ou copiés depuis une release autorisée.
2. Copier les familles versionnées (CTX, SCRIPT, OP) dans SOLO_rules_main, les modes externes dans SOLO_rules_sub, les instructions de compte dans SOLO_rules_custom-instructions, leurs README/CHANGELOG dans les `docs/` respectifs.
3. Créer des alias stables, copies byte-identiques, dans SOLOLAST. Exemple fictif : `_RULES_SOLO123_CONTEXTUALISATION_MODE_EXAMPLE.md` et `_RULES_SOLOLAST_CONTEXTUALISATION_MODE_999_EXAMPLE.md` (numéro illustratif, vérifier l'ordre réellement configuré).
4. Placer les éléments exclusivement locaux dans `SOLO_rules_private/`, `.other/.release/`, `.other/.bug_reporting/`, `.other/.old/`, `.other/.zip/`, `.other/.exports/` et `.TODO_NNN.md`. Pour un mode privé fictif, utiliser par exemple `_RULES_PRIVATE_SOLO001_EXAMPLE.md` ; les docs privés restent dans `SOLO_rules_private/.docs/`, les prototypes dans `SOLO_rules_private/.template/`. Aucun alias privé n'est nécessaire. Ne jamais publier ces fichiers.
5. Ajouter `/SOLO_rules_private/` au .gitignore avant toute copie de contenu privé ; préserver toutes les exclusions Git, y compris les anciens chemins. Préserver les exclusions ; toute vérification des fichiers suivis relève de l’utilisateur, indépendamment de la procédure. N'utiliser que les corpus autorisés à être diffusés ; les variantes personnelles sont réservées au local.

## 3. Utilisation

1. Copier les Custom Instructions autorisées dans les paramètres du compte, en les gardant aussi courtes que possible. À défaut, injecter CTX explicitement en texte brut.
2. Injecter en texte brut la famille CTX pour le comportement général ; SCRIPT selon le besoin de développement ; OP pour la maintenance des règles. Choisir ensuite uniquement le mode utile. Une pièce jointe, un chemin ou une consultation distante ne vaut pas injection.
3. Une nouvelle injection remplace seulement le corpus correspondant. Ne pas réinjecter les autres corpus déjà disponibles. Les GO et validations restent applicables.
4. Le Control Center est facultatif et indépendant. Adapter ses références à la version utilisée ; vérifier l'ordre des modes et la compatibilité avant usage.

## 4. Installation et maintenance des releases

Le ZIP MASTER local est la source de vérité. Pour une livraison complète, télécharger le ZIP extérieur dans `.other/.zip/`, puis exécuter le bloc Zsh (Linux) ou CMD (Windows) d'installation fourni avec cette release depuis `.other/.zip/`. Il décompresse, copie les fichiers, conserve les autres fichiers, archive les chemins obsolètes dans `.other/.old/` et préserve le ZIP original. Le bloc affiche un rapport des créations, remplacements, archivages, sauvegardes, suppressions temporaires et fichiers inchangés. Aucun appel Git ni contrôle SHA256. Contrôler les NOK éventuels avant toute publication. Le ZIP intérieur, à la racine, sert de MASTER au prochain chat Operator. Aucun de ces ZIP ne doit être envoyé sur GitHub.

`SOLO_install.sh` est actuellement un squelette exécutable de future installation générique ; il ne crée encore aucun dossier ou fichier. Son implémentation est reportée au TODO. Le bloc Zsh (Linux) ou CMD (Windows) de livraison est distinct et reste la méthode de migration effective.
