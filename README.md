<!--
DOCUMENT INFORMATION
Document Name: README.md
Author: Bruno DELNOZ
Email: bruno.delnoz@protonmail.com
Project: SOLO AI Rules by NoXoZ
Family: REPOSITORY
Version: CTX260 / SCRIPT430 / OP153 / CI015
Date / Time: 2026-12-02 09:53:53 +01:00
Status: LOCAL / NON PUBLIABLE SANS CONTRÔLE
-->

# SOLO Rules — Système de règles contextualisées

> **Baseline locale active : CTX260 / SCRIPT430 / OP153 / CI015 / TODO007**  
> Livraison locale : 2026-12-02 09:53:53 +01:00

**ATTENTION — LOCAL UNIQUEMENT :** CTX260 et CI015 (versions et alias) contiennent l'identité professionnelle complète demandée pour l'usage local. Ne pas publier ces fichiers ni le FULL REPOSITORY sans accord distinct sur la diffusion ; `.gitignore` est conservé tel quel et n'exclut pas automatiquement les fichiers racine. GitHub demeure STRICTEMENT READ ONLY pour l'assistant et ses outils.

## Fonctionnement actuel

1. Copier les Custom Instructions CI015 dans les paramètres du compte : première réponse exclusivement consacrée à l’injection CTX, sauf dispense explicite ; trois URL RAW SOLOLAST pour l’utilisateur, aucune récupération automatique.
2. L'utilisateur choisit et injecte le texte intégral du référentiel souhaité dans le chat, de préférence via Ctrl + Shift + V. Les consultations externes sont réservées aux audits et vérifications techniques ; elles ne constituent pas une activation.
3. CTX260 est monolithique : les dix modes sont contextualisés avec CTX et activés seulement selon leurs déclencheurs propres. Aucun fichier MODE autonome ni routage externe n'est actif.
4. SCRIPT430 et OP153 sont injectés selon le besoin explicite. Confirmer la famille et la version effectivement injectées ; aucune procédure de restitution ni récupération automatique. Les annexes de maintenance ne constituent pas une activation.
5. Les alias SOLOLAST sont des copies exactes des versions actives. Les anciennes versions et la documentation des modes retirés sont archivées localement à plat dans `.old/` par l'utilisateur.

## Familles actives

| Famille | Versionnée | Alias actif |
|---|---|---|
| CTX260 | `_RULES_SOLO260_CONTEXTUALISATION.md` | `_RULES_SOLOLAST_CONTEXTUALISATION.md` |
| SCRIPT430 | `_RULES_SOLO430_SCRIPTING.md` | `_RULES_SOLOLAST_SCRIPTING.md` |
| OP153 | `_RULES_SOLO153_RULESOPERATOR.md` | `_RULES_SOLOLAST_RULESOPERATOR.md` |
| CI015 | `_CUSTINST_SOLO015_CUSTOM_INSTRUCTIONS.md` | `_CUSTINST_SOLOLAST_CUSTOM_INSTRUCTIONS.md` |
| TODO007 | `TODO_007.md` | — |

## CTX monolithique

Les modes 1 à 10 sont : Read Aloud, Rapport, Urgence Opérationnelle, Terminator HAL 9000, Création d'Images/Vidéos, Création Musicale, Cool, Vocal, Bug Reporting, Conversation. La famille Conversation autonome est retirée. CTX27 conserve les 63 exigences PDF ; CTX28 centralise les conventions bureautiques, CTX29 le TODO global, CTX30 les SPECS. SCRIPT430 garde les obligations techniques et les redondances compatibles ; CTX prévaut pour les conventions générales. Les trois PDF techniques ne sont pas intégrés dans cette release.

L'externalisation des modes n'a pas résolu le problème d'application observé ; le passage au texte brut est motivé par les premiers résultats utilisateur, pas par une preuve de conformité systématique. Le plan de test CTX248 et sa spécification sont conservés comme références historiques, pas comme plans CTX260 actifs.

## Documentation et structure

- `README.md` : baseline et usage ; `CHANGELOG.md` : historique cumulatif du dépôt.
- `.docs/` : README versionnés, CHANGELOG maîtres et documents locaux de release ; `.private/` : règles locales privées, ne jamais publier.
- `.old/` : archives locales à plat ; `.zip/`, `.exports/` : archives et exports locaux ; exclusions historiques inchangées.
- `TODO_007.md` : tâches ouvertes, structure SHORT / DETAILS ; versionnement autonome.
- `.gitignore` : préservé. Les fichiers racine contenant l'identité nécessitent une décision de publication séparée.

## Production Operator

Le dernier ZIP local fourni par l’utilisateur est le MASTER exclusif de production (0.0.8). Audit → spécifications → validation → GO explicite → production isolée → contrôles → ZIP complet. Le ZIP extérieur est extractible à la racine ; il contient `regles_contextualisation_CTX260_SCRIPT430_OP153_CI015.zip`, copie des mêmes fichiers sans auto-inclusion. Les deux archives excluent `.old/`, `.zip/`, `.git/`, `.exports/` ; aucune mutation GitHub. La réponse standard contient uniquement le lien FULL REPOSITORY, le bloc Zsh unique avec archivage et les éventuels NOK et limites. La procédure standard §54, nominalement validée sous Zsh sur OP151, fournit un bloc unique depuis `.zip/` pour décompresser, copier avec remplacement, archiver et nettoyer après succès. La méthode manuelle est disponible sur demande uniquement. Les anciens ZIP internes, y compris le nom générique hérité, sont archivés dans `.old/` ; les deux noms de ZIP excluent TODO. Un seul lien FULL REPOSITORY est livré par défaut. Le ZIP interne sert de source de maintenance pour un nouveau chat Operator ; l’activation des règles demeure une injection explicite en texte brut. OP153 contient le MODE TESTING PLAN générique (§53), activable sur demande pour toute famille et version.
