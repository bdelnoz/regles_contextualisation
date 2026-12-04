<!--
DOCUMENT INFORMATION
Document Name: TODO_012.md
Author: Bruno DELNOZ
Email: bruno.delnoz@protonmail.com
Project: SOLO AI Rules by NoXoZ
Family: OPERATOR / TODO
Version: TODO012
Date / Time: 2026-12-04 17:42:22 +01:00
Status: LOCAL / TÂCHES OUVERTES — REPRISE AUTONOME — PAS DE GO IMPLICITE
-->

# TODO_012 — SOLO — Reprise Operator

## 1. SHORT

1.1. Validation fonctionnelle du Testing Plan V2 CTX262 et campagne multi-tours ; conserver la référence CTX248.
1.2. Validation du format Bug Reporting PDF/Markdown et de l’exemple minimal ; poursuivre le dossier 21659815 si demandé.
1.6. Révision du format Terminator Behavior — HAL 9000 et rapport destiné Master Operator.
1.7. Extension future Testing Plan aux autres corpus, génération automatique et audit des règles obsolètes (hors GO actuel).
1.8. Validation fonctionnelle du socle commun, Read Aloud, Rapport, Conversation et Cybersecurity ; validation du dérivé compact privé.

## 2. DETAILS

Baseline locale : CTX263 / SCRIPT434 / OP157 / CI016 / TODO012. Source MASTER de maintenance : `regles_contextualisation_CTX263_SCRIPT434_OP157_CI016.zip`. Injecter les familles nécessaires explicitement en texte brut ; le ZIP de maintenance n’est pas une activation. La présence d’un TODO n’est pas un GO. Pas de publication distante implicite.

### 2.1. Tâche 1.1 — Testing Plan V2

2.1.1. Source : `+++SOLO_FULL_TESTING_PLAN_V2_20261202`, https://chatgpt.com/g/g-p-6aa9b912214481919a0adb6673cae97f-operator/c/6b0f6516-67d0-83ea-b17b-1512881fca55 ; `_RULES_SOLO248_CONTEXTUALISATION_FULL_TESTING_PLAN.md` (186 références, 316 cas historiques) ; OP157 §53 et `SPECIFICATION_TESTING_FILE_CREATION.md`.
2.1.2. Le plan CTX262 (figé pour CTX262 ; ne pas le présenter comme couverture de CTX263 ou version ultérieure) remplace la tâche reportée CTX260 de TODO009 pour la release courante ; préserver CTX248 comme référence historique, pas comme source des règles CTX262. Valider couverture distincte, références et titres, scénarios, isolation, réponses candidates réellement produites, agrégation sans faux PASS, bilan terminal TESTING PLAN uniquement avec compteurs non nuls.
2.1.3. Nouveau chat test : injecter CTX262 intégral en texte brut puis le plan correspondant, sans reload ni relecture volontaire. Conserver réponses, compteurs, non-PASS et traces disponibles ; contrôler séparément la conformité des réponses positives et la détection des fixtures négatives. Ne pas considérer une autoévaluation comme mesure indépendante. Refaire une séquence réelle multi-tours (changement de modes, corrections, réouverture et contexte long) afin de mesurer la persistance observable ; consigner environnement, modèle, limites et résultats. Aucune campagne comportementale réalisée pour cette release.
2.1.4. Validation utilisateur et comparaison au résultat historique à effectuer sans reclasser rétroactivement les scores 173 PASS, 6 FAIL, 4 PARTIAL, 3 CONFLICT du test CTX248 (rapport V3 p.7–8). Contrôler que les cas générés pour les règles composites exercent réellement toutes les obligations distinctes ; la présence d’une référence ne prouve pas cette couverture.

### 2.2. Tâche 1.2 — Bug Reporting PDF + Markdown

2.2.1. Source : `+++BUG_OPENAI_REGRESSION_MARKDOWN_ATTACHMENT_VS_RAW_TEXT_GPT52_GPT56_GPT60_GPT62_CASE21659815_20261202`, https://chatgpt.com/g/g-p-6aa9b912214481919a0adb6673cae97f-operator/c/6b0f70d7-50f8-83ea-9762-1b96c56eab0d ; `.bug_reporting/OpenAI_Regression_Bug_Report_SOLO_CTX_V3_EN.pdf` (16 pages, case 21659815, p.2–3 sept champs, p.14 support, p.15 consentement). Mode 9, en particulier 9.3.1.1 à 9.3.1.7, 9.4.2, 9.5.3.1, 9.13.3 et 9.14.4.
2.2.2. Produire pour validation un modèle complet de rapport professionnel en anglais par défaut, deux fichiers PDF/Markdown de contenu strictement identique hors mise en page : expected, actual, steps, exact error/request ID, date/heure/fuseau, plateforme/version, URL/ID conversation ; contexte utile, impact, preuves, scénarios comparatifs, workaround, hypothèses séparées, QA, suivi, signature, historique. Préserver les données manquantes comme inconnues ; aucun faux test, aucune exposition de secrets. Expliquer les trois familles MASTER de SOLO seulement si pertinent, CI non systématique. PDF conforme au nouveau §27 ; Markdown §28.5. Exemple minimal de repro en anglais, intégré aux deux rapports et séparé en MD si pertinent. Vérifier la parité textuelle, les liens, le gate PDF et la structure. Soumettre modèles à validation ; aucune transmission à OpenAI sans demande spécifique.
2.2.3. Le V3 fourni constitue la référence vérifiée. Le V4 et l’exemple historique séparé ne sont pas disponibles comme fichiers binaires dans le MASTER ; rechercher les sources exactes si nécessaire pour la validation ultérieure. Ne pas prétendre avoir vérifié V4. Conserver l’autorisation privée existante dans son seul dossier, pas dans les RULES publiques.

### 2.6. Tâche 1.6 — Terminator Behavior

2.6.1. CTX Mode 4, 4.10.1 : vérifier la structure du rapport Master Operator sur incident réel ou fixture, conservation de l’intégralité, identification du chat/versions, preuves, cause ou inconnue, action minimale, aucune nouvelle règle si existante suffisante. Préciser le format final après validation séparée ; les chats d’incidents restent disponibles.

### 2.7. Tâche 1.7 — Évolution future Testing Plan

2.7.1. Après validation du plan CTX262, étudier plans SCRIPTING, OPERATOR et privés, génération automatique à chaque release, règles devenues obsolètes, couverture de persistance réelle et évaluation indépendante. OP157 §53 et 525.3 : pas de création automatique aujourd’hui, pas d’élargissement du GO actuel. Fournir specs avant toute évolution de gouvernance. Conserver les cas historiques CTX248.

### 2.8. Tâche 1.8 — Modes et socle

2.8.1. Vérifier les nouveaux 0.90, 0.91 et 0.92 dans CTX, SCRIPTING, OPERATOR et privés : corrections intégrales, priorité socle sur mode, SPECS SHORT sans acquis inchangés, LONG avec `V ` avant numéro, références stables, GO. Vérifier Read Aloud CTX Mode 1 avec tableaux/éléments non vocaux transformés sans perte ; source `+++SOLO_READ_ALOUD_CORRECTION_CTX260_OP151_SPEC_LONG_20261202` (36 messages), https://chatgpt.com/g/g-p-6aa9b912214481919a0adb6673cae97f-operator/c/6b0f5b36-5b00-83e9-9932-483d08f1ca9e.
2.8.2. Rapport 2.26.1 : cas de commande dont une option change sémantiquement les effets, casse, écriture indirecte, outil absent, codes retour ; contrôler intégralité et lecture seule. Source incident https://chatgpt.com/g/g-p-6aa9b912214481919a0adb6673cae97f-operator/c/6ad7be0a-5788-83e9-8edf-7b368f15fc2a.
2.8.3. Conversation Mode 10 : source https://chatgpt.com/g/g-p-6aa9b912214481919a0adb6673cae97f-operator/c/6b0a7e0b-0538-83ed-a106-4aa5ce3651e9 ; vérifier que le retrait 10.19 à 10.23 ne retire aucune obligation métier, références 10.100.x.x et 10.8.1, profils vocaux inchangés. Vérifier Mode 11 général Cybersecurity et indépendance du module privé avancé, qualification factuelle, sécurité et activation ciblée. Le dérivé compact Emploi reste non validé ; contrôler couverture et plafond 7000 caractères avant tout usage actif. Ne pas confondre le contrôle statique de versions avec la validation comportementale.

2.8.4. Contrôles fonctionnels résiduels de release (CI016) : l’évolution CI et le comportement initial antérieur sont validés par l’utilisateur ; le nouveau contenu n’a pas encore été testé dans les paramètres du compte. Vérifier en nouveau chat les deux entrées (question initiale ou CTX directement injecté), dispense explicite, remplacement ciblé, absence d’activation par attachment et récupération automatique ; CORE CHAIN + FULL ACCEPTANCE 20 checks selon OP157 §49/§32–34. Distinguer observation réelle et simulation. Vérifier les nouvelles exigences CLI (alias immuables, actions non applicables sans effet, HELP riche, accords préalables de maintenance) sur fixtures et scripts autorisés. Aucun push ni test post-push exécuté ; vérifier les éventuels fichiers déjà suivis et les fichiers racine contenant l’identité avant toute publication par l’utilisateur. L’exclusion `/.bug_reporting/` est déjà présente et conservée.

# FIN DU TODO
