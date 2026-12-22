<!--
DOCUMENT INFORMATION
Document Name: SOLO_rules_main/docs/README_SOLO501_SCRIPTING.md
Author: Bruno Delnoz
Email: bruno.delnoz@protonmail.com
Version: SOLO501
Date / Time: 2026-12-21 22:34:23 +01:00
Project: NoXoZ-SOLO-AI-Contextualization-Framework
Short description: Document de référence du composant
-->

# README — SCRIPTING — SOLO501

Baseline CTX268 / SCRIPT501 / OP166 / CI018 / TODO023 — 2026-12-21 22:34:23 +01:00.

- Version active : `SOLO_rules_main/_RULES_SOLO501_SCRIPTING.md`.
- Alias exact : `SOLOLAST/_RULES_SOLOLAST_SCRIPTING.md`.
- Changelog maître : `SOLO_rules_main/docs/CHANGELOG_SOLO_SCRIPTING.md`.
- Documentation repo obligatoire : README, CHANGELOG, INSTALL, WHY, ARCHITECTURE ; quatre documents complémentaires sur accord, retrait des traductions systématiques et des documents abandonnés ; identité réelle et headers conservés ; SPECS conversationnelles et CLI inchangés.

## Documentation antérieure conservée (historique)

<!--
DOCUMENT INFORMATION
Document Name: README_SOLO500_SCRIPTING.md
Author: Bruno DELNOZ
Email: bruno.delnoz@protonmail.com
Project: SOLO AI Rules by NoXoZ
Family: SCRIPTING
Version: 500
Date / Time: 2026-12-09 02:59:43 +01:00
Status: LOCAL / ACTIF — INTÉGRÉ AU FULL REPOSITORY
-->

# README — SOLO500 SCRIPTING

1. Corpus cible : `_RULES_SOLO500_SCRIPTING.md`. Alias prévu après intégration : `SOLOLAST/_RULES_SOLOLAST_SCRIPTING.md`, copie exacte du fichier versionné.
2. Source de vérité de la fusion : MASTER local CTX267 / SCRIPT434 / OP160 / CI018 / TODO015. SCRIPT500 est produit directement depuis SCRIPT434, sans versions intermédiaires ni activation automatique. La livraison ciblée initiale a été intégrée au FULL REPOSITORY à la demande de l’utilisateur.
3. Corpus unique autonome. Aucune externalisation ni nouveau mode. Lors de la livraison ciblée initiale, aucune autre famille, CI ou alias n’était modifié ; lors de l’intégration, seules les références de baseline Operator, les alias correspondants et la documentation sont synchronisés.
4. Les règles 32 et 33, règles techniques, PDF/DOCX, injection et non-régression restent présentes. Le §33 est aligné sur la priorité Scripting déjà validée dans CTX267 (voir §5 ci-dessous). Les trois PDF de documentation technique ne font pas partie de cette livraison.
5. Historique intégral : CHANGELOG maître sous `.docs/CHANGELOG_SOLO_SCRIPTING.md`. La release ciblée initiale ne comporte que RULES, README et CHANGELOG, livrés individuellement sur demande explicite ; elle ne constitue pas un FULL REPOSITORY ni un changement du standard ZIP du corpus.

## 1. Analyse des douze groupes proposés

1. **Livraison intégrale (§0.91, 6.3, 6.3.1, 8.1, 18, 31.8)** — Fusion par renvois §6.3–6.3.1 ; §0.91 intact, §31.8 conservé comme garde-fou après correction.
2. **ZIP (§6.2, 6.3.1, 18, 28, 29, 31.10)** — Définition §6.2, gate final §29 et périmètre §31.10 distincts ; ce dernier reste identique.
3. **Versionnement/changelog (§6.3.1, 9.2, 9.2.1, 9.4–9.6, 18, 19.7, 19.9)** — Consolidé en §9.4–9.6 ; header shell et format des entrées identiques ; §19.9 garde portée tous changelogs.
4. **Help (§10.1–10.2.4, 18, 30.5–30.6)** — Définition §10.2, template §10.2.1 et test réel §10.2.4 ; test sans argument distinct du gate global CLI, tous deux conservés.
5. **Options CLI (§10.3, 19.7, 30.1–30.2, 30.6, 30.10)** — Une liste normative §10.3 ; 8 couples inchangés ; §30.2 inchangé ; §30.6 conserve les 17 checks, ajustés sur le nouveau périmètre et --stop conditionnel.
6. **Simulation (§10.5, 12.3, 18, 30.4, 30.6, 30.10)** — §10.5 centralise le dry-run ; §30.4 conserve exactement une action métier multi-actions sauf spécification explicite. La forme mono-action seule ne dispense pas de choisir une action en multi-actions.
7. **Secrets (§7.1, 7.4–7.6, 10.7–10.9, 18)** — §7.4–7.5 consolidés ; §7.1 concerne le code, §7.6 les fichiers publics/dépôt : distincts, conservés. §10.9 conserve les signaux et nettoyage.
8. **Automatisation CLI (§10.7–10.8, 18)** — §10.7 complet inchangé et §10.7.1 rappel ; §10.8 inchangé (polling borné, états transitoires, diagnostic). Timeouts de processus et de convergence ne sont pas équivalents.
9. **Non-régression (§8.2–8.5, 19.1–19.4, 19.6.1, 19.7–19.8, 28, 31.6)** — Renvois §19 ; §19.3 et §19.6.1 renforcés sur décision explicite ; §19.8 (Markdown) et §31.6 (matrice structurelle) gardés distincts et identiques.
10. **Spécifications (§0.92, 5.1–5.8, 18, 19.6, 32)** — §0.92 et §5.1–5.8 intacts ; §19.6 intact ; §32 condensé sans retirer la distinction SHORT/LONG ou le GO.
11. **Injection (§0.8, 23, 24, 30.9, 31.9/31.9A)** — §0.8 seule modification du numéro ; renvois §24/30.9/31.9 ; diagnostic §31.9A entier ; chemin de distribution §23 actualisé.
12. **DONE et gates (§18, 19.3, 19.5, 28, 29, 30.6, 31.11)** — §18 et §28 checklist rationalisée ; conditions de complétude, parité, séquences et caractère bloquant maintenus. §19.3, §19.5, §30.6 et §31.11 harmonisés sur les nouvelles exigences explicites ; aucun gate retiré.

## 2. Analyse complémentaire exhaustive

Les sections entières ont été examinées, y compris les groupes hors prompt : mode repo/simple et preuves de dépôt, Git, one-liners, commentaires, sortie console, logs/results/purge, sudo, documentation projet/MVP, langue, conventions Markdown/TXT/DOCX/PDF, preuves, réseau, affichage de version UI et titrage inter-familles. Les répétitions entre règles métiers et contrôles bloquants ne sont pas supprimées lorsque leur rôle est distinct.

Les deux modèles de métadonnées Markdown de §13.5 et §15.1 restent inchangés : le contexte repo et le standalone ne sont pas identiques. Aucun header obligatoire, template, fichier documentaire, exemple utile ou condition n'est sciemment retiré. Le titrage §22 et le socle §0.0/0.90–0.92 restent octet pour octet identiques.

## 3. Mesures réelles

| Indicateur | SCRIPT434 | SCRIPT500 | Variation |
|---|---:|---:|---:|
| Lignes | 2 324 | 2 028 | -12.74 % |
| Caractères Unicode | 105 055 | 98 536 | -6.21 % |
| Octets UTF-8 | 109 105 | 102 349 | -6.19 % |
| Mots séparés par des espaces (indicatif  pas des tokens) | 15 276 | 14 100 | -7.70 % |
| Identifiants de règles et sous-règles | 174 | 175 | +0.57 % |

Méthode : lignes physiques (splitlines), points de code Unicode, octets UTF-8, mots (split par espaces) et identifiants structurés. Pour ces derniers : 164 titres source, 165 cible de sections/règles numérotés hors blocs de code + 10 sous-règles numérotées explicites inline (0.92, 32, 33) ; listes de vérification et exemples exclus. 167 titres Markdown source et 168 cible hors blocs de code en incluant les trois titres non numérotés. La fusion conserve tous les identifiants ; §25B distingue l'ancien second §25 et §0.93 est ajouté sur GO explicite.

Tokens : NON MESURÉS. Aucun tokenizer approprié (tiktoken, transformers/tokenizers, tables de vocabulaire locales) disponible dans l'environnement contrôlé. Pas d'estimation présentée comme une mesure. Les réductions de taille/longueur ne sont pas une preuve du gain exact en tokens.

## 4. Matrice de correspondance SCRIPT434 → SCRIPT500

Les entrées modifiées sont documentées ci-dessous ; les autres sections sont conservées exactement, sans renumérotation. La matrice établit la correspondance des prescriptions fusionnées, non un test comportemental d'un LLM.

| Source SCRIPT434 | Destination SCRIPT500 | Conservation / modification |
|---|---|---|
| Métadonnées / 0.8 | Métadonnées / 0.8 | Version active et horodatage actualisés ; historique conservé. |
| 2.2 | 2.1–2.3 | Fusion du principe repo par défaut ; rappel facultatif conservé. |
| 6.3.1 | 6.2–6.3 / 9.4–9.6 / 31.8 | Livraison immédiate, version/date/historique, ZIP mono-fichier et GO conservés par renvois explicites. |
| 8.1 | 6.3–6.3.1 / 19.7 | Restitution intégrale centralisée, portée création/amélioration et obligation de préservation maintenues. |
| 8.2 | 19.1–19.2 / 19.7 | Anti-condensation et inventaire des protections conservés. |
| 8.3 | 19.3 / 19.6.1 / 19.7 | Conserve l’avertissement préalable et la liste des suppressions interdites. |
| 9.2.1 | 9.2 / 9.5 | Lisibilité et interdiction de réécrire les anciennes entrées conservées. |
| 9.4 | 9.4–9.5 | Version initiale et synchronisation des trois champs conservées. |
| 9.5 | 9.4–9.6 | Consolidation du changelog interne, y compris réécriture et catégories. |
| 9.6 | 9.5–9.6 | Option obligatoire, intégralité, rendu et exception de suspension documentaire conservés. |
| 10.1 | 10.2 / 10.2.4 | Renvoi vers la définition et son contrôle ; déclencheur intact. |
| 10.2.2 | 10.2–10.2.1 | Critères visuels conservés, contenu centralisé. |
| 10.3 | 10.3 / 30.1–30.8 | Une définition canonique unique, sens de --exec/--simulate, périmètre stop/purge et non-applicabilité préservés. |
| 10.5 | 10.5 / 12.3 / 30.4 | Réconcilie la simulation autonome et le sélecteur multi-actions selon §30.4 ; aucun effet sensible autorisé. |
| 7.4 | 7.4–7.5 | Champs, exceptions, modèle et valeurs vides préservés. |
| 7.5 | 7.4–7.5 / 10.7–10.9 | Consolide l’interdiction d’exposition et prompt runtime, masquage, fallback et syntaxe CLI vérifiée. |
| 10.7.1 | 10.7 / 7.5 | Règle courte conservée sans réitération détaillée. |
| 12.3 | 12.3 / 10.5 | Conserve la journalisation/visibilité et le blocage simulation. |
| 16.1 | 6.5 | Interdiction de fausse validation centralisée. |
| 17.2 | 7.7 / 17.2 | Préserve l’interdiction d’usage de services externes et les finalités spécifiques. |
| 18 | 18 / 5–13 / 16 / 19 / 28–32 | Checklist DONE conservée par groupes avec conditions et renvois explicites ; ne remplace aucun gate. |
| 19.4 | 19.1–19.4 / 19.6.1 | Méthodes de modification et absence de croissance obligatoire conservées. |
| 19.7 | 8.2–8.5 / 9.4–9.6 / 10.3 / 19.1–19.6.1 / 30 | Inventaire complet des protections scripts conservé, canon CLI et versionnement centralisés. |
| 19.9 | 5.7 / 9.5 / 13.4 / 19.9 | Conserve la règle globale, la position des entrées et cohérence externe/interne. |
| 19.16 | 19.16 / 31.9A | Référence morte §19.15 remplacée par la section existante traitant explicitement du diagnostic ; aucune prescription supprimée. |
| 29 | 6.2 / 28 / 29 | Gate indépendant et séquence de six contrôles, priorité historique et anti-contournement préservés. |
| 30.1 | 10.3 / 30.1–30.2 / 30.7 | Table CLI doublonnée retirée, définition centrale §10.3 ; collisions, exemples et procédure d’autorisation intacts. |
| 30.4 | 10.5 / 30.4 | Renvoi au dry-run, aucune permission réelle exigée. |
| 30.5 | 10.1–10.2.4 | Help par défaut centralisé. |
| 30.9 | 0.8 / 23 / 30.9 | Maintient application concrète, idempotence et anti-relecture. |
| 30.10 | 10.3 / 30.1–30.6 | Synthèse raccourcie, contrat et gate conservés. |
| 31.8 | 6.3–6.3.1 / 28–31 | Conserve le garde-fou anti-boucle spécifique. |
| 31.9 | 0.8 / 23 / 30.9 | Déclencheurs spécifiques et anti-reload conservés. |
| 24 | 0.8 / 23 / 24 | Alias normatif conservé et audits de révision explicités. |
| 25B | 25B | Distingue les deux §25 sans renuméroter le §25 mode repo. Ancien second §25 → §25B. |
| 15.4 | 15.4 / 33 | Actualise le renvoi historique CTX27 sans déplacer une règle Scripting ; couverture A2 et mentions visibles restent obligatoires. |
| 33.1 | 33.1 | Renvois CTX après externalisation déjà validée de CTX, sans externalisation de Scripting. |
| 33.2 | 33.2 | Corrige contradiction héritée selon décision utilisateur déjà validée lors de CTX267 ; pas d’arbitrage silencieux. |
| 6.2 | 6.2 / 6.2.1 / 13.3 / 29 / 31.10 | Définition packaging et périmètre maintenus ; séquence exécutable et contrôles finaux centralisés au §29. |
| 8.7 | 8.7 / 6.3 / 9 / 10 / 16 / 30 | Minimum repo conservé par renvoi à chaque prescription canonique ; cas d’application et exception one-liners intacts. |
| 19.1 | 19.1–19.2 | Périmètre universel et priorité conservés, détail des interdictions en §19.2. |
| 31.12 | 31.1–31.11 | Synthèse du gate anti-boucle sans suppression des procédures ni obligations. |
| 32 | 0.92 / 5.4 / 32 | Renvois socle et gate specs ; conserve typologie, contraintes et GO. |
| 28 | 28 / 6–9 / 13 / 19 / 29–31 | Checklist pre-flight obligatoire rationalisée par renvois ; périmètre, timing avant action, cinq étapes, anti-mémoire, .gitignore additif et rejet de validation antérieure conservés. |
| 23 | 23 | Chemin réel de distribution CTX267 confirmé dans le MASTER ; seule la référence textuelle est corrigée, aucun alias n’est créé ou modifié. |
| 0.93 | 0.93 | NOUVEAU — règle d’or : parité et seuil de lignes par fichier de code ; exception extensions navigateur et réduction explicitement demandée, sans remplissage artificiel. |
| 9.6 | 9.6 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 10.1 | 10.1 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 10.2 | 10.2 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 10.2.4 | 10.2.4 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 10.3 | 10.3 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 18 | 18 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 19.3 | 19.3 | ÉVOLUTION — test fonctionnel et seuil bloquant de lignes ; réduction autorisée documentée. |
| 19.4 | 19.4 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 19.5 | 19.5 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 19.6.1 | 19.6.1 | ÉVOLUTION — exception de lignes pour extensions navigateur, autorisations et non-régression conservées. |
| 19.7 | 19.7 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 30.1 | 30.1 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 30.3 | 30.3 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 30.6 | 30.6 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 30.8 | 30.8 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 30.10 | 30.10 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 19.1 | 19.1 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 28 | 28 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |
| 31.11 | 31.11 | ÉVOLUTION EXPLICITE — harmonisation avec l’universalité du contrat CLI et exception --stop/-st, ou seuil de lignes §0.93 selon le périmètre. |

Sections inchangées octet pour octet (114) : 0.0, 0.90, 0.91, 0.92, Règles de contextualisation Scripting, 1, 1.1, 1.2, 1.3, 2, 2.1, 2.3, 2.4, 4, 4.1, 4.2, 5, 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 5.8, 6, 6.1, 6.2.1, 6.3, 6.4, 6.5, 7, 7.1, 7.2, 7.3, 7.6, 7.7, 8, 8.4, 8.5, 8.6, 9, 9.1, 9.2, 9.2.2, 9.3, 9.7, 10, 10.2.1, 10.2.3, 10.4, 10.6, 10.7, 10.8, 10.9, 11, 11.1, 11.2, 11.3, 11.4, 11.5, 12, 12.1, 12.2, 13, 13.1, 13.1.1, 13.2, 13.3, 13.4, 13.5, 13.6, 13.7, 13.8, 14, 14.1, 14.1.1, 14.2, 14.3, 14.4, 15, 15.1, 15.2, 15.3, 16, 16.2, 16.3, 16.4, 17, 17.1, 17.3, 19, 19.2, 19.6, 19.8, 19.10, VERSION VISIBLE DANS WIDGETS, EXTENSIONS ET INTERFACES, 405.1, TITRAGE DES CHATS ACTIFS DE SCRIPTING, DEV ET DEBUG, 22, 25, 30, 30.2, 30.7, 31, 31.1, 31.2, 31.3, 31.4, 31.5, 31.6, 31.7, 31.9A, 31.10.

## 5. Incohérences et décisions de conservation

5.1. Le second §25 (métadonnées historiques SCRIPT423) devient §25B. Le premier §25 (activation repo) conserve son numéro. Aucune prescription n'est retirée.

5.2. §19.16 renvoyait à §19.15 absent de SCRIPT434. Renvoi à §31.9A, qui traite effectivement du diagnostic factuel ; aucune reconstitution imaginaire de 19.15.

5.3. Les références CTX §27, 28.5 et 28.6 sont historiques depuis CTX267, qui les a externalisées dans les modes documentaires 001 et 005. Le §15.4 garde l'obligation de couverture A2 et l'identification ; §33 conserve toutes les obligations Scripting historiques. Aucun chargement de mode n'est déclenché par un renvoi.

5.4. L'ancien §33.2 disait que CTX primait sur Scripting. CTX267 §0.8–0.9 applique la décision explicite antérieure de l'utilisateur : lorsque Scripting est actif, ses règles documentaires applicables priment en cas de divergence. Le conflit est corrigé conformément à cette décision, sans altérer CTX ou les modes. Les obligations compatibles restent applicables.

5.5. Le §10.5 autorisait `--simulate` seul pour un script supportant la simulation. §30.4 exige une sélection métier dans un script multi-actions. La formulation consolidée distingue mono-action et multi-actions sans affaiblir §30.4.

5.6. Les obligations GitHub read-only, le ZIP obligatoire, les conditions d'autorisation de maintenance du code et les gates restent inchangés dans leur périmètre. La livraison présente est une exception explicitement demandée pour ces trois fichiers uniquement, pas une modification normative du ZIP.

## 6. Contrôles de non-régression

6.1. Source et alias SCRIPT434 du MASTER identiques ; README et CHANGELOG source extraits du même MASTER.

6.2. Contrôle structurel réel : 174 identifiants préexistants préservés (avec le mapping §25 → §25B), 175 après ajout de §0.93, tous titres conservés ; 114 blocs de sections strictement identiques, 53 blocs modifiés et examinés (métadonnées hors titres en sus). Toutes les sections modifiées sont couvertes par la matrice.

6.3. Huit couples CLI immuables vérifiés par extraction des tables ; 17 contrôles du §30.6, 10 contrôles du §31.11, 6 contrôles §29, 5 étapes de résolution §28. Les matrices §31.4 et §31.6 et la protection §19.6.1 sont inchangées.

6.4. Contrôle des blocs de code : 36 blocs conservés à l'identique ; les deux listes CLI normatives redondantes sont remplacées par une seule liste conservant exactement les huit couples. Les templates, exemples et formats non redondants sont préservés.

6.5. Contrôle de destination des renvois internes introduits/modifiés, exceptions externes CTX identifiées ; référence morte §19.15 supprimée au profit du diagnostic réel. Le contrôle historique des quatre fichiers de spécifications et du GO reste intact.

6.6. Contrôles statiques et comparaison textuelle effectués ; aucune exécution de scripts métier ou campagne comportementale dans un autre chat n'a été effectuée. La parité sémantique est une revue conservatrice, non une preuve formelle d'identité du comportement d'un LLM. Tests d'intégration et post-push différés par le périmètre explicite de cette livraison.

6.7. SHA-256 du corpus source : `39d6c70a6ac07afd57b0446401d0683cc7203c0e57fc928e5eebc083f2b4ac9b`.

6.8. SHA-256 du corpus cible : `5ee3db80dde861c0632d4ef444ef6ed7a26619c8955ba30e0c1543ec3d01df66`.

## 7. Informations historiques conservées du README SCRIPT434

La baseline documentée précédemment était CTX266 / SCRIPT434 / OP159 / CI018 / TODO014. SCRIPT434 : §10.2–10.3 et §30 : huit options/alias immuables, non applicable sans effet, HELP riche ; §19.6.1 : accord préalable de maintenance et tests extensions adaptés. §32 SPECS SHORT / DETAILS et §33 conventions CTX prioritaires (ancienne formulation), redondances autorisées. Les trois PDF de documentation technique n'étaient pas intégrés dans cette release.

## 8. Seconde revue conservatrice et décisions explicites

Les 13 renforcements suivants restaurent les formulations de SCRIPT434.

1. §6.2 : `aucun téléchargement individuel ne le remplace` → `ne jamais imposer plusieurs téléchargements séparés ; aucun téléchargement individuel ne le remplace`.
2. §6.2 : `Pour chaque changement après création, recréer et inspecter réellement le ZIP` → `Créer le ZIP après toutes les corrections et validations ; pour chaque changement après création, recréer et inspecter réellement le ZIP`.
3. §8.7 : `un script ou une fonctionnalité durable par un one-liner` → `une demande de script ou de fonctionnalité par un one-liner`.
4. §10.3 : `autoriser l’exécution réelle de l’action métier principale` → `autoriser l’exécution réelle d’une action métier`.
5. §10.3 : `installer les prérequis manquants si applicable` → `installer les prérequis manquants lorsque l’installation automatisée est applicable`.
6. §10.3 : `purger uniquement les artefacts runtime du script, si applicable` → `purger uniquement les artefacts runtime gérés par le script, si applicable`.
7. §17.2 : `Appliquer §7.7. Ne pas utiliser ni suggérer de service externe pour analyser, enrichir, corriger ou valider le contenu du dépôt sans demande explicite de l’utilisateur.` → `Ne pas suggérer d’envoyer le contenu du dépôt vers des services externes. Ne pas utiliser de service externe pour analyser, enrichir, corriger ou valider le contenu du dépôt sauf demande explicite de l’utilisateur (§7.7).`.
8. §18 : `documentation repo vérifiée/synchronisée` → `README.md, CHANGELOG.md, INSTALL.md, WHY.md et SPECIFICATIONS concernés vérifiés et mis à jour si nécessaire`.
9. §18 : `pour valeurs sensibles vides (§7.1–7.6)` → `pour valeurs principales ou sensibles vides (§7.1–7.6)`.
10. §28 : `pre-flight explicite des règles chargées et applicables` → `pre-flight explicite de toutes les règles SOLO actuellement chargées et applicables`.
11. §28 : `conservation intégrale, aucune suppression` → `conservation intégrale des fonctionnalités, comportements, commentaires, validations, logs, aide, exemples, options CLI, historiques, changelogs et contenus existants ; aucune suppression`.
12. §31.8 : `ou promesse de travail ultérieur` → `ou description de ce qu’il faudrait faire plus tard`.
13. §32.4 : `Attendre le GO explicite si requis (§5.4)` → `Attendre le GO explicite avant toute implémentation si requis (§5.4)`.

Décisions nouvelles explicitement validées : périmètre universel des sept couples CLI obligatoires, STOP conditionnel, seuil de lignes de code non décroissant hors exception navigateur ou autorisation explicite. Les 27 ajustements textuels sont détaillés dans le rapport PDF et le diff. Aucun autre retrait de fonctionnalité autorisé.

## 9. Intégration FULL REPOSITORY — 2026-12-09 02:59:43 +01:00

Baseline locale livrée : CTX267 / SCRIPT500 / OP161 / CI018 / TODO016. SCRIPT500 final après seconde revue de 13 renforcements et 27 ajustements explicitement décidés ; alias synchronisé. Rapport PDF exhaustif dans `.docs/`. OP161 : métadonnées, références de baseline et §360 aligné sur le périmètre universel de Scripting §10.3. CTX267, CI018 et les quatorze modes inchangés. Les mentions de livraison ciblée, absence de ZIP ou intégration différée ci-dessus décrivent l’étape initiale historique ; elles ne s’appliquent pas au FULL REPOSITORY présent. Tests comportementaux non exécutés.
