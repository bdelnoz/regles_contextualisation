<!--
DOCUMENT INFORMATION
Document Name: README.md
Author: Bruno DELNOZ
Email: bruno.delnoz@protonmail.com
Project: SOLO AI Rules by NoXoZ
Family: REPOSITORY
Version: CTX263 / SCRIPT434 / OP157 / CI016
Date / Time: 2026-12-04 17:42:22 +01:00
Status: LOCAL / NON PUBLIABLE SANS CONTRÔLE
-->

# SOLO Rules — Système de règles contextualisées

> **Baseline locale active : CTX263 / SCRIPT434 / OP157 / CI016 / TODO012**  
> Livraison locale : 2026-12-04 17:42:22 +01:00

**ATTENTION — LOCAL UNIQUEMENT :** CTX263 et CI016 (versions et alias) contiennent l'identité professionnelle complète demandée pour l'usage local. Ne pas publier ces fichiers ni le FULL REPOSITORY sans accord distinct sur la diffusion ; `.gitignore` est conservé tel quel et n'exclut pas automatiquement les fichiers racine. GitHub demeure STRICTEMENT READ ONLY pour l'assistant et ses outils.

## Fonctionnement actuel

1. Copier les Custom Instructions CI016 dans les paramètres du compte : première réponse exclusivement consacrée à l’injection CTX, sauf dispense explicite ou injection CTX déjà fournie au premier message ; trois URL RAW SOLOLAST pour l’utilisateur, aucune récupération automatique ni activation par attachement. Socle permanent CI016 : GitHub READ ONLY en 0.0, identité, A2 PDF/DOCX, CLI, préservation du code et accords, SPECS et livraison ; les corpus injectés priment pour les règles métier correspondantes.
2. L'utilisateur choisit et injecte le texte intégral du référentiel souhaité dans le chat, de préférence via Ctrl + Shift + V. Les consultations externes sont réservées aux audits et vérifications techniques ; elles ne constituent pas une activation.
3. CTX263 est monolithique : les onze modes sont contextualisés avec CTX et activés seulement selon leurs déclencheurs propres. Aucun fichier MODE autonome ni routage externe n'est actif.
4. SCRIPT434 et OP157 sont injectés selon le besoin explicite. Confirmer la famille et la version effectivement injectées ; aucune procédure de restitution ni récupération automatique. Les annexes de maintenance ne constituent pas une activation.
5. Les alias SOLOLAST sont des copies exactes des versions actives. Les anciennes versions et la documentation des modes retirés sont archivées localement à plat dans `.old/` par l'utilisateur.

## Trois familles MASTER et artefacts indépendants (CI et TODO)

| Famille | Versionnée | Alias actif |
|---|---|---|
| CTX263 | `_RULES_SOLO263_CONTEXTUALISATION.md` | `_RULES_SOLOLAST_CONTEXTUALISATION.md` |
| SCRIPT434 | `_RULES_SOLO434_SCRIPTING.md` | `_RULES_SOLOLAST_SCRIPTING.md` |
| OP157 | `_RULES_SOLO157_RULESOPERATOR.md` | `_RULES_SOLOLAST_RULESOPERATOR.md` |
| CI016 | `_CUSTINST_SOLO016_CUSTOM_INSTRUCTIONS.md` | `_CUSTINST_SOLOLAST_CUSTOM_INSTRUCTIONS.md` |
| TODO012 | `TODO_012.md` | — |

## CTX monolithique

Les modes 1 à 11 sont : Read Aloud, Rapport, Urgence Opérationnelle, Terminator Behavior — HAL 9000, Création d'Images/Vidéos, Création Musicale, Cool, Vocal, Bug Reporting, Conversation, Cybersecurity. La famille Conversation autonome est retirée. CTX27 renforce la couverture A2 obligatoire et le gate graphique (67 références PDF) ; CTX28 centralise les conventions bureautiques et les documents Markdown/TXT standalone (§28.5 et §28.6), CTX29 le TODO global, CTX30 les SPECS. SCRIPT434 garde les obligations techniques et les redondances compatibles ; CTX prévaut pour les conventions générales. CTX28.3.6–28.3.12 intègre la création DOCX native et la charte A2 commune ; prototypes PDF natif et DOCX validés.

L'externalisation des modes n'a pas résolu le problème d'application observé ; le passage au texte brut est motivé par les premiers résultats utilisateur, pas par une preuve de conformité systématique. Le plan CTX248 V2 demeure une référence historique inchangée ; la méthodologie V2 est généralisée dans la spécification de création et le plan CTX262 est conservé comme plan figé à exécuter sur CTX262, non comme plan CTX263.

## Documentation et structure

- `README.md` : baseline et usage ; `CHANGELOG.md` : historique cumulatif du dépôt.
- `.docs/` : README versionnés, CHANGELOG maîtres et documents locaux de release ; `.private/` : règles locales privées, ne jamais publier.
- `.old/` : archives locales à plat ; `.zip/`, `.exports/` : archives et exports locaux ; exclusions historiques inchangées.
- `TODO_012.md` : tâches ouvertes, structure SHORT / DETAILS ; versionnement autonome.
- `.gitignore` : préservé, `/.bug_reporting/` déjà exclu ; les fichiers déjà suivis ne sont pas désindexés automatiquement. Les fichiers racine contenant l'identité nécessitent une décision de publication séparée.

## Production Operator

Le dernier ZIP local fourni par l’utilisateur est le MASTER exclusif de production (0.8.8). Audit → spécifications → validation → GO explicite → production isolée → contrôles → ZIP complet. Le ZIP extérieur est extractible à la racine ; il contient `regles_contextualisation_CTX263_SCRIPT434_OP157_CI016.zip`, copie des mêmes fichiers sans auto-inclusion. Les deux archives excluent `.old/`, `.zip/`, `.git/`, `.exports/` ; aucune mutation GitHub. La réponse standard contient uniquement le lien FULL REPOSITORY, le bloc Zsh unique avec archivage et les éventuels NOK et limites. La procédure standard §54, nominalement validée sous Zsh sur OP151, fournit un bloc unique depuis `.zip/` pour décompresser, copier avec remplacement, archiver et nettoyer après succès. La méthode manuelle est disponible sur demande uniquement. Les anciens ZIP internes, y compris le nom générique hérité, sont archivés dans `.old/` ; les deux noms de ZIP excluent TODO. Un seul lien FULL REPOSITORY est livré par défaut. Le ZIP interne sert de source de maintenance pour un nouveau chat Operator ; l’activation des règles demeure une injection explicite en texte brut. OP157 contient le MODE TESTING PLAN V2 (§53), activé explicitement dans Operator pour le corpus désigné. Les validations fonctionnelles sont différées dans le TODO.

**Statut :** GO de production local ; validations fonctionnelles différées (TODO012). Ne pas confondre contrôle statique et preuve de comportement.
