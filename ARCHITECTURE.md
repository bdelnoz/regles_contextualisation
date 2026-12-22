<!--
DOCUMENT INFORMATION
Document Name: ARCHITECTURE.md
Author: Bruno Delnoz
Email: bruno.delnoz@protonmail.com
Version: CTX268 / SCRIPT501 / OP170 / CI018 / TODO027
Date / Time: 2026-12-22 02:39:27 +0100
Project: NoXoZ-SOLO-AI-Contextualization-Framework
Short description: Architecture globale
-->

## Distribution OP170

README.md global est en clair à la racine. CHANGELOG.md et les documents associés aux règles et modes restent protégés, sauf CTX et SCRIPTING. Le .gitignore exclut spécifiquement README.md.zip.

## Architecture de distribution OP169

Les fichiers de règles et modes publics et privés, Operator et Custom Instructions, sont distribués sous forme de ZIP AES-256 individuels .md.zip. Les README et CHANGELOG associés et le CHANGELOG global suit le même traitement, tandis que README.md global reste en clair. CTX, SCRIPTING et leur documentation restent en clair. Les autres documents globaux restent en Markdown.

Les alias existants de SOLOLAST suivent le format de leur composant. Aucun alias privé supplémentaire n’est créé. Control Center doit déchiffrer localement après saisie du mot de passe avant affichage ou injection. L’injection reste explicite. Le ZIP complet et son MASTER restent des livraisons locales. Le .gitignore existant est conservé ; le chiffrement ne vaut pas autorisation de publication.

## Distribution OP167

- ETNIC 003 SOLO269 : quatre archives individuelles `.md.zip` AES-256 ; alias classés 001–014. Le mode standard reste 001.
- Système et mot de passe de chiffrement confirmés explicitement avant livraison concernée. Les sources non chiffrées et le MASTER restent locaux.
- Windows : CMD natif sans Python, PowerShell, WSL, Git Bash ni dépendance tierce ; Linux : Zsh inchangé. Aucun accès Git. Le bloc de commandes clôt obligatoirement la livraison, après le lien, le bilan et les limites.


# Architecture globale SOLO

## 1. Responsabilités

| Composant | Rôle | Emplacement |
|---|---|---|
| CTX | Socle conversationnel | SOLO_rules_main/ |
| SCRIPT | Travail de développement et documentation | SOLO_rules_main/ |
| OP | Gouvernance, versionnement et livraison SOLO | SOLO_rules_main/ |
| Modes externes | Spécialités injectées au besoin | SOLO_rules_sub/ |
| CI | Contexte de compte minimal | SOLO_rules_custom-instructions/ |
| Distribution | Copies exactes stables | SOLOLAST/ |

Les trois dossiers de composants publics disposent chacun d'un `docs/` pour README versionnés et CHANGELOG maîtres stables. Le README et CHANGELOG racine concernent exclusivement le projet global. Les modes privés ne constituent pas une famille MASTER.

## 2. Flux

1. Le propriétaire choisit les corpus dans le référentiel ou dans SOLOLAST.
2. Il injecte les textes pertinents dans le chat. Le modèle applique les corpus effectivement injectés dans les limites disponibles.
3. Operator maintient les règles à partir du ZIP MASTER, sans récupération distante d'activation. Il produit un package complet avec versions, alias, documentation et contrôles.
4. L'utilisateur installe localement puis choisit les contenus autorisés à publier. Les archives de maintenance ne sont pas des corpus d'activation.

## 3. Séparation locale

`SOLO_rules_private/` (modes et `.docs/`, `.template/`), `.other/.release/`, `.other/.bug_reporting/`, `.other/.old/`, `.other/.zip/`, `.other/.exports/` et `.TODO_NNN.md` sont locaux. Les exclusions Git protègent également les fichiers d'identité réservée. Le Control Center reste un projet indépendant. Les alias de modes utilisent une numérotation de classement commune ; les versions sources ne sont pas confondues avec cet ordre.

## 4. Contrôles

Intégrité des ZIP, copie exacte des alias, historique cumulatif, tests de non-régression, absence de mutation Git distante et contrôle anti-fuite. Les validations comportementales et graphiques doivent être explicitement observées, jamais déduites d'un contrôle statique.
