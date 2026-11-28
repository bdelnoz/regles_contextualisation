# SOLO Rules — Système de règles contextualisées

> **Baseline active : CTX249 / SCRIPT428 / OP147 / CI011**  
> Dernière publication locale préparée : 2026-11-09 01:43:29 +01:00

SOLO rassemble des règles versionnées, des modes spécialisés et des instructions de chargement pour stabiliser le comportement de ChatGPT. Ce dépôt contient des fichiers publics à la racine et des éléments de travail locaux hors Git, protégés par `.gitignore`.

## Fonctionnement

1. Les Custom Instructions du compte ChatGPT utilisent le contenu de `_CUSTINST_SOLOLAST_CUSTOM_INSTRUCTIONS.md` (CI011).
2. Au premier message d'un nouveau chat, CTX est chargé depuis son URL GitHub **RAW** `SOLOLAST`, avec lecture intégrale jusqu'à EOF.
3. SCRIPT et OP sont chargés uniquement à la demande explicite de l'utilisateur.
4. Les cinq modes externalisés sont chargés et appliqués uniquement après activation explicite ou confirmation d'un déclencheur prévu.
5. Chaque lecture réelle complète est suivie d'un contrôle DÉBUT / MILIEU / FIN sans relecture. Ce contrôle ne dispense pas de l'application réelle des règles.
6. Une famille ou un mode déjà chargé reste actif dans le chat ; un RELOAD explicite est nécessaire pour relire sa source.

**GitHub reste READ ONLY pour l'assistant et ses outils.** Toute écriture distante relève exclusivement de l'utilisateur.

## Familles publiques principales

| Famille | Versionnée | Alias actif |
|---|---|---|
| CTX249 | `_RULES_SOLO249_CONTEXTUALISATION.md` | `_RULES_SOLOLAST_CONTEXTUALISATION.md` |
| SCRIPT428 | `_RULES_SOLO428_SCRIPTING.md` | `_RULES_SOLOLAST_SCRIPTING.md` |
| OP147 | `_RULES_SOLO147_RULESOPERATOR.md` | `_RULES_SOLOLAST_RULESOPERATOR.md` |
| CI011 | `_CUSTINST_SOLO011_CUSTOM_INSTRUCTIONS.md` | `_CUSTINST_SOLOLAST_CUSTOM_INSTRUCTIONS.md` |

## Modes autonomes

| Mode | Versionnée | Alias actif |
|---|---|---|
| Read Aloud | `_MODE_SOLO248_READ_ALOUD.md` | `_MODE_SOLOLAST_READ_ALOUD.md` |
| Rapport | `_MODE_SOLO248_RAPPORT.md` | `_MODE_SOLOLAST_RAPPORT.md` |
| Terminator | `_MODE_SOLO248_TERMINATOR.md` | `_MODE_SOLOLAST_TERMINATOR.md` |
| Création Images/Vidéos | `_MODE_SOLO248_CREATION_IMAGES_VIDEOS.md` | `_MODE_SOLOLAST_CREATION_IMAGES_VIDEOS.md` |
| Création Musicale | `_MODE_SOLO249_CREATION_MUSICALE.md` | `_MODE_SOLOLAST_CREATION_MUSICALE.md` |

CTX conserve directement les **modes 3 (Urgence opérationnelle), 7 (Cool) et 8 (Vocal)**. Les modes externalisés conservent leur numérotation initiale. Le mode musical SOLO249 ajoute les règles **6.33, 6.34 et 6.35**.

Chaque mode possède son `README_SOLOxxx_MODE_<NOM>.md` versionné et son `CHANGELOG_MODE_<NOM>.md` cumulatif dans `.docs/`.

## Documentation et structure du dépôt

- `README.md` : introduction publique et baseline actuelle.
- `CHANGELOG.md` : changelog public du dépôt, cumulatif.
- `.docs/` : README versionnés et CHANGELOG cumulés locaux, ignorés par Git.
- `.private/` : règles locales privées, ignorées par Git ; ne jamais publier.
- `.zip/` : ZIP locaux ; `.old/` : archives gérées manuellement ; `.exports/` : exports. Dossiers locaux ignorés par Git.
- `.gitignore` : règles de protection existantes inchangées.

Les fichiers `SOLOLAST` sont des **copies exactes** de leur version active ; leur chemin RAW reste stable lors des nouvelles versions. Les anciennes versions restent disponibles localement pour archivage manuel. Les ZIP de livraison Operator sont des artefacts **locaux complets** et peuvent inclure `.private/` : **ne jamais publier ces ZIP sur GitHub**.

## Production et validation Operator

Operator intervient pour les modifications des règles et de la documentation. Séquence stricte : **audit → spécifications → validation → GO explicite → production locale isolée → contrôles de conformité → ZIP complet**. Une approbation de principe n'autorise pas une modification non demandée. L'utilisateur reste le seul maître des versions publiées.

## Reproduire le dispositif

1. Héberger ses fichiers versionnés et les aliases `SOLOLAST` sur un dépôt accessible en lecture.
2. Rédiger des Custom Instructions courtes listant explicitement les URLs RAW et les conditions de chargement.
3. Conserver un fichier versionné et un alias byte-identique par famille et par mode.
4. Assurer la lecture intégrale EOF, un contrôle de restitution et une application vérifiée.
5. Maintenir des README et CHANGELOG séparés pour chaque famille et chaque mode.
