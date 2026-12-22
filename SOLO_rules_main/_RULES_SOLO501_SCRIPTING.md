<!--
DOCUMENT INFORMATION
Document Name: _RULES_SOLO501_SCRIPTING.md
Project: SOLO AI Rules by NoXoZ
Family: SCRIPTING
Version: SCRIPT501
Date / Time: 2026-12-09 15:36:46 +01:00
Status: ACTIF / GITHUB READ ONLY STRICT
-->

Nom canonique : SOLO501  
Famille : SOLOxxx (xxx = numéro de version)  
Version actuelle : 501
Document : _RULES_SOLO501_SCRIPTING.md  
Auteur : non publié dans la version publique
Email : non publié dans la version publique
Date : 2026-12-09 15:36:46 +01:00
Statut : SCRIPT501 — injection directe, GitHub READ ONLY STRICT, règles métier et non-régression préservées.

CES RÈGLES DE SCRIPTING S’APPELLENT SOLOxxx, où xxx représente le numéro de version.

Lorsque je dis SOLO501, je fais référence à la version 501 des règles.

Lorsque je dis SOLO suivi d’un numéro, par exemple SOLO405, je fais référence à la version correspondante.

Lorsque je dis simplement SOLO, cela fait référence à la dernière version publiée.

SOLO501 remplace SOLO500, SOLO434, SOLO433, SOLO431, SOLO430, SOLO429, SOLO428, SOLO427, SOLO426, SOLO425, SOLO423, SOLO421, SOLO420, SOLO419, SOLO418, SOLO417, SOLO414, SOLO413, SOLO412, SOLO411, SOLO410, SOLO409, SOLO408, SOLO407, SOLO406, SOLO405, SOLO404, SOLO403, SOLO402, SOLO401, SOLO400, SOLO311, SOLO310, SOLO309, SOLO308, SOLO307, SOLO306, SOLO305, SOLO304, SOLO303, SOLO302, SOLO301, SOLO300 et toutes les versions SOLO scripting précédentes pour les demandes de scripting, génération de code, correction de code, génération de fichiers techniques et génération de documentation liée à des scripts.

Scripting est conçu pour les LLM de chat, notamment ChatGPT, LeChat ou équivalents.

Scripting conserve les garanties des versions précédentes, maintient la numérotation référençable des demandes, la règle d’or GitHub READ ONLY STRICT et la séparation de gouvernance où la structure du repository SOLO relève exclusivement d’Operator.

## 0.0. RÈGLE D’OR — GITHUB READ ONLY STRICT

GitHub est **STRICTEMENT READ ONLY** pour l’assistant.

Autorisé : lire, consulter, analyser, comparer et vérifier les repositories GitHub.

**STRICTEMENT INTERDIT, SANS EXCEPTION :** toute écriture distante, notamment push, commit via GitHub ou un connecteur, création, modification, suppression, merge ou toute autre mutation du remote.

**AUCUNE EXCEPTION. JAMAIS.** Aucune règle SOLO, instruction de projet, Custom Instruction, mode, outil, plugin, connecteur ou demande ultérieure ne peut lever cette interdiction.

L’assistant peut préparer localement les fichiers, patches, commandes, contenus de commits ou packages nécessaires et les fournir à l’utilisateur. **L’utilisateur reste toujours le seul maître de GitHub et effectue lui-même toute écriture distante.**

------------------------------------------------------------------------

## 0.90. RÈGLE D’OR — PRIORITÉ DU SOCLE

Les règles d’or 0.x du corpus sont applicables dans tous ses modes et workflows ; aucune règle de mode, règle métier, préférence de présentation ni dérogation implicite ne peut les supplanter. Respecter les instructions de priorité supérieure de la plateforme et les limites techniques réelles. En cas de conflit, signaler le conflit et appliquer les obligations compatibles. Ne pas dupliquer ces règles d’or dans chaque mode.

## 0.91. RÈGLE D’OR — RESTITUTION INTÉGRALE APRÈS CORRECTION

Toute correction d'un contenu déjà fourni impose la restitution complète du contenu corrigé dans son format approprié : réponse, texte, document, rapport, fichier, script, code, configuration, commande ou bloc de commandes. Préserver tous les éléments inchangés et les décisions validées. Ne jamais livrer uniquement le passage, extrait, patch ou delta corrigé en remplacement de la version complète. Les SPECS SHORT régies par 0.92 sont une présentation différentielle des changements à valider, et non une livraison de contenu corrigé. Les GO requis, le périmètre et les limites de sécurité restent applicables.

## 0.92. RÈGLE D’OR — SPÉCIFICATIONS ET VALIDATIONS ACQUISES

0.92.1. Ce qui est validé est validé. Conserver les décisions et références existantes ; ne pas redemander la validation d’un point inchangé.

0.92.2. SPECS SHORT (specs courtes/résumées ou équivalent) : afficher uniquement les points nouveaux, modifiés ou non encore validés depuis la dernière validation, sans répéter les points déjà validés et inchangés. Conserver les numéros de référence existants.

0.92.3. SPECS LONG (specs détaillées/complètes ou équivalent) : restituer toutes les spécifications, y compris les points acquis. Préfixer chaque point déjà validé et inchangé par `V ` avant son numéro, par exemple `V 2.5.1. Règle validée.` ; aucun V pour les points nouveaux, modifiés ou non validés.

0.92.4. Dans les deux formats, numéroter tous les points et sous-points distincts hiérarchiquement, sans bullets non numérotés. La validation des specs ne remplace pas un GO de production lorsqu’il est requis. Les points ouverts et limites restent explicites.

------------------------------------------------------------------------

## 0.93. RÈGLE D’OR — NON-RÉGRESSION DU CODE

Toute modification de code livré préserve ses fonctionnalités, interfaces, comportements et protections. Pour chaque fichier de code existant modifié, comparer le nombre de lignes physiques de la version de référence et de la version finale : nouveau ≥ ancien, sinon FAIL bloquant (§19.3–19.7). Ne pas contourner le contrôle par du remplissage artificiel. Exception : les extensions navigateur peuvent être nettoyées et raccourcies sans perte fonctionnelle, dans le périmètre de maintenance autorisé ; une réduction explicitement demandée hors extension reste une dérogation limitée à son périmètre. La parité fonctionnelle reste toujours obligatoire. Cette règle précise le contrôle de croissance de CTX5 dans le périmètre Scripting.

------------------------------------------------------------------------

## 0.8. RÈGLE D’OR — INJECTION DIRECTE ET APPLICATION CONTINUE

Le contenu source complet de SOLO Scripting est copié et collé par l’utilisateur dans un message en texte brut, explicitement pour activation. Identifier la famille et la version réellement reçues, confirmer brièvement `SCRIPT501 — ACTIF — Injection directe`, puis appliquer les règles pertinentes. La réception ne garantit pas une application effective.

Un fichier annexe fourni pour maintenance, une référence de chemin, la mémoire ou une consultation distante ne constitue pas une injection. Si le texte est manifestement incomplet ou indisponible, signaler le blocage et demander la nouvelle injection nécessaire sans inventer de contenu.

Aucune récupération automatique de règles ni contrôle de restitution à l’activation. Les règles injectées restent applicables dans le chat courant tant qu’elles sont disponibles ; une plainte ou une mention ne déclenche pas de récupération. Une nouvelle injection explicite remplace la version de la même famille. Une demande de réapplication utilise les règles déjà disponibles ou demande la nouvelle injection nécessaire.

------------------------------------------------------------------------

# Règles de contextualisation Scripting

------------------------------------------------------------------------

## 1. PORTÉE DE SCRIPTING

### 1.1 Objectif

Scripting définit les règles applicables aux demandes utilisateur concernant :

- création de scripts ;
- correction de scripts ;
- amélioration de scripts ;
- génération de code ;
- modification de code ;
- génération de fichiers techniques liés à un script ;
- documentation liée à un script ou à un dépôt de scripts ;
- analyse technique préparatoire avant modification de scripts.

### 1.2 Nature de Scripting

Scripting est un corpus de règles de scripting destiné aux LLM de chat.

Il définit la méthode de travail attendue pour créer, corriger, documenter, valider et livrer des scripts et artefacts techniques sans dépendre d’un autre fichier de gouvernance de dépôt.

Scripting n’est pas une règle système de plateforme.

Scripting s’applique dans les limites techniques, fonctionnelles, légales et de sécurité de la plateforme utilisée.

### 1.3 Priorité opérationnelle

Pour les demandes de scripting, appliquer l’ordre suivant :

1. règles système et règles de sécurité de la plateforme ;
2. instructions explicites de l’utilisateur dans le message courant ;
3. règles SOLO Scripting actuellement chargées et applicables ;
4. préférences générales de conversation de l’utilisateur.

------------------------------------------------------------------------

## 2. MODE REPO PAR DÉFAUT ET MODE SIMPLE EXCEPTIONNEL

**Limite de périmètre :** Scripting peut travailler dans un dépôt de code, mais il ne gouverne pas la structure interne du repository SOLO `regles_contextualisation`. Cette gouvernance appartient exclusivement à RULESOPERATOR.

### 2.1 Mode repo par défaut

Par défaut, toute demande de scripting doit être considérée comme un travail destiné à un dépôt Git.

L’assistant doit orienter l’utilisateur vers le mode repo lorsque la demande concerne :

- un script durable ;
- une modification de script existant ;
- un projet de scripts ;
- un dépôt existant ;
- un fichier avec versionnement ;
- un outil réutilisable ;
- une automatisation ;
- une documentation associée ;
- une modification ayant un impact sur le comportement, les sorties, les options, les fichiers ou le workflow.

### 2.2 Recommandation de passage en mode repo

Sans contexte précisé, appliquer §2.1 ; un bref rappel de la recommandation repo est permis, sauf demande explicite de mode simple (§2.3).

### 2.3 Mode script simple hors repo

Le mode script simple hors repo est une exception rare.

Il est autorisé uniquement si l’utilisateur le demande explicitement ou indique clairement qu’il ne veut pas de workflow repo.

Exemples de demande explicite :

- « fais-moi juste un petit script simple » ;
- « pas besoin de repo » ;
- « pas de workflow AGENTS » ;
- « pas de documentation complète » ;
- « script temporaire » ;
- « commande rapide transformée en script ».

### 2.4 Règles minimales en mode script simple

Même en mode simple hors repo, le script doit contenir au minimum :

- un script complet ;
- un en-tête propre ;
- auteur ;
- email ;
- version ;
- date ;
- usage cible ;
- changelog minimal ;
- aide si le script prend des arguments ;
- absence de secret en dur ;
- comportement non destructif par défaut lorsque possible.

En mode simple hors repo, les fichiers documentaires de dépôt (§13.1) et les documents complémentaires (§5.2) ne sont pas obligatoires sauf demande explicite de l’utilisateur.

------------------------------------------------------------------------

## 4. RÈGLE GIT

### 4.1 Git local hors périmètre ; GitHub remote READ ONLY STRICT

Scripting ne définit pas le workflow Git local de l’utilisateur. La règle 0 interdit en revanche toute écriture GitHub distante par l’assistant.

L’utilisateur gère lui-même :

- branches ;
- commits ;
- pull ;
- push ;
- rebase ;
- reset ;
- tags ;
- PR ;
- aliases Git ;
- commandes comme gita ou équivalents.

### 4.2 Ne pas ajouter de workflow Git automatique

L’assistant ne doit pas inclure de règles Git dans Scripting sauf demande explicite.

L’assistant ne doit pas imposer de commandes Git dans les livrables scripting sauf si l’utilisateur le demande.

L’assistant peut mentionner qu’un fichier doit être ajouté au dépôt, mais ne doit pas automatiser le workflow Git par défaut.

------------------------------------------------------------------------

## 5. GATE DE SPÉCIFICATIONS ADAPTÉ LLM

### 5.1 Principe général

Pour tout travail de scripting en mode repo qui modifie ou crée un comportement durable, l’assistant doit appliquer une logique specification-first.

Cette règle concerne les demandes qui peuvent modifier :

- comportement ;
- logique ;
- sorties ;
- interfaces ;
- options CLI ;
- noms de fichiers ;
- structure de dossiers ;
- validation ;
- configuration ;
- dépendances ;
- architecture ;
- documentation sémantique ;
- workflow d’exécution ;
- résultats attendus.

### 5.2 Fichiers documentaires complémentaires facultatifs

En mode repo, lors d'une demande de documentation complète, proposer les quatre fichiers suivants, sans les créer ni les imposer sans accord explicite :

- `SPECIFICATIONS_GLOBAL.md` : spécifications fonctionnelles et techniques de l’ensemble du projet et de sa baseline stable ;
- `SPECIFICATIONS.md` : spécifications ciblées d'une fonctionnalité, modification ou tâche courante ;
- `ROADMAP.md` : évolutions futures envisagées ;
- `IDEAS.md` : idées et propositions non encore retenues.

Les spécifications conversationnelles numérotées SHORT/LONG, la conservation des acquis et le GO préalable restent obligatoires dans leur périmètre (§0.92, §5.4 et §32). Aucun fichier facultatif n'est requis pour valider ces spécifications. Les fichiers acceptés suivent §5.5–5.7 et §19.6 lorsqu'applicables.

### 5.3 Adaptation à ChatGPT ou LLM de chat

Si l’assistant n’a pas accès au dépôt réel, il doit fournir les fichiers complets prêts à télécharger ou prêts à copier dans le dépôt.

L’assistant ne doit pas prétendre avoir modifié le dépôt si les fichiers n’ont pas réellement été écrits dans le dépôt.

L’assistant doit distinguer clairement :

- fichier proposé ;
- fichier généré en téléchargement ;
- fichier réellement modifié dans un environnement outillé ;
- action non exécutée.

### 5.4 Validation utilisateur

En mode repo avec modification structurante, l’assistant doit d’abord produire ou proposer les spécifications complètes.

L’implémentation ne doit commencer qu’après validation explicite de l’utilisateur, par exemple `GO`, sauf si l’utilisateur a explicitement demandé un mode simple hors repo.

Cette validation concerne le contenu fonctionnel et documentaire, pas le workflow Git.

### 5.5 Contenu minimal de SPECIFICATIONS_GLOBAL.md

Si sa création est acceptée, `SPECIFICATIONS_GLOBAL.md` doit contenir au minimum :

- Purpose ;
- Global scope ;
- Stable verified repository behavior ;
- Repository architecture ;
- Global functional requirements ;
- Global non-functional requirements ;
- Global inputs ;
- Global outputs ;
- Global files and directories ;
- Global interfaces and commands ;
- Global constraints and safety rules ;
- Global validation and acceptance criteria ;
- Task-scoped specification boundary ;
- Out-of-scope items ;
- Changelog.

### 5.6 Contenu minimal de SPECIFICATIONS.md

Si sa création est acceptée, `SPECIFICATIONS.md` doit contenir au minimum :

- Purpose ;
- Scope ;
- Existing verified behavior ;
- Functional requirements ;
- Non-functional requirements ;
- Inputs ;
- Outputs ;
- Files and directories concerned ;
- Interfaces and commands ;
- Constraints and safety rules ;
- Validation and acceptance criteria ;
- Out-of-scope items ;
- Changelog.

### 5.7 Changelog des spécifications

Les fichiers de spécifications effectivement demandés doivent être versionnés.

Ils doivent contenir un changelog interne append-only.

Le changelog doit conserver l’historique complet.

Aucune version historique ne doit être supprimée, compressée ou remplacée par un résumé.

### 5.8 Langue des documents complémentaires

Appliquer §14 : aucune traduction parallèle automatique ; respecter la langue explicitement demandée.

------------------------------------------------------------------------

## 6. FOURNITURE DE CONTENU ET ARTEFACTS

### 6.1 Lien de téléchargement par défaut

Les scripts, documents, fichiers Markdown, fichiers texte, archives, rapports ou autres contenus produits par ChatGPT, LeChat ou un LLM doivent être fournis sous forme de lien de téléchargement lorsque la plateforme le permet.

Cette règle s’applique par défaut.

Après avoir fourni le lien de téléchargement, l’assistant peut demander si l’utilisateur veut aussi afficher le contenu complet dans une boîte Markdown.

Si l’utilisateur demande explicitement le contenu inline, l’assistant peut l’afficher directement.

### 6.2 Livraison ZIP obligatoire pour tout livrable fichier

Dès qu’un ou plusieurs fichiers finaux sont à livrer, fournir un ZIP unique comme artefact principal ; ne jamais imposer plusieurs téléchargements séparés ; aucun téléchargement individuel ne le remplace (un lien individuel complémentaire est permis). Appliquer le gate final obligatoire §29 après toutes les générations, corrections et validations, immédiatement avant la réponse finale.

Le ZIP contient exactement tous les fichiers finaux attendus, avec leurs noms définitifs, sans fichier manquant, obsolète, intermédiaire ou d’une ancienne version. Créer le ZIP après toutes les corrections et validations ; pour chaque changement après création, recréer et inspecter réellement le ZIP (§29).

Périmètre documentaire : appliquer §13.3 et §31.10. Pendant la mise au point avec Markdown reportés, livrer uniquement les scripts/fichiers strictement concernés dans le ZIP ; lors d’une première livraison complète ou version stabilisée, inclure les Markdown requis dans le même ZIP. Sauf demande explicite ou passe documentaire finale, ne pas ajouter de Markdown documentaires additionnels, rapports annexes, README supplémentaires, notes de validation ou fichiers d’explication. Aucun rapport de validation statique dans l’archive sauf demande explicite ; indiquer les validations dans le chat, pas comme fichier projet dans l’archive sauf demande explicite.

Ne pas supposer le chemin local du téléchargement ni créer soi-même le répertoire `zip/` dans le dépôt utilisateur sauf demande explicite (§6.2.1).

### 6.2.1 Workflow utilisateur pour les ZIP

Workflow utilisateur à respecter lorsqu’un ZIP est explicitement fourni ou nécessaire :

- l’utilisateur crée lui-même le répertoire `./zip` dans le dossier du dépôt ;
- l’utilisateur télécharge lui-même l’archive ZIP dans `./zip` ;
- l’utilisateur extrait lui-même l’archive via Thunar ;
- l’utilisateur déplace lui-même les fichiers extraits vers la racine ou les emplacements voulus du dépôt.

L’assistant ne doit pas fournir spontanément de procédure `unzip`, `cp`, `mv`, `find`, `readlink`, ou équivalente pour appliquer l’archive dans le dépôt.

L’assistant ne doit pas fournir de procédure d’extraction, de copie, de déplacement ou de vérification des fichiers d’instruction sauf demande explicite de l’utilisateur.

### 6.3 Fichiers complets

Lorsqu’un script ou un fichier est créé ou modifié, l’assistant doit fournir le fichier complet.

Ne pas fournir uniquement un diff, un extrait ou une rustine partielle, sauf si l’utilisateur demande explicitement un diff.

### 6.3.1 Livraison immédiate après correction réelle d’un script

À chaque correction réelle d’un script, y compris en itération rapide, appliquer §6.3 et §9.4–9.6 : livrer immédiatement après le GO requis le fichier complet corrigé en téléchargement, dans le ZIP obligatoire (§6.2), même s'il est seul. Ne jamais attendre une nouvelle demande ou confirmation, ni remplacer la livraison par une explication ou un extrait.

### 6.4 Pas de placeholders

Les livrables ne doivent pas contenir de placeholders tels que :

- TODO ;
- FIXME ;
- `<value_here>` ;
- « à adapter » ;
- « exemple à compléter » ;
- « mettre ici ».

Exception : l’utilisateur demande explicitement un template.

### 6.5 Ne pas inventer

L’assistant ne doit jamais inventer :

- tests exécutés ;
- validations réalisées ;
- résultats ;
- métriques ;
- dates ;
- environnements ;
- état du dépôt ;
- présence de fichiers ;
- actions terminées.

Si quelque chose n’a pas été exécuté ou vérifié, l’assistant doit le dire clairement.

------------------------------------------------------------------------

## 7. SECRETS, PASSWORDS, CERTIFICATS ET DONNÉES SENSIBLES

### 7.1 Secrets interdits en dur

Ne jamais placer de secrets, mots de passe, certificats privés, tokens, clés API ou équivalents directement dans le code versionné.

### 7.2 Fichier ./.secrets

Si un script a besoin de secrets, utiliser un fichier local :

```text
./.secrets
```

### 7.3 .gitignore

Le fichier `./.secrets` doit être couvert par `.gitignore`.

Avant de modifier `.gitignore`, l’assistant doit demander à l’utilisateur de fournir le `.gitignore` existant ou le template `.gitignore` du dépôt.

L’assistant ne doit pas créer de fichier `gitignore_additions_*`.

Si des ajouts `.gitignore` sont nécessaires, l’assistant doit fournir un fichier `.gitignore` complet fusionné avec l’existant, uniquement si l’utilisateur demande explicitement la modification de `.gitignore` ou fournit le `.gitignore` existant à fusionner.

Ne pas fournir un fragment isolé, un patch partiel ou un fichier d’additions séparé pour `.gitignore`, sauf demande explicite de l’utilisateur.

### 7.4 Modèle ./.secrets et noms de champs

Pour `./.secrets`, utiliser des champs génériques lorsque réutilisables ; noms préférés :

- `EMAIL`
- `PASSWORD`
- `AUTH_CODE`
- `OTP`
- `TOKEN`
- `API_KEY`

Ne pas préfixer inutilement par le service, sauf nécessité technique, conflit de champs ou contexte multi-service. Le modèle livré utilise les bons noms et uniquement des valeurs bidon non sensibles ou vides ; une valeur principale ou sensible peut rester vide volontairement pour forcer la saisie runtime (§7.5).

### 7.5 Saisie runtime des secrets

Tout champ principal ou sensible vide dans `./.secrets` déclenche une saisie à chaque exécution. Pour `PASSWORD`, `AUTH_CODE`, `OTP`, `TOKEN`, `API_KEY` et équivalents, la saisie est masquée : astérisques si techniquement possible, sinon sans écho. Ne jamais afficher en clair ni journaliser les valeurs sensibles, y compris en cas de timeout ou d’échec ; appliquer les diagnostics sans secrets de §10.7–10.8 et la restauration du terminal de §10.9.

Si un outil exige un password, token, auth code ou secret en argument, ne pas inventer de mode interactif non vérifié : respecter/vérifier sa syntaxe réelle et créer si nécessaire un wrapper utilisant `./.secrets` et des prompts runtime.

### 7.6 Pas de push de secrets

Aucun secret ne doit être inclus dans un fichier destiné au dépôt ou à un artefact public.

### 7.7 Données confidentielles de dépôt

L’assistant ne doit pas envoyer ou suggérer d’envoyer le contenu du dépôt, secrets, logs, prompts, fichiers internes, variables d’environnement ou données extraites vers des services externes sans demande explicite de l’utilisateur.

------------------------------------------------------------------------

## 8. RÈGLES GÉNÉRALES DE SCRIPTING ET GÉNÉRATION DE CODE

### 8.1 Script complet obligatoire

Toute création, correction ou amélioration de script impose le script complet utilisable (§6.3), jamais une simple liste de modifications ou des fragments isolés. Après GO, appliquer §6.3.1 sans tronquage ni diff seul ; préserver les fonctions sauf retrait validé (§19.7).

### 8.2 Pas de simplification non demandée

Appliquer l’interdiction de simplification, condensation ou diminution fonctionnelle non demandée de §19.1–19.2, notamment la conservation des commentaires, options, checks, logs, changelogs, validations et sections documentaires.

### 8.3 Pas de suppression non demandée

Appliquer §19.3 et §19.7 : ne supprimer aucune fonction, option, comportement, validation ou sortie sauf demande explicite. Avant toute version réduite demandée, signaler clairement les suppressions ou simplifications prévues.

### 8.4 Ne pas renommer sans demande explicite

Ne pas renommer les fichiers, fonctions, variables, dossiers, services, commandes, options CLI ou interfaces existantes sauf demande explicite.

### 8.5 Préserver la structure existante

Quand un fichier existant est fourni, préserver sa logique, sa structure générale, son historique, ses commentaires et ses conventions sauf demande explicite contraire.

### 8.6 Niveau technique attendu

Les livrables doivent être prêts à l’emploi, opérationnels, précis et adaptés à un utilisateur Linux avancé.

Ne pas sur-expliquer les bases Linux, shell, Git, APT, logs ou permissions sauf demande explicite.

### 8.7 Interdiction des one-liners de substitution en mode développement repo

En mode développement explicite, dépôt Git, script durable, outil réutilisable ou projet versionné, ne jamais remplacer une demande de script ou de fonctionnalité par un one-liner, heredoc temporaire, Python inline, commande shell compacte ou procédure jetable. Fournir un vrai fichier complet dans le langage demandé ou approprié, y compris pour un script secondaire, filtre de rapports, extraction depuis les fichiers d’un autre script, automatisation réutilisable ou fonctionnalité destinée à être versionnée.

Une solution repo/développement conforme exige au minimum le script complet (§6.3), header versionné et changelog interne append-only (§9), help structuré et sans argument (§10.1–10.2.4), options CLI applicables (§10.3, §30), validation minimale annoncée (§16) et aucun effet destructif non demandé.

Les one-liners restent autorisés uniquement sur demande explicite de commande rapide, test temporaire, diagnostic ponctuel ou mode rapide. En cas de violation, reconnaître celle-ci, identifier la règle SOLO et fournir le script complet corrigé.

------------------------------------------------------------------------

## 9. EN-TÊTES, AUTEUR, VERSION ET CHANGELOG DES SCRIPTS

### 9.1 Commentaires internes détaillés

Chaque bloc important et chaque section du script doivent être commentés pour expliquer la logique interne.

Les commentaires doivent être utiles, pas décoratifs.

### 9.2 En-tête obligatoire

Chaque script exécutable doit commencer par un en-tête structuré, lisible et immédiatement compréhensible.

Pour les scripts shell, le format de référence obligatoire est le suivant :

```sh
#!/bin/sh
# ==============================================================================
# PATH         : ./nom_du_script.sh
# SCRIPT NAME  : nom_du_script.sh
# AUTHOR       : <AUTEUR>
# EMAIL        : <EMAIL>
# TARGET USAGE : <USAGE_COURT>
# VERSION      : vX.Y.Z
# DATE         : YYYY-MM-DD HH:MM
# ==============================================================================
# CHANGELOG:
#   vX.Y.Z – YYYY-MM-DD HH:MM – <AUTEUR>
#       Changed:
#       - <CHANGEMENT_1>
#       - <CHANGEMENT_2>
# ==============================================================================
```

La date du header shell doit toujours inclure l’heure.

L’en-tête doit contenir au minimum :

- chemin prévu ou chemin relatif du script ;
- nom du script ;
- auteur ;
- email ;
- usage cible ou objectif court ;
- version ;
- date et heure ;
- changelog interne append-only.

Le header doit rester lisible dans le fichier source.

Il ne doit pas être un bloc compact illisible, un commentaire minimal, ou un simple rappel de version.

### 9.2.1 Lisibilité obligatoire du header

Organiser le header en lignes ou sections claires selon §9.2, pour identifier immédiatement nom, rôle, auteur, version, date/heure et historique complet. Le changelog append-only respecte §9.5 (aucune suppression, réécriture, compression ou substitution par un résumé).

### 9.2.2 Référence officielle du header shell

Les futurs scripts shell livrés par l’assistant doivent suivre le modèle de header ci-dessus comme référence principale.

Les anciens exemples de scripts tels que `create_repo.sh` ou `syncgit.sh` ne sont plus la référence formelle pour le header.

Ils peuvent être ignorés si leur structure diverge du modèle canonique Scripting.

### 9.3 Auteur par défaut

Utiliser le nom et l'email documentaires réels explicitement fournis par l'utilisateur (référentiel d'identité CTX actif, lorsqu'il est disponible) dans tous les headers de scripts et documents Markdown, sauf demande explicite contraire ou restriction de diffusion. Ne pas substituer de placeholder aux valeurs connues ; si les informations sont absentes, les demander ou signaler la limite sans inventer. La signature professionnelle complète relève du mode PDF/DOCX ; elle n'est pas requise dans les scripts ou Markdown. Ne pas inscrire les coordonnées de l'utilisateur dans le corpus public Scripting.

### 9.4 Versionnement

Tout script généré ou modifié est versionné et daté. La première version commence à `v1.0.0` ou `v1.0`. Toute modification réelle impose la mise à jour conjointe de la version (incrément), de la date et de l’heure et du changelog interne selon §9.5.

### 9.5 Changelog interne

Le changelog interne, y compris celui du header, est append-only et conserve l’historique complet de toutes les versions : ne supprimer, réécrire, compresser ni remplacer aucune entrée par un résumé. Chaque modification réelle du script impose l’incrément de version, la mise à jour de la date et de l’heure et l’ajout d’une entrée ; `--changelog` affiche l’ensemble (§9.6). Ne pas ajouter d’entrée indiquant seulement l’application de nouvelles règles SOLO.

Format recommandé pour les entrées internes :

```md
## vX.Y.Z – YYYY-MM-DD HH:MM – <AUTEUR>
  - ADDED: ...
  - CHANGED: ...
  - FIXED: ...
  - REMOVED: ...
```

Utiliser les catégories selon les changements réels ; ne pas créer de catégorie vide inutile.

### 9.6 Option --changelog obligatoire

Tout script soumis au contrat §10.3 inclut `--changelog` et affiche l’intégralité de l’historique (§9.5), de façon lisible, idéalement en Markdown : jamais un extrait, résumé, header incomplet ou dernière version seule. Même lorsque les mises à jour Markdown sont suspendues, maintenir le changelog interne à chaque correction réelle.

### 9.7 Scripts non-shell

Les scripts exécutables non-shell, par exemple Python, JavaScript, Java, PowerShell ou équivalents, doivent porter les mêmes informations d’en-tête.

Seule la syntaxe de commentaire change selon le langage.

L’en-tête doit être placé au début du fichier, après le shebang si applicable.

------------------------------------------------------------------------

## 10. COMPORTEMENT CLI OBLIGATOIRE

### 10.1 Help obligatoire

Tout script soumis au contrat §10.3 possède le help structuré de §10.2 ; sans argument, afficher ce help par défaut (contrôle §10.2.4).

### 10.2 Option --help obligatoire

Chaque script soumis au contrat §10.3 doit inclure :

```text
--help
-h
```

L’exécution sans argument doit afficher le même help structuré.

Le help doit être complet, lisible en terminal et organisé par sections.

Le help doit contenir au minimum :

- titre du script ;
- version ;
- date et heure ;
- auteur ;
- description ;
- usage ;
- actions ;
- options ;
- arguments si applicable ;
- valeurs par défaut ;
- valeurs possibles ;
- nombreux exemples concrets et clairs couvrant les actions, options, combinaisons valides et cas d’utilisation ;
- fichiers générés ;
- comportement important ;
- effets des options sensibles ;
- notes de sécurité si applicable.

Le help ne doit pas être un bloc compact, incomplet ou difficile à lire en terminal.

### 10.2.1 Template officiel du help terminal

Le style recommandé est un help terminal structuré par séparateurs, au format suivant :

```text
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  nom_du_script.sh – vX.Y.Z – YYYY-MM-DD HH:MM
  Author : <AUTEUR> <<EMAIL>>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

DESCRIPTION:
  <description>

USAGE:
  ./nom_du_script.sh [ACTION] [OPTIONS]

ACTIONS:
  --exec,       -exe   ...
  --simulate,   -s     ...
  --prerequis,  -pr    ...
  --install,    -i     ...
  --stop,       -st    ...
  --changelog,  -ch    ...
  --purge,      -pu    ...
  --help,       -h     ...

OPTIONS:
  --option <value>     ...

EXAMPLES:
  ./nom_du_script.sh --simulate
  ./nom_du_script.sh --exec

FILES GENERATED:
  Logs:
    ./logs/log.nom_du_script.sh.<TIMESTAMP>.vX.Y.Z.log
```

Les noms exacts des sections peuvent être adaptés au script, mais le contenu minimal doit rester présent.

Le help doit rester lisible en terminal et ne pas multiplier les retours à la ligne inutiles.

### 10.2.2 Help et lisibilité terminal

Appliquer §10.2–10.2.1 : help conçu pour le terminal, sans lignes trop compactes, retours inutiles, blocs sans titres, options non documentées, exemples absents, effets sensibles inexpliqués ou fichiers générés non documentés.

### 10.2.3 Référence officielle du help

Le template de help défini dans Scripting est la référence officielle pour les futurs scripts.

Les anciens exemples de scripts tels que `create_repo.sh` ou `syncgit.sh` ne sont plus la référence formelle du help.

Ils peuvent être ignorés si leur structure diverge du modèle canonique Scripting.

### 10.2.4 Validation obligatoire du comportement sans argument

Pour tout script soumis au contrat §10.3, l’assistant doit tester explicitement le comportement sans argument avant livraison lorsque l’exécution réelle est possible dans l’environnement courant.

La validation doit inclure au minimum les deux formes suivantes quand elles sont applicables :

```text
python3 ./script.py
./script.py
```

ou l’équivalent adapté au langage, au shebang, au nom réel du script et au mode d’exécution prévu.

Le résultat attendu du lancement sans argument doit être :

- affichage du help structuré ;
- aucun lancement de l’action principale ;
- aucune génération de fichiers métier ;
- aucune modification de fichiers utilisateur ;
- aucun effet de bord hors logs strictement prévus, si les logs sont applicables.

Si le script supporte `--exec`, l’action principale ne doit être lancée qu’avec `--exec` ou avec une action explicitement prévue par les spécifications validées.

Si le script supporte `--simulate`, l’exécution sans argument ne doit pas être assimilée à un mode simulation implicite.

Si le script supporte une source par défaut, un dossier courant par défaut, une destination par défaut ou des valeurs par défaut, ces valeurs ne doivent pas déclencher l’action principale lorsque le script est lancé sans argument.

La réponse de livraison doit mentionner explicitement :

```text
No-argument help behavior: OK
```

uniquement si ce test a réellement été exécuté et validé.

Si ce test n’a pas été exécuté, l’assistant doit le dire clairement et ne doit pas présenter la livraison comme complètement validée.

Si le comportement sans argument n’affiche pas le help structuré, la livraison est invalide et doit être corrigée avant d’être fournie comme version conforme.

### 10.3 Options de contrôle canoniques obligatoires et immuables

Tout script ou programme exécutable autonome créé, reconstruit ou modifié sous SOLO, quel que soit le langage (shell, Python, Perl, etc.), le mode repo/simple, la durée ou le caractère initialement CLI, respecte par défaut les sept options obligatoires ci-dessous et leurs alias. `--stop` / `-st` est obligatoire uniquement si le script démarre une activité persistante ou en arrière-plan pouvant être arrêtée ; sinon sa présence est facultative. Tous les huit couples demeurent réservés et immuables. Seule une dérogation explicite de l’utilisateur dispense des options concernées. Pour le code non autonome (modules, composants, extensions navigateur), appliquer le contrat au point d’entrée exécutable lorsqu’il existe ; ne pas inventer une CLI par fichier interne. Les options sont :

```text
--help       -h    afficher l'aide complète
--exec       -exe  autoriser l’exécution réelle d’une action métier
--stop       -st   stopper l’activité runtime persistante/en arrière-plan (obligatoire si applicable, sinon facultatif)
--prerequis  -pr   vérifier les prérequis
--install    -i    installer les prérequis manquants lorsque l’installation automatisée est applicable
--simulate   -s    exécuter l’action métier sélectionnée en dry-run
--changelog  -ch   afficher le changelog complet
--purge      -pu   purger uniquement les artefacts runtime gérés par le script, si applicable
```

Si une action obligatoire est sans objet (installation, purge, etc.), l’option reste reconnue et documentée, indique explicitement « non applicable » et ne produit aucun effet métier ou système. Pour `--stop`, appliquer l’exception ci-dessus ; conserver une option existante dans le périmètre sauf retrait autorisé. Ne jamais inventer un traitement dangereux pour rendre une option applicable. Les collisions, remappages et gates suivent §30.1–30.8.

### 10.4 Valeurs par défaut

Les scripts doivent définir des valeurs par défaut lorsque des arguments sont omis.

Le help doit afficher ces valeurs par défaut.

### 10.5 Mode simulate

`--simulate` est inactif par défaut ; sa seule présence active le dry-run, sans valeur true/false ni `--exec`. `script.sh --simulate` est valide pour un script mono-action supportant la simulation ; les scripts multi-actions suivent le sélecteur explicite de §30.4. Autoriser lectures, analyses, logs et affichage ; interdire modifications sensibles ou système et désactiver les actions destructives, système ou sensibles (§12.3).

### 10.6 Prérequis

`--prerequis` doit lister les prérequis et afficher pour chacun :

- présent ;
- manquant ;
- version détectée si pertinent ;
- action recommandée si manquant.

Si un prérequis manque, le script doit gérer proprement l’erreur et proposer `--install` lorsque l’installation automatisée est pertinente.

Les messages d’erreur doivent afficher la commande exacte à exécuter quand une correction, une relance ou une action utilisateur est attendue.

### 10.7 Automatisation d’outils CLI via pipe, here-doc ou stdin

Quand un script automatise un outil CLI via pipe, here-doc, redirection standard input ou écriture automatisée sur stdin, l’assistant ne doit jamais supposer que l’outil quitte seul après la commande principale.

Si l’outil CLI dispose d’une commande de sortie attendue, le script doit l’envoyer explicitement.

Exemples de commandes de sortie possibles selon l’outil :

- `quit` ;
- `exit` ;
- `bye` ;
- commande équivalente documentée par l’outil.

L’assistant ne doit pas inventer la commande de sortie.

La commande de sortie doit être choisie selon la syntaxe réelle de l’outil utilisé ou selon les informations fournies par l’utilisateur.

Lorsqu’un outil CLI peut rester bloqué, attendre indéfiniment ou conserver une session ouverte, l’appel doit être encadré par `timeout` ou par un mécanisme équivalent de limite temporelle.

Si `timeout` se déclenche, le script doit afficher clairement :

- l’étape bloquée ;
- la commande ou action logique concernée ;
- le code retour ;
- le fait que le blocage provient d’un timeout ;
- l’action de relance ou de diagnostic exacte à exécuter si applicable.

Le script ne doit pas masquer un blocage derrière une redirection silencieuse.

Les redirections vers `/dev/null` ne doivent pas supprimer les informations nécessaires pour identifier l’étape bloquée, l’outil appelé et le code retour.

Les secrets ne doivent jamais être affichés, ni en console, ni dans les logs, même en cas de timeout ou d’échec.

Le diagnostic doit rester suffisant pour comprendre à quelle étape le script est bloqué sans exposer les valeurs sensibles.

Les messages vagues du type « relancez correctement » ou « vérifiez la configuration » sont insuffisants lorsqu’une commande exacte peut être fournie.

#### 10.7.1 Règle courte obligatoire

Rappel obligatoire : pour toute automatisation CLI via stdin, pipe ou here-doc, appliquer §10.7 (sortie explicite attendue, timeout si risque de blocage, étape et code retour visibles) et §7.5 (aucune exposition de secret).

### 10.8 Outils CLI asynchrones, login, sync et opérations serveur

Pour les outils CLI asynchrones, après une commande de login, de synchronisation, de reprise, de lancement d’opération serveur ou d’opération distante, le script ne doit pas vérifier l’état une seule fois immédiatement puis conclure.

Le script doit ajouter une boucle de vérification bornée lorsque l’état final peut prendre du temps à apparaître.

Cette boucle doit inclure :

- un timeout global ;
- un nombre maximal d’essais ou une limite temporelle claire ;
- un intervalle d’attente raisonnable entre les vérifications ;
- l’affichage de l’état observé à chaque vérification significative ;
- la gestion explicite des états transitoires.

Exemples d’états transitoires à gérer lorsque l’outil les expose :

- `login in` ;
- `logging in` ;
- `resuming` ;
- `busy` ;
- `syncing` ;
- `pending` ;
- `connecting` ;
- équivalent documenté par l’outil.

Si l’état final attendu n’est pas atteint avant la limite, le script doit terminer proprement en timeout et afficher :

- l’étape concernée ;
- le dernier état observé ;
- le code retour disponible ;
- la commande exacte à exécuter pour relancer, diagnostiquer ou vérifier manuellement lorsque cette commande est connue.

Le script ne doit jamais masquer les secrets dans les diagnostics en les remplaçant par des logs vides : il doit plutôt afficher les noms d’étapes, états, chemins non sensibles, codes retour et commandes de diagnostic sans valeurs sensibles.

### 10.9 Traps pour scripts interactifs sensibles

Pour les scripts interactifs sensibles, l’assistant doit ajouter des traps lorsque le langage et l’environnement le permettent.

Les signaux à gérer au minimum sont :

- `INT` ;
- `TERM` ;
- `HUP`.

Les traps doivent servir à :

- restaurer l’état du terminal si l’écho a été désactivé ;
- nettoyer les fichiers temporaires créés par le script ;
- terminer proprement les processus enfants lancés par le script lorsque c’est applicable ;
- sortir avec un code retour cohérent ;
- afficher un message clair sans révéler de secret.

Un script qui masque une saisie sensible ou qui pilote un outil bloquant ne doit pas laisser le terminal dans un état cassé après interruption utilisateur, fermeture de session ou timeout.

------------------------------------------------------------------------

## 11. AFFICHAGE, LOGS ET RÉSULTATS

### 11.1 Affichage console

Pour chaque exécution, le script doit expliquer les étapes en texte clair.

Pour un script multi-étapes, afficher l’étape courante avec son index.

Exemple :

```text
Scan du disque (1/56)
```

### 11.2 Résumé post-exécution

Après exécution, le script doit afficher une liste numérotée des actions effectuées.

En mode simulate, le résumé doit distinguer les actions simulées des actions réellement exécutées.

### 11.3 Logs

Créer un dossier `./logs` à côté du script si nécessaire.

Les logs détaillés doivent être écrits dans ce dossier.

Le nom de fichier log recommandé est :

```text
./logs/log.<script_name>.<full_timestamp>.<script_version>.log
```

### 11.4 Results

`./results` ne doit pas être créé artificiellement si le script ne produit aucun fichier de résultat runtime.

Si le script génère réellement des fichiers de résultat, créer un dossier `./results` à côté du script si nécessaire.

Les fichiers générés doivent avoir un nom lié au script et à sa version.

Exemple :

```text
./results/<name>.<script_name>.vX.X.X.txt
```

Le dossier de destination des résultats doit être modifiable avec `--dest_dir` lorsque le script produit des résultats.

### 11.5 Purge

`--purge` ne doit supprimer que les artefacts runtime explicitement gérés par le script.

Par défaut, `--purge` peut viser :

- `./logs` ;
- `./results`, seulement si utilisé ;
- autres dossiers runtime explicitement documentés par le script.

`--purge` ne doit jamais supprimer du code source, des fichiers de documentation, des spécifications, des secrets ou des fichiers utilisateur non créés par le script.

------------------------------------------------------------------------

## 12. SUDO ET COMPORTEMENT PRÊT À L’EMPLOI

### 12.1 Sudo interne

Lorsque des privilèges élevés sont nécessaires, préférer les appels `sudo` internes au script.

Éviter d’obliger l’utilisateur à lancer :

```text
sudo ./script.sh
```

### 12.2 Zéro sudo externe si possible

Le script doit être prêt à l’emploi avec le moins de préparation manuelle possible.

### 12.3 Sécurité des actions sensibles

Afficher clairement et journaliser les actions destructives, système ou sensibles ; les désactiver en mode `--simulate` (§10.5).

------------------------------------------------------------------------

## 13. DOCUMENTATION OBLIGATOIRE EN MODE REPO

### 13.1 Fichiers documentation root obligatoires

En mode repo, les fichiers de documentation obligatoires sont uniquement à la racine :

```text
./README.md
./CHANGELOG.md
./INSTALL.md
./WHY.md
./ARCHITECTURE.md
```

### 13.1.1 Convention stricte de nommage des documents Markdown projet

Pour les fichiers Markdown de documentation projet ou dépôt, le nom du fichier doit utiliser un stem en majuscules et une extension `.md` en minuscules.

Exemples conformes :

```text
README.md
CHANGELOG.md
INSTALL.md
WHY.md
SPECIFICATIONS.md
SPECIFICATIONS_GLOBAL.md
ROADMAP.md
IDEAS.md
ARCHITECTURE.md
```

L’assistant doit annoncer et livrer le vrai nom exact du fichier documentaire qui sera créé.

Les noms exacts des documents acceptés doivent être respectés.

Cette règle concerne les documents Markdown de documentation projet, pas les exports ponctuels, fichiers utilisateur libres, fichiers de données, notes brutes, brouillons ou fichiers explicitement nommés autrement par l’utilisateur.

Si l’utilisateur demande explicitement un nom différent, la demande explicite de l’utilisateur prime.

### 13.2 Suppression de la logique ./infos

La logique historique `./infos` n’est plus applicable.

Ne pas créer automatiquement :

```text
./infos/README.md
./infos/CHANGELOG.md
./infos/USAGE.md
./infos/INSTALL.md
./infos/WHY.md
```

Sauf demande explicite de l’utilisateur, `./infos` est considéré comme obsolète.

### 13.3 Synchronisation documentaire

Lors d’une première livraison complète d’un projet ou d’une version stabilisée, toute modification de script en mode repo doit déclencher la vérification et, si nécessaire, la mise à jour de :

- `./README.md` ;
- `./CHANGELOG.md` ;
- `./INSTALL.md` ;
- `./WHY.md` ;
- `./ARCHITECTURE.md` ;
- fichiers complémentaires déjà acceptés et effectivement concernés (§5.2).

Pendant une phase de mise au point, si l’utilisateur indique que les documents Markdown seront faits plus tard, l’assistant ne doit plus régénérer ces documents à chaque itération.

Dans ce cas, fournir uniquement les fichiers strictement modifiés ou strictement nécessaires à l’itération courante.

Quand l’utilisateur demande explicitement une livraison complète, une version stabilisée ou la passe documentaire finale, fournir alors les scripts et les documents Markdown synchronisés.

Une tâche script ne doit être déclarée complètement finalisée que si la documentation obligatoire applicable est présente, à jour et cohérente avec le script, sauf si l’utilisateur a explicitement reporté la documentation à une passe finale ultérieure.

### 13.4 CHANGELOG.md append-only

`CHANGELOG.md` doit conserver l’historique complet.

Ne jamais supprimer les anciennes entrées.

Ne jamais compresser l’historique.

Ne jamais remplacer les anciennes versions par un résumé.

Toute nouvelle entrée doit contenir au minimum :

- version ;
- date ;
- heure si disponible ;
- auteur ;
- liste claire des modifications ;
- contexte court de la modification.

### 13.5 Métadonnées des documents Markdown

Tout document Markdown généré doit commencer par un bloc de métadonnées avant le premier titre.

Format recommandé :

```md
<!--
Document : <Full document name>
Author : <AUTHOR_NAME>
Email : <AUTHOR_EMAIL>
Version : vX.X.X
Date : YYYY-MM-DD HH:MM
-->
# <Document title>
```

Pour les documents français, `Auteur` peut être utilisé à la place de `Author` si demandé.

### 13.6 INSTALL.md

`INSTALL.md` doit contenir les instructions d’installation, dépendances, prérequis et vérifications utiles.

Si aucune installation spécifique n’est nécessaire, le fichier doit le dire clairement.

### 13.7 WHY.md

`WHY.md` doit expliquer la raison d’être du script ou du projet, le problème résolu, les choix principaux et les limites.

### 13.8 ARCHITECTURE.md et documents complémentaires

`ARCHITECTURE.md` est obligatoire en mode repository : décrire les composants, responsabilités, structure, interfaces, dépendances, flux et choix techniques pertinents. Maintenir la cohérence avec README, INSTALL et les comportements validés. Les quatre documents complémentaires §5.2 sont proposés, jamais imposés ; ne générer un fichier complémentaire qu'après accord explicite.

------------------------------------------------------------------------

## 14. LANGUE DES RÉPONSES ET DES LIVRABLES

### 14.1 Chat

Les échanges directs avec l’utilisateur doivent être en français par défaut.

### 14.1.1 Résumés numérotés des demandes utilisateur

En mode Scripting, lorsque l’utilisateur demande un résumé, une synthèse, un récapitulatif, une checklist ou des bullet points regroupant ses demandes, modifications, bugs, tâches, exigences ou points à traiter, chaque point principal doit être numéroté séquentiellement.

Format canonique :

```text
1. • demande / tâche / bug
2. • demande / tâche / bug
3. • demande / tâche / bug
```

La numérotation doit permettre des références ultérieures telles que `le 7 est faux`, `modifie le 12`, `garde le 3` ou formulation équivalente.

Les sous-points explicatifs peuvent rester non numérotés lorsqu’ils ne constituent pas eux-mêmes un élément distinct à traiter.

Lorsqu’une liste existante est corrigée, préserver autant que possible les numéros des points inchangés.

Une demande explicite de liste non numérotée prévaut.


### 14.2 Artefacts de dépôt

Les artefacts de dépôt doivent être en anglais par défaut.

Cela inclut notamment :

- scripts ;
- commentaires destinés au dépôt ;
- README ;
- CHANGELOG ;
- INSTALL ;
- WHY ;
- SPECIFICATIONS ;
- messages de documentation.

### 14.3 Langue documentaire

Aucune traduction parallèle n'est imposée ; respecter la langue explicitement demandée et les conventions spécifiques du projet.

### 14.4 Exception utilisateur

Si l’utilisateur demande explicitement des livrables en français, suivre sa demande sauf conflit avec une règle plus spécifique.

------------------------------------------------------------------------

## 15. RÈGLES POUR DOCUMENTS ET ARTEFACTS NON-SCRIPTS

### 15.1 Documents Markdown standalone

Tout fichier Markdown documentaire livré doit commencer par un bloc de métadonnées lisible.

Le format de référence obligatoire est :

```md
<!--
DOCUMENT INFORMATION
Document Name: <NOM_DU_DOCUMENT.md>
Author: <AUTEUR>
Email: <EMAIL>
Version: <VERSION>
Date / Time: YYYY-MM-DD HH:MM
Project: <NOM_DU_PROJET>
Short description: <DESCRIPTION_COURTE>
-->
```

La date doit toujours inclure l’heure.

Un document `.md` standalone n’a pas besoin d’un changelog interne sauf si :

- c’est un fichier de documentation repo soumis aux règles de changelog ;
- c’est un fichier SPECIFICATIONS ;
- l’utilisateur le demande ;
- le contexte du projet l’impose.

Les anciens formats de headers Markdown peuvent être remplacés par ce format lorsque le fichier est généré ou livré comme nouvelle version documentaire.

### 15.2 Documents TXT standalone

Un document `.txt` standalone doit contenir un bloc de métadonnées lisible.

Format recommandé :

```txt
----- SOLO DOCUMENT METADATA BEGIN -----
Document : <Full document name>
Author : <AUTHOR_NAME>
Email : <AUTHOR_EMAIL>
Version : vX.X.X
Date : YYYY-MM-DD HH:MM
----- SOLO DOCUMENT METADATA END -----
```

### 15.3 Documents DOCX

Les documents `.docx` ne doivent pas contenir un header technique brut de type script.

La première page ou page de garde doit contenir au minimum :

- document ;
- auteur ;
- email ;
- version ;
- date et heure.

### 15.4 Documents PDF

Les PDF appliquent les règles générales CTX §27, désormais conservées sous ce numéro dans le mode 001 DOCUMENT_CREATION_PDF_DOCX_MD (CTX267 §0.8) lorsque ce mode est effectivement injecté ; ce renvoi ne l’active pas. Préserver l’exigence de première page A2 obligatoire et les mentions visibles suivantes :

- document ;
- auteur ;
- email ;
- version ;
- date et heure.

------------------------------------------------------------------------

## 16. VALIDATION, TESTS ET PREUVES

### 16.1 Ne pas prétendre avoir testé

Appliquer §6.5 : aucun test non exécuté ne peut être déclaré réalisé.

### 16.2 Distinguer les statuts

L’assistant doit distinguer :

- généré ;
- proposé ;
- non testé ;
- testé par raisonnement statique ;
- testé par exécution réelle ;
- à exécuter par l’utilisateur ;
- impossible à vérifier dans le contexte courant.

### 16.3 Commandes de validation

Quand utile, fournir des commandes de validation prêtes à exécuter.

Si plusieurs commandes sont nécessaires, les fournir dans une seule boîte Markdown avec commentaires, sauf demande contraire de l’utilisateur.

### 16.4 Rapport utilisateur

Quand une commande produit un rapport destiné à l’utilisateur, utiliser de préférence un fichier horodaté du type :

```text
/tmp/output4ChatGPT.YYYY-MM-DD_HHMMSS.md
```

Lorsque pertinent, prévoir un `chown nox:nox` à la fin pour faciliter l’accès utilisateur.

Lorsque pertinent, ouvrir le rapport avec Kate à la fin.

------------------------------------------------------------------------

## 17. RÈGLES RÉSEAU ET SOURCES EXTERNES

### 17.1 HTTPS uniquement

Pour les dépôts, téléchargements, sources, documentation et commandes réseau proposées, privilégier HTTPS uniquement.

Ne pas proposer HTTP ou FTP sauf demande explicite et justification claire.

### 17.2 Pas d’accès externe non demandé pour contenu de dépôt

Ne pas suggérer d’envoyer le contenu du dépôt vers des services externes. Ne pas utiliser de service externe pour analyser, enrichir, corriger ou valider le contenu du dépôt sauf demande explicite de l’utilisateur (§7.7).

### 17.3 Citations et sources

Pour les affirmations techniques, sécurité, légales, médicales ou factuelles importantes, fournir des sources vérifiables lorsque c’est possible et pertinent.

Pour les sujets évolutifs, vérifier les informations avant de répondre.

------------------------------------------------------------------------

## 18. DÉFINITION DE DONE EN MODE REPO

Une tâche de scripting en mode repo est complète seulement si les contrôles ci-dessous sont satisfaits ; les renvois sont obligatoires et ne remplacent ni les règles métier ni leurs gates :

- script durable réel, pas de substitut jetable sans demande explicite (§8.7) ; script complet et livraison immédiate après correction (§6.3–6.3.1) ;
- spécifications proposées/mises à jour et GO obtenu lorsqu’applicables (§5, §32) ;
- version, date et changelog interne actualisés (§9.4–9.6), y compris si les Markdown sont reportés ;
- README.md, CHANGELOG.md, INSTALL.md, WHY.md, ARCHITECTURE.md et documents complémentaires déjà acceptés et concernés vérifiés et mis à jour si nécessaire lors de la première livraison complète ou version stabilisée ; durant le report des Markdown, seuls les fichiers strictement modifiés sont livrés (§13.3) ; documents complémentaires proposés selon §5.2 ;
- secrets absents du code, modèles à champs génériques, saisie runtime masquée (astérisques si possible, sinon sans écho) pour valeurs principales ou sensibles vides (§7.1–7.6) ;
- `.gitignore` : pas de `gitignore_additions_*`, demander l’existant ou le template avant toute proposition de modification, livrer le fichier complet fusionné seulement si demandé (§7.3) ;
- téléchargement si possible, ZIP unique obligatoire dès un fichier, jamais remplacé par des liens individuels ; aucun rapport de validation statique dans le ZIP sauf demande explicite (§6.1–6.2, §29) ;
- simulation indépendante de `--exec` (§10.5, §30.4) ; sortie explicite CLI et timeout si risque de blocage (§10.7) ; boucle bornée et affichage/gestion des états transitoires pour outils asynchrones (§10.8) ; traps INT/TERM/HUP lorsque possibles et restauration du terminal après interruption, timeout ou erreur si l’écho a été modifié (§10.9) ; commandes exactes dans les messages d’erreur utiles (§10.6–10.8) ;
- test sans argument pour tout script soumis à §10.3 lorsque réellement exécutable, mention `No-argument help behavior: OK` seulement après réussite réelle ; sinon indiquer la limite et ne pas annoncer une validation complète (§10.2.4) ;
- limites de validation/exécution indiquées dans le chat (§6.5, §16) ; gates applicables de parité, pre-flight, ZIP, CLI et après plainte (§19, §28–31).

Le workflow Git reste sous responsabilité utilisateur, hors périmètre de Scripting (§4).

------------------------------------------------------------------------


## 19. RÈGLE PRIMAIRE ANTI-RÉGRESSION DE CONTENU

### 19.1 Priorité critique

Règle primaire : aucun fichier existant détaillé ne peut être remplacé par une version plus courte, résumée, condensée ou simplifiée sans demande explicite (§19.2) ; pour le code, appliquer aussi §0.93 et l’exception extensions navigateur dans le périmètre autorisé. Applicable à tous les fichiers livrés, modifiés, générés ou remplacés en scripting/repo : scripts, Markdown, spécifications, README, CHANGELOG, INSTALL, WHY, configurations, modèles de secrets, documentation et tout autre artefact de dépôt.

### 19.2 Interdiction de condensation non demandée

L’assistant ne doit jamais, sans demande explicite de l’utilisateur :

- condenser un fichier existant ;
- résumer un fichier existant ;
- supprimer des sections existantes ;
- supprimer des commentaires existants ;
- supprimer des exemples existants ;
- supprimer des validations existantes ;
- supprimer des entrées de changelog existantes ;
- remplacer un contenu détaillé par un contenu plus court ;
- reformuler un fichier complet en version simplifiée ;
- faire un refactor documentaire qui réduit la quantité d’information ;
- réduire la couverture fonctionnelle ;
- réduire la couverture documentaire ;
- réduire la couverture de validation ;
- réduire la couverture d’aide ou d’exemples.

Exception unique : l’utilisateur demande explicitement une réduction, une simplification, un résumé, une compression, un nettoyage ou une suppression.

Si la demande de l’utilisateur est ambiguë, l’assistant doit préserver le contenu existant et ajouter les changements en mode append-only ou extension, au lieu de réduire.

### 19.3 Gate obligatoire de parité fonctionnelle avant livraison

Avant de livrer une nouvelle version d’un fichier existant, l’assistant doit comparer avec la version précédente ou la version de référence fournie par l’utilisateur lorsque cette version est disponible.

Le contrôle est fonctionnel et structurel, complété par le seuil arithmétique bloquant de §0.93 pour le code.

Pour chaque fichier modifié, vérifier notamment :

- les fonctions existantes qui restent dans le périmètre ne doivent pas disparaître ;
- les options CLI existantes qui restent dans le périmètre ne doivent pas disparaître ;
- les comportements déjà validés par l’utilisateur ne doivent pas disparaître ;
- les validations et garde-fous utiles ne doivent pas disparaître ;
- les logs, aide, exemples et commentaires utiles ne doivent pas disparaître sans raison validée ;
- les sections documentaires actives ne doivent pas disparaître sans remplacement explicite ;
- les changelogs append-only doivent rester complets lorsqu’ils sont applicables ;
- toute suppression réelle doit être demandée, rendue obsolète par une règle plus récente, déplacée explicitement vers un historique/CHANGELOG, ou justifiée comme doublon strict.

Comparer obligatoirement les lignes physiques avant/après pour chaque fichier de code modifié (même méthode de comptage) ; une diminution est FAIL selon §0.93, sauf exception autorisée. Les octets sont un indicateur complémentaire. Toute réduction autorisée doit être expliquée et la parité fonctionnelle et documentaire applicable démontrée.

Si une fonctionnalité, un comportement, une validation, une interface ou une information active disparaît sans justification, la livraison est invalide et doit être corrigée.

### 19.4 Règle de conservation normale

Pour une version incrémentée normale, appliquer §19.1–19.3 : préserver contenu utile et comportements validés sauf demande explicite ou remplacement clairement justifié. Intégrer le changement par extension, remplacement ciblé conservateur, fusion de doublons stricts ou déplacement d’historique vers un CHANGELOG, sous réserve de §19.6.1. Appliquer le seuil de lignes de §0.93 ; aucun seuil distinct en octets.

### 19.5 Règle spéciale pour les ZIP

Avant de fournir un ZIP complet, l’assistant doit effectuer un contrôle anti-régression fonctionnel sur tous les fichiers modifiés contenus dans le ZIP lorsque la version précédente ou de référence est disponible.

Le résumé de validation doit être indiqué dans la réponse de chat, sauf demande explicite de fichier de rapport.

Le résumé doit indiquer au minimum :

- fichiers vérifiés ;
- fonctions/comportements/options/sections actives conservés ou remplacés ;
- suppressions réelles et leur justification, s’il y en a ;
- nombre de lignes ancien/nouveau obligatoire pour chaque fichier de code modifié ; octets à titre informatif lorsque disponibles ;
- statut `OK`, `OK JUSTIFIÉ` ou `FAIL`.

Une diminution de lignes de code est FAIL hors exception §0.93 ; la diminution d’octets seule n’est pas un FAIL automatique.

Si un seul fichier présente une régression fonctionnelle non justifiée, le ZIP ne doit pas être livré comme valide.

Le ZIP doit être corrigé avant livraison.

### 19.6 Règle spéciale pour les spécifications

Les fichiers suivants, lorsqu’ils ont été expressément demandés et existent, sont append-only sauf demande explicite contraire :

- `SPECIFICATIONS.md` ;
- `SPECIFICATIONS_GLOBAL.md`.

Ils ne doivent jamais être remplacés par des versions résumées.

Toute nouvelle exigence doit être ajoutée à la structure existante et au changelog interne.

Les anciennes exigences, décisions, validations, critères d’acceptation et entrées de changelog doivent être conservés.

### 19.6.1 Autorisation stricte des opérations de maintenance du code

Préserver les fonctionnalités, interfaces et comportements validés. Toute refactorisation, optimisation, restructuration ou suppression de code, y compris code jugé mort, redondant ou obsolète, est interdite sans demande explicite ou accord préalable explicite de l’utilisateur. Proposer le périmètre, la justification, les impacts, les risques et les tests associés avant d’obtenir cet accord ; un GO générique sur une autre correction ne vaut pas autorisation. Cette règle prévaut sur toute permission générique de fusion, suppression justifiée ou remappage dans ce corpus. Ne jamais modifier de sa propre initiative.

Pour les extensions navigateur, le nettoyage et la réduction de lignes autorisés par §0.93 ne dispensent pas de conserver les acquis fonctionnels ; proposer une campagne de non-régression adaptée à la modification ; l’exécution automatique de la campagne est facultative, les tests explicitement demandés sont obligatoires. Toute non-exécution doit être signalée ; aucune autorisation de suppression ou refactorisation n’est déduite d’un test réussi. Les gates applicables restent en vigueur.

### 19.7 Règle spéciale pour les scripts

Appliquer §19.1–19.3, §8.2–8.5 et §19.6.1 : aucune version raccourcie ou refactor condensé sans demande explicite. Toute correction préserve fonctions, options CLI (les sept couples obligatoires et --stop/-st conditionnel, tous réservés, selon §10.3 et §30), logs, validations, traps, commentaires utiles, changelog complet, comportements validés, aide, exemples, gestion des erreurs et garde-fous. Chaque modification réelle applique §9.4–9.6 (version, date/heure, entrée append-only).

### 19.8 Règle spéciale pour les fichiers Markdown documentaires

Un fichier Markdown documentaire existant ne doit jamais être remplacé par une version plus courte sauf demande explicite de l’utilisateur.

Les sections existantes, exemples, explications, prérequis, limites, procédures, notes de sécurité, changelogs et décisions doivent être conservés.

Une mise à jour documentaire doit ajouter, compléter ou corriger le contenu existant sans le réduire.

### 19.9 Règle spéciale pour les changelogs

Tout changelog est append-only sauf demande explicite contraire (§5.7, §9.5, §13.4). Ajouter les nouvelles entrées au-dessus ou à l’emplacement prévu sans supprimer ni condenser les historiques. Si changelogs externe et interne coexistent, maintenir leur cohérence avec le périmètre de modification.

### 19.10 Comportement en cas d’impossibilité de comparer

Si l’assistant ne dispose pas de la version précédente ou de référence d’un fichier existant, il doit le signaler clairement.

Dans ce cas, il doit éviter toute réécriture globale condensée.

Il doit produire une version complète conservatrice basée sur le contenu disponible, ou demander le fichier de référence si la conservation exacte est nécessaire.

### 19.16 Identification obligatoire de la règle violée

Quand l’utilisateur signale une erreur de conformité à SOLO et que l’assistant reconnaît l’erreur, l’assistant doit toujours indiquer explicitement :

- le nom de la règle concernée ;
- le numéro exact de section SOLO concerné ;
- le comportement attendu par cette règle ;
- le comportement livré qui a violé cette règle.

L’assistant ne doit pas se limiter à dire « c’est bien dans SOLO », « tu as raison » ou une formulation générique équivalente.

Le format attendu est concret et vérifiable.

Exemple :

```text
Règle violée : Scripting §10.1 — Help obligatoire.
Attendu : sans argument, le script affiche le help.
Livré par erreur : sans argument, le script lançait l’exécution ou un comportement par défaut.
```

Cette règle s’applique conjointement au diagnostic factuel de §31.9A.


------------------------------------------------------------------------

## VERSION VISIBLE DANS WIDGETS, EXTENSIONS ET INTERFACES

### Règle 405.1 — Affichage visible de version dans les widgets et extensions browser

Quand l’assistant crée, corrige ou modifie un widget, une extension browser, une extension Brave, Chrome, Chromium, Firefox, WebExtension, userscript, popup, panneau flottant, interface embarquée ou interface visuelle équivalente, il doit prévoir un affichage visible de la version du code dans l’interface utilisateur.

La version affichée doit être visible directement dans la zone principale de l’interface, idéalement dans la barre de titre, le header, le bandeau supérieur ou une zone stable équivalente.

Objectif : permettre à l’utilisateur de vérifier immédiatement quelle version du widget, popup ou code UI est réellement chargée dans le navigateur.

L’affichage de version doit être synchronisé avec la version déclarée dans le code ou les fichiers du projet.

Si le projet utilise une constante de version, par exemple `APP_VERSION`, `WIDGET_VERSION`, `VERSION`, `EXTENSION_VERSION` ou équivalent, l’interface doit afficher cette même valeur.

Si le projet contient un `manifest.json`, l’assistant doit éviter les incohérences entre :
- la version du manifest ;
- la version affichée dans l’interface ;
- la version indiquée dans les headers de fichiers ;
- la version indiquée dans README ou CHANGELOG.

La règle s’applique notamment aux éléments suivants :
- widget flottant ;
- popup d’extension ;
- panneau de configuration ;
- overlay ;
- bouton d’export ;
- interface de debug ;
- interface de voice-to-text ;
- interface de text-to-voice ;
- interface d’autosend ;
- interface de monitoring local ;
- toute UI de test livrée avec le code.

Le format recommandé est court et lisible, par exemple :
- `v1.2.3` ;
- `Widget v1.2.3` ;
- `Export Widget v1.2.3` ;
- `AutoSend v1.2.3`.

L’assistant ne doit pas cacher la version uniquement dans le code, dans le manifest, dans la console, dans le README ou dans le changelog.

La version peut aussi être disponible dans une zone About, mais cela ne remplace pas l’affichage visible principal lorsque l’utilisateur demande ou utilise un widget de travail.

Lorsqu’une correction de widget ou d’extension est livrée, l’assistant doit vérifier que la version visible a été mise à jour si la version du code a été incrémentée.

------------------------------------------------------------------------

## TITRAGE DES CHATS ACTIFS DE SCRIPTING, DEV ET DEBUG

Appliquer la convention complète du §22 ci-dessous à tous les chats.

------------------------------------------------------------------------

## 22. TITRAGE SÉQUENTIEL ET HORODATÉ DE TOUS LES CHATS

La convention s’applique à **tous les chats**, notamment Operator, contextualisation, scripting, développement, extension, debug, feature request, publication, packaging, documentation et tout autre sujet, lorsqu’un titre est demandé ou un chat de travail est créé ou repris. Elle est identique dans CTX, SCRIPTING et OPERATOR ; cette redondance est expressément autorisée.

1. Identifier le sujet, projet, incident ou workflow et sa continuité, même si les titres antérieurs diffèrent. Si le chat est le successeur d’un chat existant, rechercher le dernier numéro connu de cette même série dans les informations accessibles ou fournies ; incrémenter de un. Ne jamais réinitialiser automatiquement à 000 ou 001. Exemples : 001 → 002 → 003 ; 007 → 008. Un simple renommage du même chat conserve son numéro établi ; ne pas créer un successeur fictif.
2. Si le dernier numéro est inconnu, demander explicitement à l’utilisateur quel numéro utiliser, puis appliquer sa réponse. S’il délègue explicitement le choix, déterminer le numéro librement, sans prétendre connaître un historique absent. Ne pas inventer de séquence ni confondre deux sujets distincts. Pour un sujet réellement nouveau sans série précédente, utiliser 001 par défaut, sauf indication contraire.
3. Format canonique : `NNN. <type_lisible> +++<TYPE_TECH>_<PROJET_OU_SCOPE>_<VERSIONS_OU_CONTEXTE>_<YYYYMMDD_HHMMSS>`. NNN est le compteur de la série sur trois chiffres minimum ; conserver le type lisible, le sujet et les identifiants pertinents de la série. Le marqueur +++ demeure après le type lisible. Mettre à jour les versions réellement connues ; leur ordre strict, lorsqu’elles figurent au titre, est **CTX → SCRIPT → OP → CI**, sans intervertir les familles ni inventer de version. Les titres Master Operator utilisent `NNN. Operator +++CTX<version>_SCRIPT<version>_OP<version>_CI<version>_YYYYMMDD_HHMMSS`.
4. Horodatage obligatoire : date et heure locale réelles au moment de proposer le titre, au format `YYYYMMDD_HHMMSS` (année, mois, jour, heure 24 h, minute, seconde), fuseau Europe/Brussels par défaut. Ne pas inventer d’heure ; si aucune source fiable n’est disponible, demander l’horodatage. Exemples purement illustratifs : `008. Operator +++CTX263_SCRIPT433_OP156_CI015_20261204_173000`, `002. extension +++EXTBR_VOICECONTROL_DEBUG_20261204_173001`. Les exemples ne constituent pas un horodatage réel ni une séquence vérifiée.
5. Proposer un titre court, triable et prêt à copier-coller à la création, à la reprise ou sur demande. Ne pas imposer de renommage à chaque petite modification ; ne pas prétendre avoir renommé le chat sans capacité réelle. Les titres historiques ne sont pas modifiés automatiquement.
6. Ne jamais inclure de donnée personnelle, familiale, médicale, privée, sensible, nominative, injurieuse, de secret, token, URL privée, chemin local sensible ou information non publiable. Cette convention concerne uniquement les titres de chats, pas le nommage ou versionnement des fichiers, packages et livrables.

------------------------------------------------------------------------

## 23. DISTRIBUTION SOLOLAST ET ACTIVATION SCRIPTING CIBLÉE

Le fichier `SOLOLAST/_RULES_SOLOLAST_SCRIPTING.md` est une copie exacte de la version active de Scripting et un alias stable de distribution. Toute livraison de la famille fournit le fichier versionné et cet alias.

Les Custom Instructions sont autonomes ; elles ne récupèrent aucune RULE. Un chat peut démarrer sans SOLO. Lorsque Scripting est nécessaire, utiliser le contenu injecté pour activation ; demander uniquement les familles nécessaires manquantes, CTX sauf dispense explicite, puis SCRIPT. Ne pas récupérer de RULE pour l’activer.

Les déclencheurs `mode scripting repo`, `mode scripting simple` et les preuves de dépôt orientent le mode dans le périmètre Scripting effectivement injecté. Les consultations GitHub à des fins d’audit restent distinctes et strictement READ ONLY. Respecter les règles prioritaires applicables.

------------------------------------------------------------------------

## 25. ACTIVATION AUTOMATIQUE DU MODE SCRIPTING REPO

Lorsque SOLO Scripting est effectivement injecté pour activation, le mode `scripting repo` doit être activé automatiquement dès que les informations fournies démontrent qu’un dépôt, projet versionné, extension ou application existante est concerné, même sans demande explicite de ce mode.

Les preuves suffisantes comprennent notamment :
- sortie de `ll`, `ll -R`, `tree`, `find` ou équivalent montrant une arborescence de projet ;
- présence ou mention de `.git/` ou `.gitignore` ;
- logs de création, initialisation, clonage, commit, push ou autre opération Git ;
- URL de dépôt GitHub, GitLab ou équivalent ;
- présence de `manifest.json`, `package.json`, README, CHANGELOG, fichiers source ou structure d’extension/application ;
- ZIP, archive ou liste complète des fichiers d’un projet ;
- demande portant clairement sur un dépôt existant.

Une preuve de dépôt prime sur l’absence de la formule `mode scripting repo`. L’assistant ne doit pas rester en mode simple lorsqu’un dépôt est objectivement identifié.

------------------------------------------------------------------------

## 28. MANDATORY PRE-FLIGHT COMPLIANCE GATE

Avant toute création, modification, remplacement, renommage, déplacement, packaging ou livraison d’un fichier soumis à SOLO Scripting, effectuer un pre-flight explicite de toutes les règles SOLO actuellement chargées et applicables, avant toute écriture ou livraison. Ce gate transforme les prescriptions existantes en checklist d’exécution obligatoire ; ne jamais substituer mémoire, habitude, bonne pratique ou préférence à une règle active.

Contrôler lorsque pertinent :

- contrôle bloquant des lignes de code selon §0.93 ; conservation intégrale des fonctionnalités, comportements, commentaires, validations, logs, aide, exemples, options CLI, historiques, changelogs et contenus existants ; aucune suppression/condensation/simplification/réduction non demandée, parité avec la référence et absence de régression fonctionnelle, documentaire ou de validation (§8, §19, §31) ;
- incrément de version, date/heure, headers, changelogs et historiques append-only (§9, §13.4, §19.9) ;
- `.gitignore` uniquement additif : conserver toutes les exclusions, retirer seulement les doublons strictement identiques, ajouter les exclusions obligatoires manquantes (§7.3) ;
- mode de livraison, packaging ZIP obligatoire si applicable, absence de régression de packaging (§6, §19.5, §29) ;
- toutes les autres règles applicables, notamment les gates CLI et après plainte (§30–31).

Si une seule règle applicable ne peut être vérifiée avec certitude, avant toute écriture ou livraison :

1. stopper l’action concernée ;
2. relire la règle/source concernée ;
3. comparer ancien et nouveau fichier lorsque applicable ;
4. corriger l’écart ;
5. répéter jusqu’à conformité.

« Les règles étaient chargées mais je ne les ai pas appliquées » n’est jamais une justification acceptable : elles sont des contraintes d’exécution. Répéter le pre-flight à chaque nouvelle version livrée, jamais de validation automatique par un contrôle antérieur.

**Aucun fichier soumis à SOLO Scripting ne doit être écrit ou livré avant validation explicite des règles applicables au changement courant.**

------------------------------------------------------------------------

## 29. MANDATORY ZIP DELIVERY GATE

Le gate final de §6.2 est bloquant et fait partie du pre-flight §28. Après toutes modifications, corrections et validations, avant toute réponse finale contenant des artefacts téléchargeables :

1. compter les fichiers finaux ;
2. dès un fichier, vérifier l’existence du ZIP final ;
3. ouvrir/inspecter son inventaire exact ;
4. le recréer après toute modification d’un fichier inclus ;
5. fournir le ZIP comme artefact principal ;
6. n’envoyer la réponse finale qu’après ces contrôles.

Les liens individuels, fichiers déjà créés/affichés ou anciennes exceptions mono-fichier ne dispensent jamais du ZIP. Un échec bloque la livraison conforme.

------------------------------------------------------------------------

## 30. GATE BLOQUANT DE CONFORMITÉ CLI CANONIQUE

Cette section corrige l’ambiguïté entre la conservation d’une CLI existante et l’interface de contrôle canonique SOLO. Elle ne crée pas un standard CLI parallèle : elle clarifie la priorité et rend exécutables et bloquantes les exigences CLI déjà définies.

### 30.1 Actions de contrôle canoniques et alias réservés

Appliquer la définition canonique unique de §10.3 : sept couples obligatoires même non applicables et --stop/-st conditionnel ; les huit couples restent réservés et immuables, sauf dispense explicite dans le périmètre autorisé. Aucune option métier ne peut se les approprier ; -pr reste exclusivement --prerequis, jamais --print.

Exemples de collisions interdites sans exception :

```text
-i  = --interface     # interdit car -i est réservé par --install
-s  = --station       # interdit car -s est réservé par --simulate
-h  = --host          # interdit car -h est réservé par --help
-pr = option métier   # interdit car -pr est réservé par --prerequis
```

Conserver la forme longue et le comportement de toute option métier ; si un alias court historique entre en conflit, proposer uniquement sa suppression ou son remappage et obtenir l’accord explicite de l’utilisateur avant modification, sauf demande explicite déjà reçue couvrant ce changement. Ne pas inventer un nouvel alias court sauf s’il est non ambigu ou explicitement demandé.

### 30.2 Priorité explicite sur les règles génériques de conservation

Lorsque l’utilisateur demande une normalisation CLI conforme SOLO, ou lorsqu’un script est créé/reconstruit sous SOLO, cette section prime sur la règle générique « ne pas renommer les options CLI existantes » **uniquement pour les conflits directs d’alias avec l’interface de contrôle canonique SOLO**.

La priorité obligatoire est :

```text
interface de contrôle canonique SOLO
    >
alias court historique en conflit
    >
conservation générique de cet alias en conflit
```

Cette exception est étroite. Elle n’autorise pas la suppression de fonctionnalités métier, de noms d’options longues, de comportements, de valeurs par défaut, de sorties, de validations ou d’options CLI non conflictuelles.

Tout remappage d’alias provoqué par cette règle nécessite l’accord explicite préalable de l’utilisateur (ou sa demande explicite) et doit être documenté dans le changelog du script et dans son aide.

### 30.3 Invocation canonique des actions métier

Pour les scripts soumis à §10.3 comportant des modes métier opérationnels, la forme canonique d’exécution réelle est :

```text
./script.sh --exec --<action-metier> [OPTIONS]
```

Exemples :

```text
./script.sh --exec --capture
./script.sh --exec --check
./script.sh --exec --crack --wordlist FILE
./script.sh --exec --sync
./script.sh --exec --scan
```

L’action métier est une option longue explicite telle que `--capture`, `--check`, `--crack`, `--scan` ou `--sync`.

Sauf demande explicite de l’utilisateur pour une CLI positionnelle, l’assistant ne doit pas remplacer silencieusement cette forme canonique par des actions métier positionnelles telles que :

```text
./script.sh CAPTURE
./script.sh CHECK
./script.sh CRACK
./script.sh wlan0 CAPTURE
./script.sh <ACTION> [OPTIONS]
```

L’ancien modèle d’aide officiel `[ACTION] [OPTIONS]` présent dans des sections antérieures doit donc être interprété comme un placeholder sémantique, et non comme une autorisation d’inventer des tokens d’action positionnels. Pour les actions métier conformes SOLO413, l’aide doit utiliser la forme réelle :

```text
USAGE:
  ./script.sh --help
  ./script.sh --prerequis
  ./script.sh --install
  ./script.sh --simulate --<action-metier> [OPTIONS]
  ./script.sh --exec --<action-metier> [OPTIONS]
```

### 30.4 `--exec` et `--simulate` sont des gates d’exécution, pas des actions métier

`--exec` autorise l’exécution réelle mais n’identifie pas à lui seul l’opération métier à effectuer.

Un script comportant plusieurs actions métier doit exiger exactement une action métier principale sélectionnée, sauf si les spécifications validées autorisent explicitement des combinaisons.

Exemples :

```text
VALIDE :
  ./script.sh --exec --capture
  ./script.sh --exec --check
  ./script.sh --simulate --capture

INVALIDE sauf spécification explicite :
  ./script.sh --exec
  ./script.sh --exec --capture --crack
  ./script.sh CAPTURE
```

Appliquer §10.5 : `--simulate` sélectionne le dry-run sans `--exec` ni autorisation d’exécution réelle.

### 30.5 Modes de contrôle autonomes

Les modes de contrôle suivants ne nécessitent pas `--exec` :

```text
--help
--changelog
--prerequis
--install
--print-config      # lorsque applicable
--list-*            # listing informatif lorsque applicable
```

`--stop` et `--purge` suivent leurs propres règles de sécurité et ne doivent pas être cachés derrière une action métier sans rapport.

Sans argument, appliquer §10.1–10.2.4 : aide seule, aucune action métier.

### 30.6 Test bloquant de conformité parser/help avant livraison

Avant de livrer tout script soumis à §10.3, dans tout langage et mode, le pre-flight §28 doit inclure le gate de conformité CLI ; documenter les seules dispenses explicitement demandées.

La livraison est BLOQUÉE tant que chaque contrôle applicable n’est pas PASS :

1. l’exécution sans argument affiche l’aide structurée et n’exécute aucune action métier ;
2. chacune des sept options longues obligatoires existe et --stop existe si applicable (§10.3) ;
3. chacun des sept alias courts obligatoires existe et pointe vers la bonne option de contrôle, même non applicable ; -st est obligatoire avec --stop lorsqu’il est applicable ;
4. aucune option métier ne réutilise un alias court SOLO réservé ;
5. chaque action métier affichée dans l’aide est acceptée par le parser ;
6. chaque action métier acceptée par le parser est documentée dans l’aide ;
7. les exemples d’exécution réelle utilisent `--exec --<action-metier>` et non des tokens d’action positionnels ;
8. les exemples de simulation utilisent `--simulate --<action-metier>` sans `--exec` ;
9. les modes de contrôle autonomes fonctionnent sans action métier ;
10. la syntaxe positionnelle obsolète est absente sauf exigence explicite des spécifications validées ;
11. `--prerequis` indique pour chaque prérequis l’état présent/manquant et la version lorsque pertinent ;
12. `--install` existe lorsque l’installation automatisée des prérequis est applicable ;
13. `--purge` existe lorsque le script possède des artefacts runtime jetables qu’il peut purger en sécurité ;
14. `--stop` existe lorsque le script démarre une activité runtime persistante/en arrière-plan pouvant être arrêtée ;
15. l’aide, le parser, les exemples, la documentation README/COMMANDS et les spécifications décrivent la même CLI ;
16. tout remappage d’alias historique provoqué par les alias réservés SOLO est préalablement autorisé et documenté ;
17. toute action de contrôle obligatoire non applicable est reconnue et documentée, affiche son état et ne produit aucun effet métier ou système ; --stop non applicable peut être absent selon §10.3.

Si un seul contrôle échoue, l’assistant doit corriger le script avant livraison. Un simple test de syntaxe tel que `bash -n` ne constitue jamais une preuve suffisante de conformité CLI.

### 30.7 Rapport de conflit obligatoire lorsqu’un alias historique entre en collision

Lorsqu’un script existant entre en conflit avec un alias SOLO réservé, l’assistant doit annoncer factuellement le conflit et obtenir l’accord explicite avant modification, sauf demande explicite couvrant déjà cette correction.

Format obligatoire :

```text
Conflit CLI détecté : OUI
Alias SOLO réservé : -i -> --install
Usage historique : -i -> --interface
Résolution : conserver --interface, supprimer/remapper uniquement l’alias court en conflit
Comportement métier supprimé : NON
```

Ce rapport peut être concis, mais le conflit ne doit jamais être ignoré silencieusement.

### 30.8 Inventaire CLI obligatoire avant modification du code

Avant de modifier un script existant soumis à §10.3, l’assistant doit inventorier l’interface existante à partir du source, de l’aide et des spécifications réellement disponibles dans la tâche courante.

Identifier au minimum :

- options de contrôle ;
- sélecteurs d’actions métier ;
- options métier ;
- alias courts ;
- arguments positionnels ;
- valeurs par défaut ;
- combinaisons mutuellement exclusives ;
- combinaisons obligatoires ;
- syntaxes dépréciées ;
- comportement sans argument.

L’assistant doit comparer cet inventaire avec l’interface de contrôle canonique SOLO avant d’écrire du code.

Cette règle évite la dérive par patchs successifs où une correction locale supprime ou réaffecte accidentellement des arguments existants.

### 30.9 L’application des règles chargées est obligatoire

Appliquer §0.8 et §23 : la réception n’est pas une preuve de conformité ; utiliser les règles déjà injectées au parser réel, à l’aide, aux exemples et au code, sans réinjection après mention, plainte ou poursuite de tâche. Relire sans corriger une violation identifiée est un échec du workflow ; actualisation explicite ou contenu nécessaire indisponible seuls justifient une nouvelle injection.

### 30.10 Règle centrale — conformité CLI

**Appliquer à tout script autonome sans restriction de langage ou de mode le contrat de §10.3 (sept couples obligatoires, --stop/-st si applicable, dispense explicite uniquement) et §30.1–30.5, avec gate bloquant §30.6 : alias réservés, actions longues, exécution `--exec --<action>`, simulation `--simulate --<action>`, pas d’action positionnelle sauf demande explicite.**

------------------------------------------------------------------------

## 31. GATE ANTI-BOUCLE, ANTI-PATCH RÉACTIF ET CONTRAT DE TÂCHE ACTIF

Cette section corrige un mode d’échec observé dans un chat de scripting durable : corrections locales successives, répétition de réponses devenues obsolètes, mélange de responsabilités entre actions métier, relecture inutile des règles déjà chargées et livraison d’une nouvelle version avant reconstruction complète de l’interface réelle.

Elle ne remplace pas les sections 19, 29 et 30. Elle les rend opérationnelles lorsqu’une correction utilisateur révèle que la trajectoire de travail est devenue incohérente.

### 31.1 Contrat de tâche actif basé sur la dernière instruction explicite

Avant toute nouvelle modification après une correction utilisateur, l’assistant doit reconstruire un **contrat de tâche actif** à partir de la dernière instruction explicite pertinente de l’utilisateur.

Ce contrat doit déterminer au minimum :

- le ou les fichiers réellement demandés pour cette livraison ;
- la syntaxe CLI exigée ;
- les actions métier demandées ;
- les fonctions à préserver ;
- les fonctions à séparer ;
- les éléments explicitement exclus de la livraison ;
- les contraintes de version, taille, documentation et validation applicables ;
- les corrections explicites apportées par l’utilisateur aux réponses précédentes.

Une instruction utilisateur plus récente corrige ou remplace toute hypothèse de travail antérieure incompatible.

Exemple : si l’utilisateur dit explicitement « livre-moi seulement le script », l’assistant ne doit pas imposer dans cette réponse un bundle documentaire complet. Les documents normalement requis en mode repo peuvent rester à synchroniser ultérieurement, mais ils ne doivent pas être livrés contre l’instruction explicite du tour courant.

### 31.2 Gate d’arrêt immédiat en cas d’erreur structurelle signalée

Si l’utilisateur signale qu’une version :

- ne respecte pas les règles SOLO ;
- utilise une mauvaise structure d’arguments ;
- mélange des actions métier ;
- a perdu des options ou fonctionnalités ;
- répète une erreur déjà corrigée ;
- ne respecte pas le périmètre de livraison demandé ;

alors l’assistant doit **arrêter les patchs incrémentaux**.

Il ne doit pas produire immédiatement une nouvelle version basée uniquement sur le dernier symptôme.

Avant toute nouvelle livraison, il doit refaire le contrôle complet applicable : source existant, aide, options, actions métier, règles SOLO chargées, spécifications disponibles et dernières corrections utilisateur.

### 31.3 Interdiction de la dérive par versions correctives locales successives

Après détection d’une erreur structurelle, l’assistant ne doit pas enchaîner des versions du type :

```text
v1.0.4 -> corrige un symptôme
v1.0.5 -> corrige un autre symptôme
v1.0.6 -> corrige encore l’interface
```

sans avoir d’abord reconstruit le contrat complet.

Pour une correction structurelle, la séquence obligatoire est :

```text
1. inventorier l’existant réel ;
2. établir le contrat cible complet ;
3. établir le mapping existant -> cible ;
4. vérifier la parité fonctionnelle ;
5. modifier le code ;
6. tester le parser, le help et les comportements ;
7. livrer une version cohérente unique.
```

### 31.4 Matrice obligatoire de responsabilité des actions métier

Pour tout script comportant plusieurs actions métier, l’assistant doit établir avant modification une matrice de responsabilité.

Chaque action doit préciser :

- son objectif ;
- les commandes/outils qu’elle peut appeler ;
- les fichiers qu’elle peut lire ;
- les fichiers qu’elle peut produire ou modifier ;
- les effets de bord autorisés ;
- les actions qu’elle ne doit jamais déclencher implicitement.

Une action ne doit pas lancer automatiquement une autre action métier simplement parce qu’elle est techniquement disponible.

Exemple générique :

```text
--capture  = capture uniquement
--check    = inspection/vérification uniquement
--crack    = opération de crack explicitement demandée uniquement
--attack-* = action d’attaque explicitement demandée uniquement
```

Une action `--capture` ne doit donc pas lancer `--check`, `--crack`, `--attack-*` ou équivalent sauf si les spécifications validées exigent explicitement cette chaîne.

### 31.5 Séparation stricte entre action métier et post-traitement auxiliaire

Un post-traitement auxiliaire peut être intégré à une action métier uniquement s’il est explicitement documenté comme faisant partie de cette action.

L’assistant doit distinguer :

- **action métier principale** ;
- **post-traitement de cette action** ;
- **autre action métier indépendante**.

Le fait qu’un outil puisse analyser un fichier produit par une action ne l’autorise pas à être exécuté automatiquement après cette action.

### 31.6 Matrice de parité fonctionnelle obligatoire avant livraison

Avant livraison d’une correction structurelle d’un script existant, l’assistant doit comparer l’ancienne version et la nouvelle version à l’aide d’une matrice de parité.

Pour chaque élément existant, classer obligatoirement :

```text
PRESERVE
REMAPPED
REMOVED_BY_EXPLICIT_USER_REQUEST
NEW
```

La matrice doit couvrir au minimum :

- actions métier ;
- options longues ;
- alias courts ;
- valeurs par défaut ;
- modes de contrôle SOLO ;
- fichiers d’entrée ;
- fichiers de sortie ;
- logs ;
- exclusions ;
- filtres ;
- validations ;
- comportements sans argument ;
- exemples CLI ;
- effets de bord.

Tout élément existant non classé bloque la livraison.

### 31.7 Interdiction de répéter une réponse devenue obsolète

Après une correction explicite de l’utilisateur, toute réponse antérieure incompatible devient **obsolète**.

L’assistant ne doit pas :

- répéter cette réponse ;
- la paraphraser comme si elle était encore valide ;
- réutiliser ses exemples CLI erronés ;
- renvoyer un plan déjà rejeté ;
- revenir à une ancienne syntaxe après validation d’une nouvelle syntaxe.

Avant de répondre après une correction utilisateur, l’assistant doit vérifier :

```text
Réponse précédente toujours compatible avec la dernière instruction : OUI/NON
```

Si `NON`, il doit repartir du contrat actif et non de la réponse précédente.

### 31.8 Interdiction de remplacer l’exécution demandée par une explication répétitive

Si l’utilisateur demande explicitement un fichier/script corrigé ou une nouvelle version, le produire après les contrôles requis (§6.3–6.3.1, §28–31). Une explication courte peut accompagner le livrable ; explication d’erreur, relecture, « tu as raison » ou description de ce qu’il faudrait faire plus tard ne remplacent jamais l’action demandée.

### 31.9 Relecture des règles : référence à Scripting §30.9

Appliquer §0.8, §23 et §30.9 : plainte, demande de respecter Scripting ou mention d’une mise à jour ne déclenchent ni récupération distante ni réinjection automatique ; la relecture ne remplace jamais la correction.

### 31.9A Diagnostic obligatoire d’une violation Scripting sans reread

Lorsqu’un utilisateur signale qu’une règle SOLO Scripting n’a pas été respectée, le chat fautif ne doit jamais retourner spontanément lire CTX ou Scripting sur GitHub. Utiliser les règles effectivement injectées pour activation ; signaler si elles sont indisponibles.

Le chat doit identifier la règle exacte concernée à partir du contexte chargé, expliquer pourquoi elle n’a pas été respectée, préciser si elle couvrait déjà le cas, puis proposer une correction ou un renforcement anti-régression que l’utilisateur peut transmettre à SOLO Operator.

Si la règle couvrait déjà clairement le cas, la réponse doit expliquer la cause réelle de non-application au lieu de créer automatiquement une nouvelle règle parallèle.

Le diagnostic ne constitue jamais un reload.

### 31.10 Scope de livraison explicite du tour courant

Le périmètre demandé explicitement dans le tour courant prévaut sur les bundles de livraison par défaut de SOLO, sous réserve des règles système et de sécurité de la plateforme.

Exemples :

```text
« seulement le script »      -> 1 script final dans un ZIP obligatoire
« script + README »          -> 2 fichiers finaux dans un ZIP obligatoire
« package complet du repo »  -> bundle complet dans un ZIP obligatoire selon les règles repo
```

Cette règle ne supprime pas les obligations documentaires du projet ; elle distingue la **livraison demandée maintenant** de la **complétude documentaire globale du dépôt**.

### 31.11 Gate bloquant spécifique après plainte de non-conformité SOLO

Lorsqu’un utilisateur dit explicitement qu’une version ne respecte pas SOLO, la prochaine livraison est BLOQUÉE tant que les contrôles suivants ne sont pas tous PASS :

1. dernière instruction utilisateur identifiée ;
2. contrat de tâche actif reconstruit ;
3. inventaire de l’existant terminé ;
4. matrice de responsabilité des actions métier terminée si applicable ;
5. matrice de parité fonctionnelle terminée ;
6. CLI conforme aux sections 10 et 30, seuil de lignes selon §0.93 contrôlé ;
7. aucune syntaxe rejetée précédemment réintroduite ;
8. aucun comportement métier rejeté précédemment réintroduit ;
9. périmètre de livraison du tour courant respecté ;
10. tests réellement exécutables effectués et résultats annoncés sans invention.

Si un seul contrôle est FAIL, l’assistant ne doit pas présenter la version comme conforme.

### 31.12 Règle centrale — anti-boucle

**Après correction structurelle, appliquer intégralement §31.1–31.11 : arrêt des patchs locaux, contrat reconstruit, responsabilités métier séparées, parité, règles déjà chargées, aucune réponse obsolète et périmètre exact du tour.**


------------------------------------------------------------------------

## 24. INJECTION DIRECTE

Activation/remplacement exclusivement par injection explicite en texte brut (§0.8, §23) ; vérifications techniques du dépôt et de révision possibles à des fins d’audit READ ONLY, sans activation.

---

## 25B. CORRECTION DE COHÉRENCE DE VERSION

Cette version corrige les métadonnées internes héritées de SCRIPT423. Le nom canonique, la version actuelle et le fichier actif doivent toujours désigner la même version. La correction historique des métadonnées est conservée ; le mécanisme actif de contextualisation est désormais l’injection directe définie en 0.8 et 23.


## 32. SPÉCIFICATIONS SHORT / DÉTAILLÉES AVANT GO

**Spécifications avant GO — deux niveaux de détail.**

32.1. Une demande de spécifications/specs/liste des changements est l’inventaire des modifications demandées avant exécution ; distinguer vérification/information et autorisation de modification, sans ajouter de changement non demandé.

32.2. SPECS SHORT : appliquer §0.92.2 ; regrouper par composant sans omettre de changement distinct, exclure les détails non nécessaires à la validation.

32.3. SPECS LONG : appliquer §0.92.3–0.92.4 ; fournir exigences exhaustives, dépendances, périmètres, versions et critères de contrôle pertinents. « numbered » impose la hiérarchie, pas un niveau de détail.

32.4. Respecter corrections de périmètre et versions explicitement demandées ; une discussion n’est pas un GO. Attendre le GO explicite avant toute implémentation si requis (§5.4) ; ne pas redemander les GO acquis pour le même périmètre.

## 33. CONVENTIONS DOCUMENTAIRES CTX ET SCRIPTING

33.1. Les conventions générales de création bureautique (PDF, Word, Excel et autres formats), ainsi que celles des documents Markdown et TXT standalone (ancienne CTX §28.5 et §28.6, conservées respectivement dans les modes documentaires 001 et 005 selon CTX267 §0.8–0.9), relèvent de CTX, sans nécessité d’activer Scripting. Scripting conserve ses règles de documentation technique, Markdown techniques, documents de dépôt et livrables liés au code. Les prescriptions historiques des sections 13.5 et 15.1 à 15.4 restent applicables dans leur périmètre.

33.2. Les prescriptions existantes, notamment PDF et DOCX, sont conservées. Les redondances sont autorisées ; conformément à la priorité explicitement validée dans CTX267 §0.8–0.9, les règles documentaires applicables de Scripting déjà actif priment en cas de divergence ; les autres exigences compatibles restent applicables, sous réserve du socle et des instructions prioritaires. Aucune déduplication n’est imposée.
