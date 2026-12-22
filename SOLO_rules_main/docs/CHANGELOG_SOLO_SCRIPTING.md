<!--
DOCUMENT INFORMATION
Document Name: SOLO_rules_main/docs/CHANGELOG_SOLO_SCRIPTING.md
Author: Bruno DELNOZ
Email: bruno.delnoz@protonmail.com
Project: SOLO AI Rules by NoXoZ
Family: SCRIPTING
Version: SCRIPT501
Date / Time: 2026-12-09 16:01:55 +01:00
Status: CHANGELOG CUMULATIF LOCAL
-->

## Migration documentaire (version du corpus inchangée) — 2026-12-09 16:01:55 +01:00

Déplacement du composant et de sa documentation ; contenu du corpus et version inchangés. Baseline CTX268 / SCRIPT501 / OP163 / CI018 / TODO018.

## SCRIPT501 — 2026-12-09 15:36:46 +01:00

Bruno Delnoz — Documentation repo obligatoire : README, CHANGELOG, INSTALL, WHY, ARCHITECTURE ; quatre documents complémentaires sur accord, retrait des traductions systématiques et des documents abandonnés ; identité réelle et headers conservés ; SPECS conversationnelles et CLI inchangés. Baseline CTX268 / SCRIPT501 / OP162 / CI018 / TODO017. Documentation située sous `main_rules/docs/`.

### Intégration FULL REPOSITORY — 2026-12-09 02:59:43 +01:00

SCRIPT500 final après revue et GO explicite : seuil de lignes de code, exception navigateur, sept couples universels et STOP conditionnel ; rapport PDF exhaustif inclus dans .docs/ ; alias exact synchronisé, baseline CTX267 / SCRIPT500 / OP161 / CI018 / TODO016.


## SCRIPT500 — 2026-12-09 02:56:26 +01:00

- Source unique : SCRIPT434 du MASTER CTX267 / SCRIPT434 / OP160 / CI018 / TODO015. Saut direct de version, aucune version intermédiaire.
- Déduplication interne par fusions/renvois, sans externalisation ni nouveau mode. Restitution complète, ZIP, versionnement/changelog, help, options canoniques, simulation, secrets, automatisation CLI, non-régression, spécifications, injection et gates conservés.
- §§6.2/6.3.1/8.1/8.7/18/29/31.8 : consolidation de la livraison, périmètre et gates. §§7.4–7.5/10.7.1/12.3/17.2 : secrets, automatisation, sécurité et confidentialité. §§9.2.1/9.4–9.6/19.7/19.9 : versionnement et historiques. §§10.1/10.2.2/10.3/10.5/30.1/30.4–30.5/30.10 : CLI, help et simulation. §§8.2–8.3/19.1/19.4/28/31.12 : conservation et gates. §§2.2/16.1/23/24/30.9/31.9/32 : repo, preuves, distribution, injection, spécifications. Les règles d'or hors numéro d'injection et la convention §22 demeurent intactes.
- Correction du double §25 : cohérence de version devient §25B ; §19.16 corrigé vers §31.9A au lieu du §19.15 absent. §15.4/33 : renvois documentaires CTX267 et priorité Scripting déjà validée.
- Mesures réelles : 2324 → 2028 lignes ; 105055 → 98536 caractères ; 109105 → 102349 octets (-6.19 %) ; 174 → 175 identifiants de règles, aucun identifiant antérieur perdu. Tokens non mesurés (tokenizer absent).
- Matrice de correspondance exhaustive et détail des contrôles dans README_SOLO500_SCRIPTING.md. Contrôles statiques exécutés ; pas de test comportemental prétendu.
- Livraison ciblée des trois fichiers uniquement ; aucune autre famille, aucun alias, aucun ZIP, aucun dépôt distant modifié. Intégration et tests post-push différés.

- Seconde revue : 13 renforcements de formulations. GO explicite : §0.93 règle d’or de non-régression et seuil de lignes, exception extensions navigateur, contrat CLI universel à sept couples obligatoires et STOP conditionnel ; 27 ajustements de cohérence. Rapport PDF exhaustif dans .docs/.


### Synchronisation documentaire — 2026-12-09 01:30:32 +01:00

SCRIPT434 inchangé ; alias exact dans SOLOLAST/. Aucun nouveau numéro de corpus.

## SCRIPT434 — 2026-12-04 17:42:22 +01:00

§10.2–10.3 et §30 : huit options/alias immuables, non applicable sans effet, HELP riche et contrôle des remappages ; §19.6.1 : autorisation explicite préalable pour refactorisation, optimisation, restructuration ou suppression de code ; campagne extensions proposée, tests demandés obligatoires.

## SCRIPT433 — 2026-12-04 17:28:50 +01:00

SCRIPT433 : §22 convention complète commune à tous les chats ; ancienne convention concurrente remplacée par renvoi. Règles techniques inchangées.


## SCRIPT432 — 2026-12-04 15:10:43 +01:00
- Socle 0.0 GitHub en premier ; injection déplacée 0.8 (anciens renvois mis à jour) ; règles d’or 0.90–0.92 ; §32 aligné.
- Références normatives anciennes généricisées ; §15.4 renvoie à la couverture PDF obligatoire CTX27 ; DOCX et exigences techniques préservés.

## SCRIPT431 — 2026-12-02 16:30:32 +01:00
- §33.1 clarifié pour Markdown et TXT standalone ; §§13.5, 15.1 à 15.4 et règles techniques inchangées.

## SCRIPT430 — 2026-12-02 05:40:58 +01:00
1. Ajout 32 SPECS SHORT / détaillées et 33 conventions documentaires CTX prioritaires ; redondances permises.
2. Obligations techniques, DOCX et PDF antérieures maintenues ; aucun ajout des trois PDF techniques.


## SCRIPT429 — 2026-12-02 04:54:19 +01:00
- Suppression du mécanisme de lecture/activation historique (0.0A/B/C) ; 0.0, 23, 24, 25, 30.9 et 31.9/31.9A alignés sur injection explicite.
- SCRIPT428 du dernier ZIP est la source : aucune nouvelle annexe Scripting accessible. Règles métier, contrôle anti-régression et PDF/DOCX préservés.

## SCRIPT426 — 2026-10-13 02:38:47 +02:00

## SOLO428 — 2026-10-24 23:11:00 +02:00

- Ajout du contrôle début / fin / milieu sans relecture après EOF.
- Préservation des autres règles et de la famille Operator OP145.

- Validation positive clarifiée : 100 % du fichier effectivement lu jusqu’à EOF réel = `CHARGÉ`.
- Interdiction des faux négatifs fondés sur une prétendue validation sémantique.

## SOLO427 — 2026-10-24 22:08:44 +02:00

- Sections 6.3.1 et 8.1 : après proposition et GO, livraison immédiate du script complet en ZIP.
- Fonctions et comportement conservés ; versionnement selon choix utilisateur.

## SCRIPT425 — 2026-10-13
- Ajout de la validation bloquante 100 % / EOF et confirmation explicite de lecture complète.

# SCRIPT424 — 2026-10-13

- Correction des métadonnées internes de SCRIPT423 restées sur 422.
- Version canonique alignée sur SCRIPT424.
- Aucun retour au mécanisme RAW ; le chargement SHA reste inchangé.

# SCRIPT423 — 2026-10-13
- Activation/reload GitHub par SHA immuable.
- GitHub RAW interdit comme mécanisme actif.

# CHANGELOG MAÎTRE — SOLO Scripting

Historique cumulatif local de la famille SCRIPT. **Ordre : version la plus récente en premier.** Les détails et horodatages historiques ne sont ajoutés que lorsqu’une source disponible les permet.

## SOLO422 — 2026-10-13 00:42:43 +02:00

- SCRIPT421 → SCRIPT422.
- Correction des métadonnées internes qui indiquaient encore `Version actuelle : 420` et associaient à tort SOLO421 à la version 420.
- Correction du README Scripting qui indiquait encore `Version active : SCRIPT420`.
- Aucun changement fonctionnel métier ; correction d’une livraison défectueuse précédente.

## SOLO421 — 2026-10-13

- SCRIPT420 → SCRIPT421.
- Ajout de la règle 0.0 universelle de chargement intégral + anti-reload absolu ; GitHub READ ONLY devient 0.1.
- Renforcement du comportement après non-conformité : appliquer les règles déjà chargées, identifier la règle violée et la cause, proposer une correction anti-régression, sans reread automatique.


## SOLO420 — 2026-10-11 06:23:29 +02:00

- Synchronisation de la baseline avec CTX239 / OP131 / CI004.
- Maintien de la règle d’or GitHub READ ONLY STRICT en règle 0.
- Aucune modification du contenu métier de scripting de SOLO419.

## SOLO419

- Ajout de la règle d’or GitHub READ ONLY STRICT et retrait du périmètre Scripting des règles propres à la structure du repository SOLO.

## SOLO418

- Ajout de la numérotation obligatoire des résumés de demandes pour permettre les références par numéro.

## SOLO417 — 2026-09-15 21:54:22 (horodatage du fichier historique)

- Version de production issue de SCRIPT414 après consolidation conservatrice et déplacement de l’historique hors du RULES actif.

### Détails récupérés du changelog historique

Source de départ : SOLO414.

### Décisions validées intégrées

- SCRIPT415 et SCRIPT416 ne sont pas des versions de production et ne servent pas de base.
- `AGENTS.md` et `CLAUDE.md` ne gouvernent plus SOLO Scripting ; seule leur présence est préservée lorsqu’ils existent.
- Suppression du gate anti-régression basé automatiquement sur le nombre de lignes/octets ; remplacement par un gate de parité fonctionnelle et documentaire.
- Nouvelle règle de livraison : tout livrable contenant **un ou plusieurs fichiers** doit être fourni dans un ZIP.
- Les références contradictoires dans le Definition of Done, le pre-flight, SOLO412 et le scope de livraison SOLO414 ont été synchronisées avec ces décisions.

### Conservation

- Les sections techniques actives de SOLO414 sont conservées.
- Les gates CLI SOLO413 et anti-boucle SOLO414 restent présents.
- Aucun objectif de taille n’est imposé.
- Les tailles/lignes restent seulement des indicateurs d’audit.

### Audit de taille informatif

- SOLO414 : 2546 lignes / 109779 octets.
- SOLO417 : 2462 lignes / 105131 octets.
- Variation : -84 lignes / -4648 octets.

La diminution éventuelle n’est pas utilisée comme critère automatique de conformité.

## SOLO416

- Brouillon/release intermédiaire observé puis non retenu comme baseline finale.

## SOLO415

- Brouillon/release intermédiaire observé puis non retenu comme baseline finale.

## SOLO414

- GATE ANTI-BOUCLE, ANTI-PATCH RÉACTIF ET CONTRAT DE TÂCHE ACTIF.
- Cette section corrige un mode d’échec observé dans un chat de scripting durable : corrections locales successives, répétition de réponses devenues obsolètes, mélange de responsabilités entre actions métier, relecture inutile des règles déjà chargées et livraison d’une nouvelle version avant reconstruction complète de l’interface réelle.
- Elle ne remplace pas les sections 19, 29 et 30. Elle les rend opérationnelles lorsqu’une correction utilisateur révèle que la trajectoire de travail est devenue incohérente.
- Avant toute nouvelle modification après une correction utilisateur, l’assistant doit reconstruire un **contrat de tâche actif** à partir de la dernière instruction explicite pertinente de l’utilisateur.
- Ce contrat doit déterminer au minimum :

## SOLO413

- GATE BLOQUANT DE CONFORMITÉ CLI CANONIQUE.
- Cette section corrige l’ambiguïté entre la conservation d’une CLI existante et l’interface de contrôle canonique SOLO. Elle ne crée pas un standard CLI parallèle : elle clarifie la priorité et rend exécutables et bloquantes les exigences CLI déjà définies.
- Pour tout script CLI durable soumis à SOLO, les options de contrôle suivantes sont canoniques lorsqu’elles sont applicables :
- help       -h    afficher l’aide complète
- exec       -exe  autoriser l’exécution réelle d’une action métier

## SOLO412

- MANDATORY ZIP DELIVERY GATE.
- Cette règle formalise le contrôle final obligatoire de livraison défini par la section `6.2`.
- Avant toute réponse finale contenant des artefacts téléchargeables, l’assistant doit effectuer le gate suivant après toutes les modifications, corrections et validations :
- 1. compter les fichiers qui composent réellement la livraison finale ;
- 2. si le total est supérieur ou égal à `1`, vérifier qu’un ZIP final existe ;

## SOLO411

- MANDATORY PRE-FLIGHT COMPLIANCE GATE.
- Avant toute création, modification, remplacement, renommage, déplacement, packaging ou livraison d’un fichier dans un contexte soumis à SOLO Scripting, l’assistant doit effectuer un contrôle de conformité pré-flight explicite avec toutes les règles SOLO actuellement chargées et applicables.
- Ce contrôle est obligatoire avant toute écriture ou livraison. Il complète les gates et protections déjà définis dans SOLO, notamment les règles de conservation et non-régression fonctionnelle, de versionnement, de header/changelog, de packaging, de `.gitignore` et de livraison. Il ne crée pas de règle parallèle lorsque ces contrôles existent déjà : il les transforme en checklist d’exécution obligatoire avant action.

## SOLO410 — 2026-08-07 21:04:04 (horodatage du fichier historique)

- ACTIVATION AUTOMATIQUE DU MODE SCRIPTING REPO.
- Le mode `scripting repo` doit être activé automatiquement dès que les informations fournies démontrent qu’un dépôt, projet versionné, extension ou application existante est concerné, même sans demande explicite de ce mode.
- Les preuves suffisantes comprennent notamment :
- sortie de `ll`, `ll -R`, `tree`, `find` ou équivalent montrant une arborescence de projet ;
- présence ou mention de `.git/`, `.gitignore`, `AGENTS.md` ou `CLAUDE.md` ;

### Détails récupérés du changelog historique

<!--
Document : CHANGELOG_SOLO410_SCRIPTING.md
Author : Bruno DELNOZ
Email : bruno.delnoz@protonmail.com
Version : SOLO410
-->


- Preserved the complete SCRIPT409 workflow.
- Added automatic scripting-repo activation on repository evidence.
- Prohibited every modification, replacement or automatic repair of `AGENTS.md` and `CLAUDE.md`.
- Required before/after hash and symlink verification.
- Added the permanent additive `.gitignore` baseline.
- Required preservation of every existing ignore pattern.
- Required the current `.gitignore` to be requested when unavailable.

## SOLO408 — 2026-07-26 07:19:40 (horodatage du fichier historique)

- TITRAGE LISIBLE DES CHATS ACTIFS DE SCRIPTING ET DÉVELOPPEMENT.
- Le format canonique de titrage des chats actifs de scripting et développement remplace l’ancien format `000. +++...`.
- Un chat actif de scripting, développement, extension, debug, documentation technique ou travail de dépôt doit utiliser un titre lisible, court et triable.
- Le format recommandé est :
- 000. <type_lisible> +++<TYPE_TECH>_<PROJET_OU_SCOPE>_<VERSIONS_OU_CONTEXTE>_<YYYYMMDD>

- CHARGEMENT SOLOLAST, BYPASS ET ACTIVATION SCRIPTING CIBLÉE.
- Pour les demandes de scripting, les Custom Instructions ou consignes de démarrage peuvent charger automatiquement des fichiers SOLO génériques depuis GitHub.
- Le fichier générique public de cette famille est :
- _RULES_SOLOLAST_SCRIPTING.md
- Ce fichier doit être une copie de la dernière version active de la famille scripting.

### Détails récupérés du changelog historique

- Merge intelligent entre SCRIPT406 uploadé et SCRIPT407 généré dans ce chat.
- Base retenue : SCRIPT407, car elle contient SCRIPT406 plus les ajouts récents générés dans ce chat.
- Contrôle retenu : SCRIPT406 uploadé, pour vérifier la continuité locale/GitHub.
- Mise à jour du titrage des chats actifs de scripting : remplacement de `000. +++...` par `000. <type lisible> +++...`.
- Ajout de la règle SOLO scripting pour chargement `SOLOLAST`, bypass de démarrage et activation ciblée.
- Ajout du fichier `_RULES_SOLOLAST_SCRIPTING.md` comme copie exacte de `_RULES_SOLO408_SCRIPTING.md`.
- Maintien de la structure de livraison : RULES à la racine, docs sous `.docs/`, ZIP sous `.zip/`, `.gitignore` fourni.

## SOLO406 — 2026-06-30 05:53:56 (horodatage du fichier historique)

- TITRAGE DES CHATS ACTIFS DE SCRIPTING, DEV ET DEBUG.
- Quand un chat sert activement à du scripting, du développement, du debug, une extension browser, une interface UI, un workflow repo, une correction technique ou un projet de code en cours, l’assistant doit proposer un titre de chat actif selon la convention globale :
- 000. +++<TYPE>_<PROJET_OU_SCOPE>_<VERSIONS_OU_CONTEXTE>_<YYYYMMDD>
- Le préfixe obligatoire pour un chat actuellement utilisé est :
- 000. +++

### Détails récupérés du changelog historique

- Incrément de SOLO405 vers SOLO406.
- Ajout de la règle de titrage des chats actifs de scripting, développement, debug, extensions et workflows repo.
- Convention ajoutée : `000. +++`.
- Ajout d’exemples adaptés au scripting et aux extensions browser.
- Suppression du changelog embarqué du fichier RULES public.
- Remplacement des métadonnées personnelles par des placeholders publics.
- Conservation de la règle SOLO405 sur l’affichage visible des versions dans les widgets, extensions et interfaces UI.

## SOLO405 — 2026-06-04 22:43:32 (horodatage du fichier historique)

- VERSION VISIBLE DANS WIDGETS, EXTENSIONS ET INTERFACES.
- Quand l’assistant crée, corrige ou modifie un widget, une extension browser, une extension Brave, Chrome, Chromium, Firefox, WebExtension, userscript, popup, panneau flottant, interface embarquée ou interface visuelle équivalente, il doit prévoir un affichage visible de la version du code dans l’interface utilisateur.
- La version affichée doit être visible directement dans la zone principale de l’interface, idéalement dans la barre de titre, le header, le bandeau supérieur ou une zone stable équivalente.
- Objectif : permettre à l’utilisateur de vérifier immédiatement quelle version du widget, popup ou code UI est réellement chargée dans le navigateur.
- L’affichage de version doit être synchronisé avec la version déclarée dans le code ou les fichiers du projet.

### Détails récupérés du changelog historique

------------------------------------------------------------------------


### Added

- Added mandatory visible version display rule for widgets, browser extensions, WebExtensions, popups, floating panels, overlays and generated UI interfaces.
- Added requirement that the version be visible directly in the interface, preferably in the title bar, header, top band or stable equivalent UI area.
- Added synchronization requirement between displayed UI version, code constants, manifest version, README and changelog.
- Added explicit prohibition against hiding the version only in source code, console output, manifest, README or changelog.

### Modified

- Incremented scripting rules from SOLO404 to SOLO405.
- Updated README to document the new widget/browser extension visible-version rule.
- Applied versioned changelog filename convention: `CHANGELOG_SOLO405_SCRIPTING.md`.

### Removed

- Nothing removed.

<!--
Document : CHANGELOG_SOLO405_SCRIPTING.md
Author : Bruno DELNOZ
Email : bruno.delnoz@protonmail.com
Version : v1.1.0
-->

Dedicated append-only changelog for SOLO scripting rules, starting at SOLO300.

This file is separate from any repository-wide `CHANGELOG.md`.

------------------------------------------------------------------------


### Added

- Rule forbidding one-liner substitution in repo development mode.
- Requirement to provide a complete durable script file when the user asks for a versioned script, reusable tool, secondary script, report filter, extraction script, reusable automation, or repository feature.
- Explicit allowance for one-liners only when the user asks for a quick command, temporary test, one-off diagnostic, or `mode rapide`.
- Minimum compliant repo/development-mode deliverable requirements: complete script file, versioned header, append-only internal changelog, structured help, no-argument help behavior, applicable SOLO CLI options, clearly stated minimum validation, and no unintended destructive effect.
- Recovery rule requiring the assistant to acknowledge the violation, identify the violated SOLO rule, and deliver the corrected complete script file if it mistakenly provides a one-liner instead of a durable repo-mode file.

### Modified

- Incremented SOLO402 to SOLO403.
- Updated the canonical name, current version, document filename, metadata date/time, active SOLO changelog, and external scripting changelog.
- Updated the definition of done to include the one-liner substitution prohibition in repo/development mode.
- Corrected the active protected instruction-file scope to AGENTS.md, CLAUDE.md, and instruction symlinks explicitly linked to AGENTS.md or CLAUDE.md.

### Removed

- Removed the active erroneous protection scope for `JOIN.md` / `join.md` according to the user correction.
- No other SOLO402 functional rule removed.

------------------------------------------------------------------------


### Added

- Mandatory identification of the violated SOLO rule when the user reports and the assistant acknowledges a SOLO compliance error.
- Requirement to state the violated rule name, exact SOLO section number, expected behavior, and delivered behavior that violated the rule.
- Mandatory validation of no-argument behavior for every durable CLI script when real execution is possible.
- Requirement to test applicable forms such as `python3 ./script.py`, `./script.py`, or the language/shebang equivalent.
- Requirement that no-argument execution displays structured help, does not launch the main action, does not generate business files, and does not modify user files.
- Requirement that `No-argument help behavior: OK` may be written only when the test was actually executed and validated.

### Modified

- Incremented SOLO401 to SOLO402.
- Strengthened delivery validation for durable CLI scripts.
- Clarified that `--simulate`, default sources, default current folders, default destinations, or default values must not make no-argument execution behave like an implicit action.

### Removed

- Nothing removed.

------------------------------------------------------------------------


### Added

- `MVP.md` rule for new scripting projects, tools, applications, software suites, or technical repositories.
- Requirement to create or propose `MVP.md` when the user mentions MVP, first minimal version, first testable version, phase 1, or not doing everything at once.
- Requirement that `MVP.md` stay limited to the first useful minimal version, without mixing long-term ideas into the initial scope.
- Minimum `MVP.md` content: MVP objective, covered problem, included features, explicitly excluded features, expected inputs, expected outputs, technical constraints, acceptance criteria, known limits, and links with `WHY.md`, `ARCHITECTURE.md`, `ROADMAP.md`, and `SPECIFICATIONS.md`.
- Clarification that future ideas belong in `ROADMAP.md`, `IDEAS.md`, `ARCHITECTURE.md`, or global specifications.

### Modified

- Incremented SOLO400 to SOLO401.
- Updated the definition of done to include `MVP.md` when a project starts in MVP, phase 1, or testable-version mode.

### Removed

- Nothing removed.

------------------------------------------------------------------------


### Added

- Final SOLO400 rule integration after SOLO311 stabilization.
- Mandatory anti-regression gate before delivering any modified file, multi-file delivery, or ZIP.
- Required anti-regression checks for old/new bytes, old/new lines, preserved sections, examples, useful comments, validations, changelog entries, script CLI options, and user-validated behavior.
- Absolute prohibition against implicit condensation, including shorter, summarized, simplified, memory-rewritten, minimal-state reconstructed, or content-reducing refactors.
- Source-of-truth rule requiring modifications to start from the existing user-provided file or reference version, not from memory or a compact summary.
- ZIP and multi-file delivery rule requiring an anti-regression summary with OK/FAIL status per modified existing file.
- Rule requiring factual explanation when an important user rule is violated, including violated rule, affected file/behavior, cause, missing control, and corrective prevention.

### Modified

- Promoted SOLO311 to SOLO400 without functional reduction while integrating the final anti-regression gate additions.
- Replaced the generic stabilization-only SOLO400 changelog entry with a concrete rule-change entry.
- Updated canonical date/time while keeping the SOLO400 version fixed as requested by the user.
- Preserved the complete SOLO311 rule set, including the primary anti-regression rule.

### Removed

- No SOLO311 rule removed.
- Removed only the vague stabilization-only wording from the SOLO400 changelog entry and replaced it with the concrete final rule additions.

------------------------------------------------------------------------


### Added

- Primary anti-regression rule for all existing detailed files.
- Mandatory comparison gate before delivering a modified existing file when the previous/reference version is available.
- File-size and line-count checks before delivery.
- Preservation checks for changelog length, sections, examples, validations, functions, CLI options, useful comments, and user-validated behavior.
- ZIP anti-regression validation summary requirement for modified files in complete ZIP deliverables.
- Append-only rule for `SPECIFICATIONS.md`, `SPECIFICATIONS_FR.md`, `SPECIFICATIONS_GLOBAL.md`, and `SPECIFICATIONS_GLOBAL_FR.md` unless explicitly requested otherwise.
- Script-specific preservation rule covering functions, options, logs, validations, traps, comments, changelog, help, examples, safeguards, and validated behavior.
- Fallback behavior when no previous/reference version is available: state the limitation and avoid condensed global rewrites.

### Modified

- Strengthened the non-simplification and no-content-loss rules into a primary delivery gate.
- Clarified that normal version increments should preserve or increase useful content.
- Clarified that reduced output is valid only when the user explicitly requests reduction, simplification, summary, compression, cleanup, or removal.

### Removed

- Nothing removed.

------------------------------------------------------------------------


### Added

- Official Markdown document metadata header template with `DOCUMENT INFORMATION`, document name, author, email, version, date/time, project, and short description.
- Requirement that Markdown document metadata dates always include time.
- Official shell script header template with `PATH`, `SCRIPT NAME`, `AUTHOR`, `EMAIL`, `TARGET USAGE`, `VERSION`, `DATE`, and internal append-only changelog.
- Requirement that shell script header dates always include time.
- Recommended internal script changelog format using `ADDED`, `CHANGED`, `FIXED`, and `REMOVED`.
- Official terminal help template with separators, description, usage, actions, options, examples, and generated files.
- Rule that help must remain terminal-readable and must not multiply useless line breaks.

### Modified

- Replaced older loose references to user-validated scripts with explicit SOLO310 templates.
- Clarified that `create_repo.sh` and `syncgit.sh` are no longer formal references when they diverge from SOLO310 templates.
- Strengthened script header and help requirements with exact expected structures.

### Removed

- Formal reliance on `create_repo.sh` and `syncgit.sh` as reference templates for future SOLO script formatting.

------------------------------------------------------------------------


### Added

- Structured readable script header requirement.
- Mandatory header fields: path or script name, author, email, target usage, version, date, and append-only internal changelog.
- Help structure requirement for `--help` and no-argument execution.
- Minimum help content: script title, version, date, author, description, usage, main actions, options, examples, generated files, important behavior, and security notes when applicable.
- Recommended terminal-readable help sections inspired by user-validated reference scripts.

### Modified

- Strengthened existing script metadata rules by requiring readable structure, not only presence of fields.
- Strengthened help rules by requiring clear terminal organization and full content coverage.
- Reconfirmed that every real script modification requires version increment, date update, append-only internal changelog entry, and complete `--changelog` output.

### Removed

- Nothing removed.

------------------------------------------------------------------------


### Added

- Explicit immediate complete corrected-file delivery rule for every real script correction.
- Requirement that every modified script delivery increments internal version, updates internal date, and appends an internal changelog entry.
- Requirement that `--changelog` displays the complete script changelog with all previous versions preserved.
- Rule that `--changelog` must not display only an excerpt, partial header, or latest-version-only changelog.
- Rule that temporary suspension of Markdown documentation updates during script iteration does not suspend internal script changelog maintenance.

### Modified

- Strengthened script iteration rules: documentation may be deferred, but internal script metadata and changelog remain mandatory.

### Removed

- Nothing removed.


### Added

- Immediate corrected-file delivery rule: after every real script correction, the assistant must provide the complete corrected file as a download without waiting for the user to ask again.
- Mandatory version, date, and internal changelog increment for each real script correction.
- Bounded verification loop rule for asynchronous CLI tools after login, sync, resume, or server-side operations.
- Explicit handling of transient CLI states such as `login in`, `logging in`, `resuming`, `busy`, `syncing`, `pending`, `connecting`, or documented equivalents.
- Timeout behavior requiring the blocked step, last observed state, return code, and exact diagnostic/retry command when known.
- Traps for sensitive interactive scripts: `INT`, `TERM`, and `HUP` when supported by the language and environment.
- Terminal restoration, temporary-file cleanup, child-process cleanup when applicable, clean exit code, and non-secret diagnostic output after interruption or timeout.

### Modified

- Definition of done now includes asynchronous CLI verification loops and sensitive interactive-script traps.
- CLI automation rules now distinguish blocking stdin/here-doc tools from asynchronous CLI state transitions.

### Removed

- Nothing removed.

------------------------------------------------------------------------


### Added

- Short mandatory rule for tools driven through `stdin`, pipe, or here-doc.
- Requirement to explicitly send the tool’s expected exit command, such as `quit` or `exit`, when applicable.
- Requirement to wrap potentially blocking calls with `timeout`.
- Requirement to keep the blocked step and return code visible for diagnostics while never displaying secrets.

### Modified

- Consolidated the longer CLI blocking rules introduced in SOLO305 into a shorter enforceable rule.

### Removed

- Nothing removed.

------------------------------------------------------------------------


### Added

- Rules for scripts automating CLI tools through pipe, here-doc, redirected standard input, or stdin.
- Requirement to not assume a CLI exits by itself after the main command.
- Requirement to send the documented exit command when the CLI has one, such as `quit`, `exit`, `bye`, or equivalent.
- Requirement to use `timeout` or an equivalent bounded mechanism when a CLI may block or keep a session open.
- Requirement to expose the blocked step, logical action, return code, and timeout trigger.
- Requirement to avoid hiding blocking failures behind silent redirections or diagnostic-destroying `/dev/null` usage.
- Requirement to preserve useful diagnostics without exposing secrets.

### Modified

- Strengthened CLI automation diagnostics.

### Removed

- Nothing removed.

------------------------------------------------------------------------


### Added

- Non-systematic ZIP rule for scripting deliverables.
- One modified file must be delivered as one downloadable file, without ZIP.
- Two small simple files should be delivered separately unless the user explicitly asks for a ZIP.
- ZIP should be reserved for several files, a real directory tree, or an explicit ZIP request.
- Iteration mode rule: if the user says Markdown documentation will be handled later, deliver only the strictly modified files.
- Final documentation pass rule for `README.md`, `CHANGELOG.md`, `INSTALL.md`, `WHY.md`, and `SPECIFICATIONS*.md`.
- `.gitignore` handling rule: ask for the existing `.gitignore` or repo template before modifying it.
- Complete merged `.gitignore` rule, only when the user requests the change or provides the existing file.
- Stronger `./.secrets` runtime prompting rule.
- Masked input rule with asterisks when technically possible, fallback without terminal echo.

### Modified

- Documentation generation is no longer automatic at every debugging iteration when the user defers documentation.
- Deliverable selection now depends on the number and type of files changed.

### Removed

- Systematic ZIP generation for every scripting iteration.
- `gitignore_additions_*` files.

------------------------------------------------------------------------


### Added

- Stronger `./.secrets` rules.
- Generic reusable fields: `EMAIL`, `PASSWORD`, `AUTH_CODE`, `OTP`, `TOKEN`, `API_KEY`.
- `OTP` added explicitly alongside other sensitive fields.
- Rule forbidding unnecessary service-name prefixes for secret variable names.
- Rule allowing empty sensitive values in `./.secrets` to force runtime prompting.
- Runtime prompt requirement for empty sensitive values.
- No-terminal-echo rule for sensitive input when possible.
- Rule forbidding secrets in console output and logs.
- Rule forbidding invented CLI interactive modes.
- Requirement to use the real CLI syntax and wrap sensitive values through `./.secrets` plus runtime prompts when needed.
- `--simulate` must work alone without `--exec`.
- Error messages must show the exact command to execute when a correction or retry is expected.
- ZIP deliverables must not contain additional Markdown documentation, static validation reports, or explanatory project files unless explicitly requested.

### Modified

- Secret templates became generic and reusable by default.
- CLI wrapper rules became stricter around sensitive arguments.

### Removed

- Unnecessary service-prefixed secret fields when generic field names are sufficient.

------------------------------------------------------------------------


### Added

- Rule forbidding inclusion of `AGENTS.md`, `CLAUDE.md`, `JOIN.md`, `join.md`, or instruction symlinks in ZIPs, deliverables, or bundles unless explicitly requested.
- Rule forbidding spontaneous verification or management procedures for `AGENTS.md`, `CLAUDE.md`, `JOIN.md`, or `join.md`.
- Clarification that instruction-file presence and symlink state are not to be managed by the assistant.
- User ZIP workflow: user creates `./zip`, downloads the archive there, extracts via Thunar, then manually moves extracted files.
- Rule forbidding spontaneous `unzip`, `cp`, `mv`, `find`, `readlink`, or equivalent application procedures.
- Rule forbidding `gitignore_additions_*`.
- Static validation reports must not be included in ZIPs unless explicitly requested.
- Validations performed by the assistant must be stated in chat, not delivered as project files.

### Modified

- ZIP handling became informational and user-driven.
- `.gitignore` handling moved toward complete replacement files instead of partial additions.

### Removed

- Assistant-managed ZIP extraction/application procedures by default.
- Static validation report files in deliverables by default.

------------------------------------------------------------------------


### Added

- Strict `AGENTS.md` protection rule.
- Strict `CLAUDE.md` protection rule.
- `CLAUDE.md` treated as a symbolic link to `AGENTS.md`, never as an independent Markdown copy.
- Protection for `JOIN.md`, `join.md`, and equivalent instruction symlinks.
- Rule forbidding conversion of instruction symlinks into normal Markdown files.
- Rule forbidding dereferencing and overwriting instruction symlinks.
- ZIP delivery workflow description for LLM scripting.
- Clarification that the user generally creates `zip/`, downloads the archive, extracts it, and moves files manually.
- Clarification that the assistant must not create the `zip/` directory unless explicitly requested.

### Modified

- Strengthened instruction-file immutability.
- Confirmed Git workflow remains outside SOLO and under user control.

### Removed

- Assistant-side automatic management of `CLAUDE.md` symlink state unless explicitly requested.

------------------------------------------------------------------------


### Added

- Creation of SOLO300 as an LLM adaptation of the repository scripting logic aligned with `AGENTS.md`.
- Repo mode as the default scripting mode.
- Simple non-repo script mode as a rare explicit exception.
- LLM-adapted specification gate.
- Specification files: `SPECIFICATIONS_GLOBAL.md`, `SPECIFICATIONS_GLOBAL_FR.md`, `SPECIFICATIONS.md`, `SPECIFICATIONS_FR.md`.
- `AGENTS.md` protection.
- `CLAUDE.md` symlink concept where relevant.
- Explicit exclusion of Git workflow because the user handles Git.
- Root documentation files: `README.md`, `CHANGELOG.md`, `INSTALL.md`, `WHY.md`.

### Modified

- SOLO became an LLM scripting rule set aligned with `AGENTS.md` rather than a standalone competing repository master.
- `./results` became conditional: create it only when the script actually produces runtime result files.
- Persistent-memory absolute language was replaced with active-version-in-context language.
- SOLO absolute priority language was replaced with platform-compatible priority language.

### Removed

- Obsolete `./infos/*` documentation structure.
- Git workflow rules from SOLO, because the user manages Git.

## SOLO300

### Héritage –SOLO404

- Versions historiques observées dans les archives locales. Les détails complets de chaque release ne sont pas tous présents dans les sources actives disponibles ; ils ne sont pas inventés ici.
