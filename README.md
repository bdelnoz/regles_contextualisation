<!--
DOCUMENT INFORMATION
Document Name: README.md
Author: Bruno Delnoz
Email: bruno.delnoz@protonmail.com
Version: CTX268 / SCRIPT501 / OP170 / CI018 / TODO027
Date / Time: 2026-12-22 02:39:27 +0100
Project: NoXoZ-SOLO-AI-Contextualization-Framework
Short description: Présentation globale et structure
-->

## OP170 — 2026-12-22 02:39:27 +0100

Le README global est distribué en clair à la racine sous README.md. Le CHANGELOG global reste dans CHANGELOG.md.zip. Les autres fichiers de règles, modes et documents associés restent protégés, sauf CTX et SCRIPTING. Le .gitignore fourni est conservé avec une exclusion ciblée de README.md.zip.

## OP169 — 2026-12-22 02:14:56 +0100

- Distribution AES-256 individuelle des fichiers de règles, modes, Custom Instructions et Operator, avec leurs alias existants et documents associés.
- README et CHANGELOG globaux également protégés. CTX et SCRIPTING restent en clair avec leur documentation.
- Architecture et procédure d’installation actualisées. Aucun changement du .gitignore.
- Vérification des archives et empreintes à la construction ; tests Windows et navigateur réels à effectuer.

## OP168 — 2026-12-22 01:49:16 +0100

- Chiffrement AES-256 individuel des règles de modes privés, README et CHANGELOG.
- Conservation des noms .md.zip ; aucun SOLOLAST privé.
- Installation PowerShell avec contrôle SHA-256 et retrait conditionnel des sources remplacées.
- .gitignore inchangé ; aucun changement Git. Validation navigateur et Windows réel restant à effectuer.



## Distribution OP167

- ETNIC 003 SOLO269 : quatre archives individuelles `.md.zip` AES-256 ; alias classés 001–014. Le mode standard reste 001.
- Système et mot de passe de chiffrement confirmés explicitement avant livraison concernée. Les sources non chiffrées et le MASTER restent locaux.
- Windows : CMD natif sans Python, PowerShell, WSL, Git Bash ni dépendance tierce ; Linux : Zsh inchangé. Aucun accès Git. Le bloc de commandes clôt obligatoirement la livraison, après le lien, le bilan et les limites.


# NoXoZ-SOLO-AI-Contextualization-Framework

Baseline locale : **CTX268 / SCRIPT501 / OP167 / CI018 / TODO024** — 2026-12-21 22:50:52 +01:00.

Framework modulaire de contextualisation d’IA, avec injection explicite des référentiels utiles, règles de travail, modes et interface de distribution stable. Voir [INSTALL](INSTALL.md), [WHY](WHY.md), [ARCHITECTURE](ARCHITECTURE.md), [QUOTA_MITIGATION](QUOTA_MITIGATION.md) et [CHANGELOG](CHANGELOG.md).

## Familles et artefacts actifs

- `SOLO_rules_main/_RULES_SOLO167_RULESOPERATOR.md`
- `SOLO_rules_main/_RULES_SOLO268_CONTEXTUALISATION.md`
- `SOLO_rules_main/_RULES_SOLO501_SCRIPTING.md`
- `SOLO_rules_custom-instructions/_RULES_SOLO018_CUSTOM_INSTRUCTIONS.md` (CI018, contenu inchangé).
- `SOLOLAST/` : 18 alias stables, copie exacte des corpus.

## Modes externes

- `_RULES_SOLO269_CONTEXTUALISATION_MODE_DOCUMENT_CREATION_PDF_DOCX_MD.md` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_001_DOCUMENT_CREATION_PDF_DOCX_MD.md`
- `_RULES_SOLO264_CONTEXTUALISATION_MODE_READ_ALOUD.md` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_002_READ_ALOUD.md`
- `_RULES_SOLO269_CONTEXTUALISATION_MODE_ETNIC_DOCUMENT_CREATION_PDF_DOCX_MD.md.zip` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_003_ETNIC_DOCUMENT_CREATION_PDF_DOCX_MD.md.zip` (test AES-256, usage local).
- `_RULES_SOLO264_CONTEXTUALISATION_MODE_RAPPORT.md` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_004_RAPPORT.md`
- `_RULES_SOLO264_CONTEXTUALISATION_MODE_CREATION_MUSICALE.md` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_005_CREATION_MUSICALE.md`
- `_RULES_SOLO267_CONTEXTUALISATION_MODE_DOCUMENT_CREATION_GENERIC.md` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_006_DOCUMENT_CREATION_GENERIC.md`
- `_RULES_SOLO264_CONTEXTUALISATION_MODE_URGENCE_OPERATIONNELLE.md` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_007_URGENCE_OPERATIONNELLE.md`
- `_RULES_SOLO264_CONTEXTUALISATION_MODE_BUG_REPORTING.md` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_008_BUG_REPORTING.md`
- `_RULES_SOLO158_RULESOPERATOR_MODE_TESTING_PLAN.md` → `SOLOLAST/_RULES_SOLOLAST_RULESOPERATOR_MODE_009_TESTING_PLAN.md`
- `_RULES_SOLO267_CONTEXTUALISATION_MODE_CONVERSATION_VOCALE.md` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_010_CONVERSATION_VOCALE.md`
- `_RULES_SOLO264_CONTEXTUALISATION_MODE_COOL.md` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_011_COOL.md`
- `_RULES_SOLO264_CONTEXTUALISATION_MODE_CREATION_IMAGES_VIDEOS.md` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_012_CREATION_IMAGES_VIDEOS.md`
- `_RULES_SOLO264_CONTEXTUALISATION_MODE_CYBERSECURITY.md` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_013_CYBERSECURITY.md`
- `_RULES_SOLO264_CONTEXTUALISATION_MODE_TERMINATOR.md` → `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_014_TERMINATOR.md`

## Distribution et confidentialité

Le dossier `SOLO_rules_private/` est entièrement ignoré par Git, y compris tous ses descendants ; les anciennes exclusions sont conservées. Le ZIP intérieur à la racine est destiné à la maintenance locale, jamais à la publication. Les modes privés sont dans `SOLO_rules_private/`, leurs documents sous `SOLO_rules_private/.docs/`. Les références de mise en page restent locales. Les versions CTX et du mode 001 avec identité réservée restent protégées par des exclusions ciblées ; toute publication exige une autorisation distincte. Les documents publics de composants se trouvent dans leurs `docs/`. L’extension NoXoZ SOLO Control Center reste indépendante ; le changement de nom de l’alias CI nécessite son adaptation ultérieure.

La structure locale est regroupée sous `.other/` : `.bug_reporting/`, `.exports/`, `.old/`, `.release/` et `.zip/`. Installer depuis `.other/.zip/` ; le MASTER reste à la racine. Aucun appel Git ni contrôle SHA256 dans le bloc de livraison. Le rapport final détaille les opérations par fichier.

## Documentation antérieure (historique ; anciens chemins non opératifs)

<!--
DOCUMENT INFORMATION
Document Name: README.md
Author: Bruno DELNOZ
Email: bruno.delnoz@protonmail.com
Project: SOLO AI Rules by NoXoZ
Family: REPOSITORY
Version: CTX267 / SCRIPT500 / OP161 / CI018
Date / Time: 2026-12-09 02:59:43 +01:00
Status: LOCAL / NON PUBLIABLE SANS CONTRÔLE
Short description: Documentation et suivi de la baseline locale active.
-->

# SOLO Rules — Système de règles contextualisées

> **Baseline locale active : CTX267 / SCRIPT500 / OP161 / CI018 / TODO016**  
> Livraison locale : 2026-12-09 02:59:43 +01:00

**ATTENTION — LOCAL UNIQUEMENT :** Le mode 001 Document Creation PDF DOCX MD (version et alias) contient l'identité professionnelle complète demandée pour l'usage local. CI018 ne contient plus le bloc d’identité. Ne pas publier ces fichiers ni le FULL REPOSITORY sans accord distinct sur la diffusion ; `.gitignore` est conservé tel quel et n'exclut pas automatiquement les fichiers racine. GitHub demeure STRICTEMENT READ ONLY pour l'assistant et ses outils.

## Fonctionnement actuel

1. CI018, sans header, conserve la contextualisation initiale et la priorité des corpus injectés. Ses trois URL RAW pointent dans `SOLOLAST/` ; aucune récupération automatique ni activation par attachement. Les règles générales relèvent de CTX, l’identité documentaire du mode 001, les règles CLI de Scripting. Installation des CI par l’utilisateur uniquement.
2. L'utilisateur choisit et injecte le texte intégral du référentiel souhaité dans le chat, de préférence via Ctrl + Shift + V. Les consultations externes sont réservées aux audits et vérifications techniques ; elles ne constituent pas une activation.
3. CTX267 contient le socle général sans modes. Les treize modes CTX et le Testing Plan OP158 sont externes, injectés explicitement au besoin, manuellement ou par SOLO Control Center. Aucun chargement automatique ; chaque mode a son alias stable.
4. SCRIPT500 et OP161 sont injectés selon le besoin explicite. Confirmer la famille et la version effectivement injectées ; aucune procédure de restitution ni récupération automatique. Les annexes de maintenance ne constituent pas une activation.
5. Les 18 alias sont exclusivement dans `SOLOLAST/` ; ce sont des copies exactes des versions actives. Les anciennes versions et la documentation des modes retirés sont archivées localement à plat dans `.old/` par l'utilisateur.

## Trois familles MASTER et artefacts indépendants (CI et TODO)

| Famille | Versionnée | Alias actif |
|---|---|---|
| CTX267 | `_RULES_SOLO267_CONTEXTUALISATION.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION.md` |
| SCRIPT500 | `_RULES_SOLO500_SCRIPTING.md` | `SOLOLAST/_RULES_SOLOLAST_SCRIPTING.md` |
| OP161 | `_RULES_SOLO161_RULESOPERATOR.md` | `SOLOLAST/_RULES_SOLOLAST_RULESOPERATOR.md` |
| CI018 | `_CUSTINST_SOLO018_CUSTOM_INSTRUCTIONS.md` | `SOLOLAST/_CUSTINST_SOLOLAST_CUSTOM_INSTRUCTIONS.md` |
| TODO016 | `TODO_016.md` | — |

## Modes externalisés

Les treize modes CTX et le Testing Plan Operator sont identifiés par une séquence commune 001–014 dans les alias ; les numéros internes et versions des corpus existants sont conservés. Les modes 001 et 006 reprennent les sections CTX266 27 et 28 et le mode 010 fusionne Vocal et Conversation. CTX0.8/0.9 demandent l’injection du mode documentaire pertinent ou une dispense explicite. En cas de divergence, les règles documentaires de Scripting actif priment. CTX29 et CTX30 restent dans le socle. Les références historiques 27 et 28 désignent les règles des modes externes correspondants. Les PDF et DOCX natifs A2 et les prototypes validés sont préservés.

Historiquement, l'externalisation des modes n'a pas résolu le problème d'application observé ; le passage au texte brut est motivé par les premiers résultats utilisateur, pas par une preuve de conformité systématique. Le plan CTX248 V2 demeure une référence historique inchangée ; la méthodologie V2 est généralisée dans la spécification de création et le plan CTX262 est conservé comme plan figé à exécuter sur CTX262, non comme plan CTX264.


| NNN / Mode | Fichier versionné | Alias SOLOLAST |
|---|---|---|
| 001 DOCUMENT_CREATION_PDF_DOCX_MD | `_RULES_SOLO267_CONTEXTUALISATION_MODE_DOCUMENT_CREATION_PDF_DOCX_MD.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_001_DOCUMENT_CREATION_PDF_DOCX_MD.md` |
| 002 READ_ALOUD | `_RULES_SOLO264_CONTEXTUALISATION_MODE_READ_ALOUD.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_002_READ_ALOUD.md` |
| 004 RAPPORT | `_RULES_SOLO264_CONTEXTUALISATION_MODE_RAPPORT.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_004_RAPPORT.md` |
| 005 CREATION_MUSICALE | `_RULES_SOLO264_CONTEXTUALISATION_MODE_CREATION_MUSICALE.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_005_CREATION_MUSICALE.md` |
| 006 DOCUMENT_CREATION_GENERIC | `_RULES_SOLO267_CONTEXTUALISATION_MODE_DOCUMENT_CREATION_GENERIC.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_006_DOCUMENT_CREATION_GENERIC.md` |
| 007 URGENCE_OPERATIONNELLE | `_RULES_SOLO264_CONTEXTUALISATION_MODE_URGENCE_OPERATIONNELLE.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_007_URGENCE_OPERATIONNELLE.md` |
| 008 BUG_REPORTING | `_RULES_SOLO264_CONTEXTUALISATION_MODE_BUG_REPORTING.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_008_BUG_REPORTING.md` |
| 009 TESTING_PLAN | `_RULES_SOLO158_RULESOPERATOR_MODE_TESTING_PLAN.md` | `SOLOLAST/_RULES_SOLOLAST_RULESOPERATOR_MODE_009_TESTING_PLAN.md` |
| 010 CONVERSATION_VOCALE | `_RULES_SOLO267_CONTEXTUALISATION_MODE_CONVERSATION_VOCALE.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_010_CONVERSATION_VOCALE.md` |
| 011 COOL | `_RULES_SOLO264_CONTEXTUALISATION_MODE_COOL.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_011_COOL.md` |
| 012 CREATION_IMAGES_VIDEOS | `_RULES_SOLO264_CONTEXTUALISATION_MODE_CREATION_IMAGES_VIDEOS.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_012_CREATION_IMAGES_VIDEOS.md` |
| 013 CYBERSECURITY | `_RULES_SOLO264_CONTEXTUALISATION_MODE_CYBERSECURITY.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_013_CYBERSECURITY.md` |
| 014 TERMINATOR | `_RULES_SOLO264_CONTEXTUALISATION_MODE_TERMINATOR.md` | `SOLOLAST/_RULES_SOLOLAST_CONTEXTUALISATION_MODE_014_TERMINATOR.md` |

## Documentation et structure

- Racine : corpus et modes versionnés ; `SOLOLAST/` : alias de distribution des trois familles, CI et quatorze modes.
- CTX267 : règle d’or 0.0.0 conservée ; modes documentaires externalisés et fusion Conversation vocale. Les alias numérotés sont classés par NNN, non par le préfixe de famille ; contrôle de l’extension réservé à l’utilisateur.

- `README.md` : baseline et usage ; `CHANGELOG.md` : historique cumulatif du dépôt.
- `.docs/` : README versionnés, CHANGELOG maîtres et documents locaux de release ; `.private/` : règles locales privées, ne jamais publier.
- `.old/` : archives locales à plat ; `.zip/`, `.exports/` : archives et exports locaux ; exclusions historiques inchangées.
- `TODO_016.md` : tâches ouvertes, structure SHORT / DETAILS ; versionnement autonome.
- `.gitignore` : préservé, `/.bug_reporting/` déjà exclu ; les fichiers déjà suivis ne sont pas désindexés automatiquement. Les fichiers racine contenant l'identité nécessitent une décision de publication séparée.

## Production Operator

La dernière archive locale complète (ZIP ou TAR.GZ) fournie par l’utilisateur est le MASTER exclusif de production (0.8.8). Audit → spécifications → validation → GO explicite → production isolée → contrôles → ZIP complet. Le ZIP extérieur est extractible à la racine ; il contient `regles_contextualisation_CTX268_SCRIPT501_OP167_CI018.zip`, copie des mêmes fichiers sans auto-inclusion. Les deux archives excluent `.old/`, `.zip/`, `.git/`, `.exports/` ; aucune mutation GitHub. La réponse standard contient le lien direct FULL REPOSITORY, la baseline, le bilan et les éventuels NOK et limites, puis le bloc Zsh ou CMD unique avec archivage en dernier ; aucun contenu après ce bloc. La procédure standard §54, nominalement validée sous Zsh sur OP151, fournit un bloc unique depuis `.other/.zip/` pour décompresser, copier avec remplacement, archiver et nettoyer après succès. La méthode manuelle est disponible sur demande uniquement. Les anciens ZIP internes, y compris le nom générique hérité, sont archivés dans `.other/.old/` ; les deux noms de ZIP excluent TODO. Un seul lien FULL REPOSITORY est livré par défaut. Le ZIP interne sert de source de maintenance pour un nouveau chat Operator ; l’activation des règles demeure une injection explicite en texte brut. Le MODE TESTING PLAN V2 (§53 d’origine) est externalisé dans `SOLOLAST/_RULES_SOLOLAST_RULESOPERATOR_MODE_009_TESTING_PLAN.md` ; son injection explicite et le corpus source désigné restent nécessaires. Les validations fonctionnelles sont différées dans le TODO.

**Statut :** GO de production local ; validations fonctionnelles différées (TODO016). Ne pas confondre contrôle statique et preuve de comportement.
