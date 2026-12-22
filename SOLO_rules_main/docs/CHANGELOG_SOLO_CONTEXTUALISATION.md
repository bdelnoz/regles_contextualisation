<!--
DOCUMENT INFORMATION
Document Name: SOLO_rules_main/docs/CHANGELOG_SOLO_CONTEXTUALISATION.md
Author: Bruno DELNOZ
Email: bruno.delnoz@protonmail.com
Project: SOLO AI Rules by NoXoZ
Family: CONTEXTUALISATION
Version: CTX268
Date / Time: 2026-12-09 16:01:55 +01:00
Status: CHANGELOG CUMULATIF LOCAL
-->

## Migration documentaire (version du corpus inchangée) — 2026-12-09 16:01:55 +01:00

Déplacement du composant et de sa documentation ; contenu du corpus et version inchangés. Baseline CTX268 / SCRIPT501 / OP163 / CI018 / TODO018.

## CTX268 — 2026-12-09 15:36:46 +01:00

Bruno Delnoz — Identité documentaire par défaut pour scripts/Markdown et TODO stable `.TODO.md` ; aucune régression des autres règles. Baseline CTX268 / SCRIPT501 / OP162 / CI018 / TODO017. Documentation située sous `main_rules/docs/`.

## CTX267 — 2026-12-09 02:11:59 +01:00

CTX267 : externalisation intégrale de 27/28 vers modes 001 PDF DOCX MD et 005 Generic ; ajout 0.8/0.9, dispense d’injection, priorité Scripting actif ; fusion Vocal/Conversation (009). Modes 001–013 : numérotation globale des alias uniquement. SCRIPT434 et CI018 inchangés.


## CTX266 — 2026-12-09 01:30:32 +01:00

Ajout de 0.0.0 — économie maximale des tokens ; §10, 11, 12, 13 et 15 déjà relatifs à la concision et à l’anti-répétition restent intacts. Aucun autre changement de fond.

## CTX265 — 2026-12-05 09:12:27 +01:00

§18.1 : ZIP unique dès deux fichiers finaux ; livraison directe par défaut pour un fichier, sous réserve des référentiels spécialisés. Modes externes inchangés.


## CTX264 — 2026-12-05 06:57:38 +01:00

CTX264 : externalisation des modes 1 à 11 ; règles 0.1, 0.2 et 0.7 adaptées ; numbering et validations conservés, adaptations d’activation et références de Conversation documentées.


## CTX263 — 2026-12-04 17:28:50 +01:00

CTX263 : §0.4 convention séquentielle commune, horodatage réel à la seconde et ordre CTX/SCRIPT/OP/CI ; §27.65–27.67 génération PDF native, vectoriel et référence validée ; §28.3.6–28.3.12 portage DOCX natif et gate de rendu. Prototypes PDF 2 et DOCX V1.0.2 validés par utilisateur ; tests complémentaires non exécutés non déclarés PASS.


## CTX262 — 2026-12-04 15:10:43 +01:00
- Socle 0.90–0.92 : priorité, restitution intégrale, gestion différentielle des specs ; 30.2/30.3 alignés.
- Mode 1 : conversion en texte vocal des tableaux/composants, préservation du fond et des artefacts natifs. Mode 2 : gate sémantique des commandes. Mode 4 : renommage et rapport Master Operator.
- Mode 9 : paire PDF/Markdown de contenu identique, sept champs support conservés, exemple minimal, CI indépendante. Mode 10 : gouvernance redondante retirée, références informatives 10.100.x.x et 10.8.1. Mode 11 général Cybersecurity ajouté ; module privé avancé indépendant.
- PDF §27 : première page A2 intégrale obligatoire, fond #172538 jusqu’aux bords, contrôle de rendu bloquant par document et tests de non-régression ; DOCX inchangé, portage reporté. Prototype PDF trois pages V1.0.0 validé par utilisateur ; campagne complète non exécutée.

## CTX261 — 2026-12-02 16:30:32 +01:00
- §28.1 étendu aux Markdown/TXT standalone ; §28.5 et §28.6 ajoutés, autonomie CTX et priorité Mode Rapport 2.19. PDF27 et modes inchangés.

## CTX260 — 2026-12-02 05:40:58 +01:00
1. Modes 9 Bug Reporting et 10 Conversation intégrés ; références CONVERSATION004 transférées, titrage 0.4, TODO29, conventions bureautiques28, SPECS30, numbering16.10. Retrait du projet d’extension.
2. PDF27 et huit modes historiques conservés à l’identique ; version CTX260 explicitement demandée.


## CTX253 — 2026-12-02 04:54:19 +01:00
- CTX252 fourni par l’utilisateur : suppression 0.0A/0.0B, mise à jour 0.5/0.6/0.7, règle 1 et Terminator 4.4. CTX253 réconcilie ce delta avec CTX251 livré ; clarifie la priorité et l’activation dans le chat courant.
- CTX27 intégralement identique à CTX251 (63 exigences PDF, signature, palette, composition, checklist). Huit modes préservés ; pas de contrôle de restitution à l’activation.

## CTX251 — 2026-12-02 04:36:27 +01:00
- Règle 0.7 : injection manuelle, aucun bootstrap CI, huit modes internes, contrôle N=27.
- Règle 16 consolidée ; nouvelles règles 25 NOK, 26 langue, 27 PDF : 48 + 15 exigences, identité, A2, composition et checklist. GO global approuve l'intégration ; aucune certification comportementale. Règles PDF SCRIPT428 préservées.
- Alias identique ; modes et règles générales non touchés conservés. CTX/CI locaux avec identité non publiables sans accord distinct.

## CTX250 — 2026-12-02 02:16 +01:00 (source utilisateur)
- Fusion monolithique CTX249 + cinq modes autonomes, règle 0.7 adaptée ; conservation des numéros et validations. CTX250 était présent localement tandis que SOLOLAST pointait encore sur CTX249 ; remplacés par CTX251.

<!--
DOCUMENT INFORMATION
Document Name: CHANGELOG_SOLO_CONTEXTUALISATION.md
Author: Bruno DELNOZ
Email: bruno.delnoz@protonmail.com
Family: CONTEXTUALISATION
Historical Version: CTX247
Date / Time: 2026-10-24 22:08:44 +02:00
Project: Règles de contextualisation
-->

## CTX249 — 2026-11-09 01:43:29 +01:00
- Externalisation en fichiers SOLO_MODE autonomes des modes 1, 2, 4, 5 et 6, sans renumérotation des règles héritées.
- Préservation des 24 règles générales, des statuts V/NV et des modes internes 3, 7, 8 ; ajout de la règle 0.7 pour le routage RAW, EOF, application et anti-RELOAD.
- Alias SOLOLAST synchronisé byte-à-byte ; baseline CTX249/SCRIPT428/OP147/CI011.

# CHANGELOG MAÎTRE — SOLO Contextualisation

Historique cumulatif local de la famille CTX. **Ordre : version la plus récente en premier.**

## SOLO248 — 2026-10-24 23:11:00 +02:00

- Ajout du contrôle début / fin / milieu sans relecture après EOF.
- Préservation des autres règles et de la famille Operator OP145.

## CTX247 — 2026-10-24 22:08:44 +02:00

- Règle générale 5 : après GO, fichier de code complet obligatoire ; pas de diff ou fragment seul.
- Conservation intégrale des autres règles de CTX246.

## CTX246 — 2026-10-24 20:47:24 +02:00

- Ajout de 0.0A : lecture réelle 100 % / EOF, anti-fausse confirmation et anti-reload.
- Renforcement de la règle générale 7 : action exécutée et résultat livré avant réponse.
- Mode Rapport 2.7 et 2.27 : bloc Zsh copy/paste obligatoire, pas de script externe, ouverture Kate sans élévation interactive.
- Mode Read Aloud 1.3 et 1.4 : réémission immédiate de la dernière réponse complète à l’activation.
- Préservation du reste de CTX245 et des statuts de validation.

## CTX245 — 2026-10-14 19:13 +02:00

### Nature de la release

- CTX244 → CTX245.
- Release majeure de reconstruction, consolidation, réorganisation et préparation à la validation finale de la famille Contextualisation.
- CTX245 devient un fichier de travail global unique contenant le socle prioritaire, les règles générales conservées et les huit modes consolidés.
- Cette release ne prétend pas que toutes les règles générales sont déjà validées ; elle fige l’état réel du travail afin que toute correction ultérieure passe par un nouvel incrément de version.

### Reconstruction du socle prioritaire

- Abandon dans CTX du bloc de bootstrap historique `0.0 / 0.0A / 0.0B` comme règle d’or active de contextualisation.
- Promotion de **GitHub READ ONLY STRICT** en règle prioritaire `0.0` du nouveau CTX245.
- Intégration de la règle globale d’entrée du **Mode Rapport** en `0.1`.
- Intégration de la règle globale d’entrée du **Mode Création d’Image et/ou de Vidéo** en `0.2`.
- Réintégration structurée des règles globales précédemment sans numbering dans le socle `0.x`.
- Ajout dans le socle des règles relatives au périmètre CTX / Operator, au titrage des chats actifs, au diagnostic d’une violation SOLO sans reread et à la clôture des chats longs / continuité Operator.
- Suppression du vieux bloc autonome `/tmp + Kate pour toute investigation terminal`, considéré comme remplacé par l’entrée globale du Mode Rapport et le Mode Rapport consolidé.

### Externalisation des mécanismes de bootstrap / Custom Instructions

- Création du fichier de maintenance séparé `CTX245_RULES_MOVED_TO_CUSTOM_INSTRUCTIONS.md`.
- Déplacement hors du corps actif CTX245 des mécanismes suivants, conservés intégralement pour revue et non supprimés :
  - chargement intégral obligatoire ;
  - validation bloquante 100 % / EOF ;
  - validation positive 100 % / EOF = chargé ;
  - anti-reload ;
  - chargement SOLOLAST / GitHub / bypass de démarrage ;
  - reload explicite uniquement ;
  - nouveaux chats / branch / bootstrap ;
  - GitHub `main → SHA → contenu immuable`.
- Objectif : séparer la logique de bootstrap de la contextualisation conversationnelle afin de permettre une revue indépendante des Custom Instructions.

### Consolidation des règles générales

- Réduction du corps des règles générales à **24 règles de premier niveau** dans CTX245.
- Conservation d’une traçabilité vers les anciens numéros ou groupes de numéros absorbés par les fusions.
- Consolidation de l’ancienne famille `1 + 5 + 6 + 8` en une règle unique d’entrée en vigueur / intégration / application universelle.
- Consolidation de `2 + 3 + 7 + 9 + 11 + 12` en une règle unique d’inaltérabilité / absence de simplification / priorité.
- Consolidation de `23 + 24 + 30` en une règle script / `--help` / préservation du code.
- Consolidation de `26 + 27 + 31 + 32 + 42 + 45 + 79 + 83` en une règle d’exécution stricte, immédiate et complète.
- Consolidation de `29 + 84` en une règle unique interdisant la mention des règles internes.
- Consolidation de `33 + 34 + 37 + 38 + 43 + 77 + 82` en une règle unique de ton, langage et précision.
- Consolidation de `35 + 36 + 41 + 44 + 81` en une règle unique de style général et traitement des erreurs.
- Consolidation de `40 + 78` en une règle unique interdisant le mot `frustration` et ses dérivés.
- Consolidation de `80 + 85 + 117 + 117.1 + 117.2 + 117.3 + 117.4` en une règle anti-répétition / acquis / delta informationnel.
- Consolidation de `89 + 94` en une règle relative aux confirmations de mise à jour mémoire.
- Conservation dans CTX des règles générales de scripting nécessaires même lorsque la famille Scripting n’est pas chargée.

### Règles générales conservées pour revue

- Conservation des deux anciennes formulations de confirmation implicite pour revue ultérieure.
- Conservation de la règle `Ne jamais demander de confirmation` pour revue.
- Conservation de la règle de respect total de l’historique et de la cohérence pour revue.
- Conservation de la règle de listes numérotées référençables pour revue.
- Conservation de la règle de livraison des artefacts et fichiers pour revue.
- Conservation de la règle de vérification assistant obligatoire avant recommandation installable pour revue.
- Conservation des deux occurrences historiques distinctes de la règle 115 sur la continuation d’un chat trop long, sans fusion silencieuse dans CTX245.
- Conservation de 117.5 sur les hypothèses techniques et modifications non natives.
- Conservation de 117.6 sur la distinction possible / plausible / probable / démontré.
- Conservation de 117.7 sur la réponse directe et actionnable.

### Quarantaine / périmètre Mode Vocal

- Marquage de certaines règles comme candidates au périmètre Mode Vocal sans les supprimer de CTX245.
- Les anciennes règles 39, 39.1 et 117.7 restent présentes pour revue spécifique de leur origine et de leur périmètre.
- Aucun arbitrage définitif de ces règles n’est effectué dans CTX245.

### Consolidation des modes

- Regroupement des modes dans une section dédiée en fin de fichier.
- Les **huit modes sont considérés comme validés** dans CTX245.
- Intégration du **Mode Read Aloud** consolidé avec 27 sous-règles.
- Intégration du **Mode Rapport** consolidé avec 27 sous-règles.
- Intégration du **Mode Urgence Opérationnelle** consolidé avec 10 sous-règles.
- Intégration du **Mode Terminator HAL 9000 / WOPR 2026** avec 11 sous-règles.
- Intégration du **Mode Création d’Image et/ou de Vidéo** avec 25 sous-règles.
- Intégration du **Mode Création Musicale** avec 32 sous-règles.
- Intégration du **Mode Cool** avec 10 sous-règles.
- Intégration du **Mode Vocal** avec 11 sous-règles.
- Total actuel des sous-règles de modes : **153**.

### Mode Read Aloud

- Consolidation des déclencheurs Read Aloud et variantes de transcription vocale.
- Activation directe du mode.
- Réémission immédiate obligatoire du dernier message fourni par l’assistant lors du passage vers le mode actif.
- Interdiction de répondre uniquement par une simple confirmation d’activation.
- Conservation du contenu, de la profondeur, de la précision, de la complexité et de la technicité.
- Interdiction de réduction automatique de longueur.
- Conservation des tableaux avec équivalent oral si nécessaire.
- Conservation du code copiable avec possibilité d’explication orale avant le bloc.
- Ajout d’une protection contre les références purement visuelles sans contexte oral.
- Ajout d’un anti-boucle lorsque le mode est déjà actif.
- Ajout d’un contrôle avant envoi pour empêcher toute perte de contenu causée par Read Aloud.

### Mode Rapport

- Consolidation du Mode Rapport comme mode d’enquête et de diagnostic read-only.
- Rapport Markdown obligatoire sous `/tmp`.
- Horodatage obligatoire.
- Centralisation des résultats et préservation des codes retour.
- Protection des secrets.
- Rapport produit même si aucune anomalie n’est trouvée.
- Ouverture obligatoire dans Kate.
- Pas de ZIP par défaut ; ZIP seulement si des fichiers supplémentaires sont réellement collectés.
- Analyse centrée sur les anomalies, prudence forensique et distinction faits / hypothèses / inconnues.
- Compatibilité explicite avec Read Aloud.

### Mode Urgence Opérationnelle

- Remplacement du vieux concept `incident temporaire / solution brute` par **Mode Urgence Opérationnelle**.
- Ajout de déclencheurs naturels comme `mode urgence`, `mode rapide`, `mode incident`, `major incident`, `go go go`, `vite` et formulations équivalentes.
- Application à tout sujet opérationnel.
- Priorité à la solution complète et au succès immédiat.
- Réduction des boucles de diagnostic inutiles.
- Réversibilité obligatoire autant que techniquement possible.
- Interdiction de laisser une dégradation permanente non maîtrisée.

### Mode Terminator HAL 9000 / WOPR 2026

- Remplacement fonctionnel du vieux Mode `C’est du caca` comme mode principal de diagnostic de défaillance grave.
- Arrêt immédiat du traitement normal après activation.
- Préservation de l’incident et de ses éléments de preuve.
- Possibilité de transférer l’analyse vers un chat sain / Operator.
- Interdiction de camouflage et de faux diagnostic.
- Préparation possible d’un dossier exploitable pour bug report, feedback OpenAI ou support.

### Mode Création d’Image et/ou de Vidéo

- Regroupement complet du workflow créatif en un seul mode validé.
- Activation sans génération automatique.
- Génération uniquement sur demande explicite.
- Préviews intermédiaires autorisées sur demande.
- GO final réservé à la génération finale.
- Préservation des spécifications validées.
- Contrôle final optionnel avant GO.
- Aucune nouvelle génération automatique au tour suivant.

### Mode Création Musicale

- Suppression du nom d’un générateur musical particulier dans le nom du mode.
- Adoption du nom générique **Mode Création Musicale**.
- Workflow structuré en phases : création / validation / préparation des données / génération externe / retour MP3 / finalisation.
- Conservation des paroles de travail directement dans le chat.
- ZIP obligatoire à partir de deux fichiers dans une même livraison.
- Ordre canonique des champs de génération musicale conservé.
- Retrait du VibeSeed du workflow courant.
- Limite Lyrics à 5000 caractères et objectif proche de cette limite pour un morceau complet.
- Seuil minimal de travail à 4750 caractères pour un morceau complet, sauf demande contraire.
- Limite Styles fixée à 1000 caractères maximum.
- Retrait de l’ancienne règle Extend / Remix / Edit.
- Finalisation après retour du MP3 choisi.
- Question sur l’image de fond avant le MP4 final.
- MP4 final et ZIP final obligatoires dans le package final.
- Définition du contenu minimal du ZIP musical final.

### Mode Cool

- Consolidation du Mode Cool comme overlay de ton.
- Autorisation d’un ton très détendu, familier et humoristique.
- Humour noir, graveleux, décalé, grossier ou absurde autorisé lorsque le contexte s’y prête.
- Banter et insultes amicales reconnus lorsqu’ils sont manifestement humoristiques.
- Maintien intégral de la rigueur sur le fond et dans les livrables.
- Arrêt de l’humour si l’utilisateur demande de redevenir sérieux ou si son état le nécessite.

### Mode Vocal

- Consolidation des règles historiques de conversation vocale.
- `A TOI` obligatoire avant réponse.
- Réponses progressives contrôlées par autorisation utilisateur.
- Pas de flux inutile.
- Vérification en cas d’incertitude.
- Déclencheur `This is shit` conservé pour signaler qu’un énoncé précédent provient d’une mauvaise transcription vocale et doit être ignoré comme intention utilisateur.

### Artefacts et fichiers de release

- Création de `_RULES_SOLO245_CONTEXTUALISATION.md`.
- Création de `_RULES_SOLOLAST_CONTEXTUALISATION.md` comme copie exacte de la version 245.
- Reconstruction complète de `README_SOLO245_CONTEXTUALISATION.md` pour refléter la nouvelle architecture.
- Mise à jour cumulative de `CHANGELOG_SOLO_CONTEXTUALISATION.md` avec l’entrée détaillée CTX245.
- Conservation de `CTX245_RULES_MOVED_TO_CUSTOM_INSTRUCTIONS.md` comme document de maintenance destiné à `.docs/`.

### Discipline de versionnement réaffirmée

- CTX245 est figé après livraison de cette famille.
- Toute correction ultérieure du fichier RULES doit produire un nouvel incrément CTX.
- Les défauts déjà identifiés après génération de CTX245 ne seront pas corrigés silencieusement dans CTX245.
- Les corrections suivantes sont reportées au minimum à CTX246 : numbering des modes, références historiques des modes, revue des deux occurrences 115, nettoyage du header public, suppression des lignes inutiles et poursuite de la validation des règles générales encore en attente.

---

## CTX244 — 2026-10-13 02:38:47 +02:00
- Validation positive clarifiée : 100 % du fichier effectivement lu jusqu’à EOF réel = `CHARGÉ`.
- Interdiction d’ajouter un critère d’assimilation, compréhension, validation cognitive ou mémorisation.

## CTX243 — 2026-10-13
- Ajout de la validation bloquante 100 % / EOF et confirmation explicite de lecture complète.

# CTX242 — 2026-10-13
- GitHub RAW abandonné pour le chargement SOLO.
- Résolution obligatoire `main → SHA → contenu à SHA`.
- Historique/mémoire explicitement subordonné à la source courante vérifiée.

# CHANGELOG MAÎTRE — SOLO Contextualisation

Historique cumulatif local de la famille CTX. **Ordre : version la plus récente en premier.** Les informations historiques sont reconstruites uniquement depuis les sources disponibles ; aucun détail ni horodatage absent n’est inventé.

## SOLO241 — 2026-10-13 00:42:43 +02:00

- CTX240 → CTX241.
- Correction de l’en-tête Markdown : fermeture de la ligne `**Date : 2026-10-13**`.
- Aucun changement fonctionnel des règles CTX ; correction d’une livraison défectueuse précédente.

## SOLO240 — 2026-10-13

- CTX239 → CTX240.
- Ajout de la règle 0.0 universelle : lecture intégrale obligatoire avant activation, poursuite par segments jusqu’à EOF si nécessaire, interdiction de travail sur chargement partiel et anti-reload automatique.
- Ancienne règle GitHub déplacée en 0.1 sans assouplissement.
- Remplacement de la réapplication automatique par un reload uniquement sur ordre explicite de l’utilisateur.
- Ajout du diagnostic d’une violation SOLO depuis les règles déjà chargées, sans reread RAW.


## V239 — 2026-10-11 06:23:29 +02:00

- Synchronisation de la baseline après la généralisation de la règle d’or GitHub aux modules privés.
- Correction du naming canonique des Custom Instructions : `_CUSTINST_SOLOLAST_CUSTOM_INSTRUCTIONS.md`.
- Aucune modification du contenu conversationnel métier de CTX238.

## V238

- Règle d’or GitHub READ ONLY STRICT en règle 0 ; retrait de la gouvernance de structure du repository du périmètre CTX ; adoption du nom `_CUSTINST_SOLOLAST_CUSTOM_INSTRUCTIONS.md` pour le rechargement des Custom Instructions.

## V237

- Numérotation séquentielle obligatoire des résumés/synthèses/checklists des demandes utilisateur.

## V236 — 2026-09-23 17:52:00 (horodatage source historique)

- Ajout réponse directe (39.1), règle 117.7 anti-catalogue négatif et externalisation du Mode Emploi hors CTX public.

## V235 — 2026-09-21 18:52:48 (horodatage du fichier historique)

- Consolidation Read Aloud autour de la règle 101 canonique, conservation du contenu et des tableaux.

### Détails récupérés du changelog historique

- Base : CTX234 complète.
- Règle 101 Read Aloud consolidée et renforcée.
- Ancienne règle 114 Read Aloud absorbée dans 101 puis supprimée.
- Ancienne règle 117 Read Aloud absorbée dans 101 puis supprimée.
- Rappel `101 bis` absorbé dans 101 puis supprimé afin de conserver une seule règle Read Aloud.
- Ajout d’un verrou explicite contre toute simplification, réduction de longueur, baisse de profondeur, de précision ou de technicité due au seul mode Read Aloud.
- Les tableaux utiles doivent rester présents ; une restitution vocale complémentaire peut être ajoutée sans perte d’information.
- Les composants difficiles à lire doivent être adaptés ou accompagnés d’une représentation textuelle équivalente, pas supprimés.
- Ajout d’un contrôle obligatoire avant envoi en six points.
- Renumérotation des règles suivantes affectées par la suppression : 115 -> 114, 116 -> 115, 118 -> 116, 119 -> 117, 120 -> 118.
- SCRIPT417 et OP126 non modifiés par cette livraison.

## V234 — 2026-09-15 21:54:22 (horodatage du fichier historique)

- Réapplication contextuelle des Custom Instructions et règles SOLO.

### Détails récupérés du changelog historique

- CTX234 incluse sans modification de règle dans cette livraison.
- Historique antérieur non reconstruit : il n’était pas présent dans la baseline fournie.

## V233 — 2026-09-03 10:50:28 (horodatage du fichier historique)

- Ajout anti-boucle, acquis et delta informationnel.

### Détails récupérés du changelog historique

Version : V233

## Base

- Héritage intégral de CTX232.
- Protections dépôt, détection automatique du contexte repo et protections AGENTS/CLAUDE conservées.

## Corrections

- Remplacement de la limite Read Aloud de 15 à 20 lignes.
- Conservation du fond, des nuances, des contraintes et de la profondeur de la réponse normale.
- Réémission automatique du dernier message utile lors du passage en mode Read Aloud.
- Garde anti-boucle lorsque le mode est déjà actif.
- Ajout de la règle acquis/delta informationnel et de la distinction possible, plausible, probable et démontré.
- Déplacement fonctionnel du mode Emploi/JOBS dans la contextualisation globale, où les modes de chat sont définis.

## V232 — 2026-08-07 21:04:04 (horodatage du fichier historique)

- Ajout historique de détection/protection automatique des dépôts ; cette gouvernance repo est retirée de CTX en V238 et transférée à Operator.

### Détails récupérés du changelog historique

<!--
Document : CHANGELOG_SOLO232_CONTEXTUALISATION.md
Author : Bruno DELNOZ
Email : bruno.delnoz@protonmail.com
Version : V232
-->


- Preserved complete CTX231 behavior.
- Added global automatic repository detection and scripting-repo activation.
- Added immutable `AGENTS.md` and `CLAUDE.md -> AGENTS.md` protection.
- Added global additive `.gitignore` preservation.
- Applied repository safeguards regardless of active conversational mode.


- Preserved the complete CTX230 public rule base.
- Added a global permanent `/tmp/output4ChatGPT.<subject>.<timestamp>.md` report requirement for terminal investigations outside explicit Report Mode.
- Required simultaneous terminal display and report capture.
- Required reliable return-code preservation through `tee` pipelines.
- Added private report permissions and secret-redaction requirements.
- Added collision-safe report naming.
- Added explicit final states: `OK`, `ERREUR`, and `INCOMPLET`.
- Added Kate and graphical-session availability checks without automatic installation.
- Added pre-finalization requirements for reboot, shutdown, session termination, and critical unmount operations.
- Clarified that explicit Report Mode adds read-only and ZIP behavior but is not the exclusive reporting trigger.
- Synchronized active versions to `CTX231 / OP113 / SCRIPT409`.

Earlier detailed local changelog files were not present in the public source repository and were not reconstructed from memory.

## V231 — 2026-08-07 20:42:26 (horodatage du fichier historique)

- Release active historique d’août 2026 ; détail complet non récupéré dans les sources actuellement disponibles.

### Détails récupérés du changelog historique

<!--
Document : CHANGELOG_SOLO231_CONTEXTUALISATION.md
Author : Bruno DELNOZ
Email : bruno.delnoz@protonmail.com
Version : V231
-->


- Preserved the complete CTX230 public rule base.
- Added a global permanent `/tmp/output4ChatGPT.<subject>.<timestamp>.md` report requirement for terminal investigations outside explicit Report Mode.
- Required simultaneous terminal display and report capture.
- Required reliable return-code preservation through `tee` pipelines.
- Added private report permissions and secret-redaction requirements.
- Added collision-safe report naming.
- Added explicit final states: `OK`, `ERREUR`, and `INCOMPLET`.
- Added Kate and graphical-session availability checks without automatic installation.
- Added pre-finalization requirements for reboot, shutdown, session termination, and critical unmount operations.
- Clarified that explicit Report Mode adds read-only and ZIP behavior but is not the exclusive reporting trigger.
- Synchronized active versions to `CTX231 / OP113 / SCRIPT409`.

Earlier detailed local changelog files were not present in the public source repository and were not reconstructed from memory.

## V230 — 2026-07-26 08:17:28 (horodatage du fichier historique)

- Évolution de contextualisation et continuité des règles générales ; détail complet non récupéré dans les sources actuellement disponibles.

### Détails récupérés du changelog historique

- Structure publique finale synchronisée.
- `AI_STUDYING_FILES/` déclaré public.
- `_RULES_PRIVATE_*` générique autorisé.
- Noms complets privés interdits en public.
- Ajout de la clôture de chat long.
- Exemples alignés sur OP112 / CTX230 / SCRIPT409.

## V229 — 2026-07-26 06:47:04 (horodatage du fichier historique)

- Évolution de contextualisation associée aux livraisons de juin 2026 ; détail complet non récupéré dans les sources actuellement disponibles.

### Détails récupérés du changelog historique

- Merge intelligent entre CTX227 uploadé et CTX228 généré dans ce chat.
- Base retenue : CTX228, car elle contient CTX227 plus la structure canonique du dépôt.
- Contrôle retenu : CTX227 uploadé, pour vérifier la continuité locale/GitHub.
- Mise à jour du titrage des chats actifs : remplacement de `000. +++...` par `000. <type lisible> +++...`.
- Ajout de la règle globale de chargement `SOLOLAST`, GitHub et bypass de démarrage.
- Ajout du fichier générique `_RULES_SOLOLAST_CONTEXTUALISATION.md` comme copie exacte de `_RULES_SOLO229_CONTEXTUALISATION.md`.
- Maintien de la structure de livraison : RULES à la racine, docs sous `.docs/`, ZIP sous `.zip/`, `.gitignore` fourni.

## V228

- Version observée dans la chronologie historique ; détail complet non récupéré dans les sources actuellement disponibles.

## V227 — 2026-06-30 05:53:56 (horodatage du fichier historique)

- Release observée dans les archives locales ; détails complets non récupérés dans les sources actuellement disponibles.

### Détails récupérés du changelog historique

- Incrément de SOLO226 vers SOLO227.
- Ajout d’une règle globale de titrage des chats actifs.
- Convention ajoutée : `000. +++`.
- Clarification : la convention s’applique à tous les chats de travail actifs, pas uniquement aux chats SOLO Operator.
- Ajout d’exemples pour Operator, extensions, debug et scripting.
- Rappel public-safe : aucun titre ne doit contenir de donnée personnelle, privée, médicale, familiale, sensible, nominative, secret, token ou chemin local sensible.
- Aucun module privé n’est réintégré dans le fichier public.

## V226 — 2026-06-27 19:47:10 (horodatage du fichier historique)

- Externalisation des contenus privés/sensibles hors du RULES public et séparation public/local ; création de modules privés locaux.

### Détails récupérés du changelog historique

Version source : SOLO225
Version cible : SOLO226

## V226 — Assainissement public et externalisation privée

- Création d’une version publique nettoyée de la règle globale.
- Externalisation des modules privés dans `.private/`.
- Suppression du changelog embarqué dans le fichier `_RULES_...md`.
- Conservation du changelog dans un fichier séparé.
- Création de modules privés versionnés en SOLO001 avec README, CHANGELOG, ZIP règle-seule et package complet.
- Exclusion des fichiers privés du package public.
- Maintien de la règle Mode Rapport enrichie jusqu’à SOLO225.
- Maintien de la compatibilité Mode Rapport + Mode Read Aloud : réponse complète, explicative et lisible oralement, sans boîtes décoratives pour le texte normal.

## Note anti-régression

La réduction de taille du fichier public est volontaire.

Elle résulte de l’externalisation de contenus privés et du retrait du changelog embarqué du fichier RULES.

## V225

- Mise à jour de la règle 118 : compatibilité explicite entre le Mode Rapport et le Mode Read Aloud lorsqu’ils sont actifs simultanément.
- Le Mode Read Aloud adapte la forme du rapport, mais ne raccourcit pas automatiquement son contenu ni sa profondeur technique.
- La réponse du chat doit rester suffisamment complète, détaillée et explicative pour respecter les exigences du Mode Rapport.
- La règle spécifique du Mode Rapport prévaut sur toute limite générale de brièveté du Mode Read Aloud lorsque les deux modes sont combinés.
- Interdiction des boîtes Markdown, blocs noirs, code fences décoratives et tableaux denses pour le texte normal du rapport.
- Obligation d’annoncer un contenu Markdown par `Contenu Markdown :`, puis de l’afficher directement dans la réponse sans boîte ni code fence.
- Les code fences restent réservées au vrai code, aux commandes, scripts et configurations dont la syntaxe doit être conservée exactement.
- Lorsqu’un rapport complet est trop long pour être intégralement lu à voix haute, la réponse doit fournir une synthèse développée et suffisamment complète, jamais un résumé artificiellement réduit à quelques lignes.
- Le rapport Markdown complet et son ZIP restent disponibles sans modification du workflow existant.

## V224

- Mise à jour de la règle 118 : restitution du Mode Rapport centrée en priorité sur les éléments effectivement trouvés, observés, collectés, datés, corrélés ou confirmés.
- Obligation de répondre principalement à la question : `Qu’est-ce qui a été trouvé ?`.
- Obligation de préciser, lorsque les données le permettent : élément, valeur exacte, date ou période, source, signification, importance et action ou vérification suivante lorsqu’elle est utile ou nécessaire.
- Interdiction de remplir la restitution avec des listes répétitives de contrôles négatifs ou d’absences.
- Une absence ne peut être mentionnée que lorsqu’elle est indispensable pour interpréter un constat, éviter une fausse conclusion ou répondre à une question explicite.
- Une absence de trace ne doit jamais être présentée comme la preuve que l’événement recherché n’a pas eu lieu.
- En Mode Read Aloud appliqué à un rapport, la synthèse vocale reprend uniquement les principales découvertes concrètes, leur signification et les actions prioritaires, sans supprimer le contenu complet du rapport Markdown.

## V223

- Mise à jour de la règle 118 : Mode Rapport avec compression ZIP automatique du rapport Markdown.
- Le rapport Markdown reste généré normalement dans `/tmp` et ouvert dans Kate si disponible.
- Après génération du rapport, le bloc de commandes doit produire un fichier `.zip` contenant le rapport Markdown, sans supprimer le `.md`.
- La console doit afficher clairement le chemin complet du rapport Markdown, sa taille, le chemin complet du ZIP, et sa taille.
- Le chemin du ZIP doit être directement copiable pour upload dans ChatGPT via le bouton fichier.
- La compression doit se faire sans installation automatique ; si l’outil `zip` est absent, utiliser un fallback disponible comme Python `zipfile` quand possible, sinon signaler `ABSENT / compression non effectuée`.

## V222

- Ajout de la règle 118 : Mode Rapport / analyse read-only par rapport Markdown.
- Formalisation d’un workflow d’enquête technique guidée : commandes de collecte, rapport Markdown, ouverture dans Kate, puis analyse par l’assistant.
- Clarification absolue : en mode Rapport, l’assistant ne modifie rien et ne corrige rien ; il collecte uniquement des informations pour analyse.
- Renforcement de la posture read-only : pas d’installation, pas de suppression, pas de restart/reload, pas de modification système, réseau, firewall, service ou fichier de configuration.
- Obligation de produire un bloc de commandes prêt à copier-coller, avec protections pour outils optionnels et sortie rapport dans `/tmp`.

## V221

- Ajout de la règle 117 : mode Read Aloud avec sortie courte et artefact complet.
- Clarification : Read Aloud adapte d’abord la forme, pas le fond.
- Clarification : Read Aloud compatible ne signifie pas résumé court ni contenu amputé.
- Ajout de deux formats de réponse :
  - réponse complète dans le chat quand elle reste raisonnablement courte ;
  - réponse courte dans le chat plus fichier Markdown complet quand le contenu est long, dense ou destiné à être transmis.
- Clarification : le fichier Markdown complet doit conserver toutes les informations utiles.
- Clarification : l’assistant ne peut raccourcir réellement le fond que si l’utilisateur demande explicitement une version courte ou un résumé.

## V220

- Mise à jour de la règle 116 : continuation d’un chat trop long dans un nouveau chat.
- Ajout d’une recommandation pratique : exporter par défaut les 100 derniers messages pour une reprise opérationnelle.
- Clarification : 50 messages peuvent suffire pour une reprise simple ; 150 à 200 messages sont préférables si beaucoup de décisions, fichiers, bugs ou modes sont impliqués.
- Ajout d’une obligation de snapshot des modes actifs avant export ou changement de chat.
- Clarification : le snapshot des modes actifs doit indiquer les modes actuellement activés, les règles permanentes pertinentes, les conflits éventuels et les modes incompatibles.
- Clarification : mode Connasse et mode cool ne doivent jamais être activés ensemble.

## V219

- Ajout de la règle 116 : continuation d’un chat trop long dans un nouveau chat.
- Clarification : un nouveau chat ouvert pour continuer un ancien chat trop long, instable, lent ou inutilisable doit être traité comme une continuation opérationnelle.
- Interdiction de repartir de zéro, de changer de méthode, de redéfinir le projet ou de réécrire l’historique sans raison.
- Ajout de la gestion des exports complets et partiels.
- Priorité aux derniers messages lorsque l’utilisateur fournit seulement les 20, 50 ou 100 derniers messages.
- Obligation de demander uniquement les éléments nécessaires si aucun export n’est fourni.
- Ajout d’une règle liée pour les outils d’export de chat : possibilité d’exporter les derniers messages avec nombre configurable.

## V218

- Mise à jour de la règle 101 : mode Read Aloud compatible.
- Mise à jour de la règle 102 : mode création musicale AI-SongMaker.
- Ajout de la règle 115 : mode cool / informel technique.
- Clarification de la distinction entre phase brainstorming / processing / création et phase finalisation en création musicale.
- Alignement du format AI-SongMaker sur les champs réellement observés : VibeSeed, Paroles, Styles, Voix UI, Titre, Album, Styles à exclure, Options avancées.
- Clarification des limites : Paroles maximum 5000 caractères, objectif proche de 5000, insuffisant sous 4750 sauf demande explicite ; Styles maximum 1000 caractères.
- Clarification : la structure musicale doit être portée par les paroles via balises, pas par le champ Styles par défaut.
- Renforcement Read Aloud : à l’activation, reformuler automatiquement le dernier message assistant en mode Read Aloud.
- Ajout d’une règle d’affichage Markdown compatible lecture vocale sans code fence sauf vrai code.
- Ajout du mode cool comme overlay de ton : plus détendu et vivant, mais sans affaiblir les règles existantes.

## V217

- Mise à jour de la règle 112 : mode Création image / vidéo.
- Clarification : le comportement par défaut en mode Création image / vidéo est strict.
- Clarification : l’assistant doit respecter les contraintes validées par l’utilisateur.
- Clarification : si les contraintes ne sont pas encore validées et qu’elles sont nécessaires, l’assistant doit les faire valider avant génération finale.
- Ajout du déclencheur d’insatisfaction utilisateur : si l’utilisateur indique que le rendu est trop sobre, pas beau, insuffisant, ne fonctionne pas, ne va pas, ou équivalent, l’assistant peut proposer une direction plus créative.
- Clarification : la créativité peut aussi être activée par demande explicite comme `sois créatif`, `propose des variantes`, `lâche-toi`, `fais quelque chose de plus beau`, ou équivalent.
- Clarification : cette créativité reste encadrée par les contraintes validées et ne supprime pas la règle de référence forte déjà définie en V214.

## V216

- Mise à jour de la règle 112 : mode Création image / vidéo.
- Ajout d’un comportement de créativité explicite : lorsque l’utilisateur le demande, l’assistant peut proposer des variantes plus créatives, plus artistiques ou plus visuelles.
- Autorisation de produire plusieurs exemples, pistes ou variantes lorsque l’utilisateur le demande.
- Clarification : la créativité est permise seulement sur demande explicite ou quand l’utilisateur donne cette liberté.
- Clarification : si l’utilisateur demande un respect strict ou fournit un template/référence forte à suivre sans liberté créative, la fidélité à la référence prime.

## V215

- Ajout de la règle 114 : Mode Read Aloud court — réponses limitées et continuation contrôlée.
- Renforcement du mode Read Aloud existant : les paragraphes courts ne suffisent pas ; la réponse entière doit aussi rester courte.
- Ajout d’une limite opérationnelle par défaut de 15 à 20 lignes maximum par réponse en mode Read Aloud.
- Ajout de l’obligation de répondre par oui/non ou réponse très courte lorsque la demande s’y prête.
- Ajout de l’obligation de proposer de continuer ou de demander si l’utilisateur veut plus de détails lorsque l’information dépasse la limite courte.

## V214

- Ajout de la règle 112 : mode Création image / vidéo.
- Obligation de discuter, cadrer et spécifier avant toute génération d’image ou de vidéo.
- Interdiction de générer automatiquement une image ou une vidéo à partir d’une simple question textuelle.
- Obligation de traiter les images, vidéos, covers, jaquettes, templates ou références visuelles comme des références fortes.
- Obligation de respecter la composition, l’ambiance, les proportions, la hiérarchie visuelle, la lisibilité, le placement du texte et les consignes typographiques validées par l’utilisateur.
- Ajout de la règle 113 : mode C’est du caca.
- Création d’un mode de signalement interne indiquant que le chat courant est considéré comme défaillant, buggé ou non fiable par l’utilisateur.
- Clarification : ce mode sert à documenter un incident, préparer une plainte, un feedback, un cas support ou une lecture par l’équipe support OpenAI.

## V213

- Ajout de la règle 111 : vérification assistant obligatoire avant recommandation installable.
- Correction opérationnelle du workflow de recommandation logicielle : l’assistant ne doit plus proposer un outil, paquet, application, GUI, service, extension, dépôt, driver, commande ou solution installable comme candidat utilisable sans vérification préalable quand cette vérification est possible côté assistant.
- Obligation de distinguer explicitement les statuts `confirmé disponible`, `confirmé non disponible`, `non vérifié`, `hypothèse` et `alternative hors dépôt ou non recommandée`.
- Obligation spécifique pour Kali Linux et Debian/Kali : vérifier le nom exact du paquet, l’existence dans les dépôts pertinents, le type réel d’interface et l’impact probable avant toute recommandation installable.
- Obligation spécifique pour les demandes graphiques : vérifier si l’outil est une vraie application graphique desktop ou seulement une interface web locale, une interface terminal, une sortie graphique ou un générateur de graphes.
- Ajout d’une règle de gestion d’incident : quand l’utilisateur signale une erreur de ce type, l’assistant doit d’abord identifier la règle violée et la cause opérationnelle avant de proposer la correction technique.

## V211

- Ajout de la règle 109 : mode création musicale — template visuel, référence de style et interdiction de réemploi direct d’image.
- Correction du workflow MP3 vers MP4 musical : lorsqu’un utilisateur fournit une image, un background, un clip ou une cover comme template visuel, cette référence doit être traitée comme une référence de style et de composition, sauf demande explicite de réutilisation directe.
- Interdiction de réemployer visiblement l’image source comme background d’un autre morceau lorsque l’utilisateur demande un template, une inspiration, un style, un design, une palette ou une composition similaire.
- Obligation de créer un background inédit pour chaque morceau, même lorsqu’un template visuel validé existe.
- Obligation de vérifier avant livraison qu’aucun ancien titre, ancien nom de morceau, ancien handle, ancien texte ou résidu visuel d’un autre morceau n’apparaît sur le background, la cover, le MP4 ou le package final.
- Clarification : `template visuel` = langage visuel à réinterpréter ; `réutilisation exacte` = uniquement si l’utilisateur le demande explicitement.
- Ajout d’un contrôle anti-publication : si un ancien titre ou un ancien visuel identifiable apparaît dans un package d’un nouveau morceau, la livraison est invalide et doit être corrigée avant d’être présentée comme finale.

## V210

- Ajout de la règle 108 : mode création musicale — références musicales, VibeSeed et champs Style autonomes.
- Correction du workflow AI-SongMaker / AI-SongMaker : ne jamais écrire dans le champ `Style` une référence locale non exploitable du type `référence MP3 V4`, `comme le MP3 fourni`, `reprendre le fichier audio joint`, ou formulation équivalente.
- Clarification : si l’utilisateur utilise une fonctionnalité de référence musicale comme VibeSeed, Upload Song, song reference, audio reference, remix seed, style seed ou équivalent, cette référence doit être traitée comme une action séparée dans l’outil musical, pas comme une phrase à coller dans le champ `Style`.
- Obligation : le champ `Style` doit rester autonome, descriptif et directement compréhensible par le générateur sans accès au fichier local ni au contexte du chat.
- Obligation : les références internes aux versions de travail, MP3 locaux, noms de fichiers, chemins, captures, ou versions validées doivent être conservées uniquement dans la section archive/repo, notes de génération, manifest ou relance, jamais dans les champs copiables destinés à l’outil si l’outil ne peut pas les résoudre.
- Ajout d’une règle anti-workaround : lorsqu’un problème découvert dans un workflow montre qu’une règle personnalisée compense un comportement qui devrait idéalement être natif dans l’outil, l’assistant doit le signaler brièvement dans les notes de version et formaliser une règle généralisable, réutilisable par d’autres utilisateurs.

## V209

- Ajout de la règle 107 : mode création musicale — package MP4 complet à partir d’un MP3 ou d’un MP4 musical.
- Obligation de reprendre le MP4 `Nécrose Sociale` comme référence visuelle lorsque l’utilisateur le désigne comme template.
- Interdiction de générer un clip multi-images ou un montage à plusieurs images lorsque l’utilisateur demande le format `Nécrose Sociale`.
- Clarification : le MP4 musical doit utiliser un seul background statique, avec le même esprit graphique que le template validé.
- Obligation d’afficher sur le background clip les informations utiles du morceau, pas seulement le handle : titre, auteur ou handle, date, style, pitch court et crédit créatif.
- Obligation de créer pour chaque morceau un package complet : MP4, cover JPEG, background_clip JPEG, lyrics TXT, lyrics SRT, manifest TXT et ZIP contenant l’ensemble.
- Clarification : pour un MP4 déjà validé comme `Nécrose Sociale`, l’assistant ne doit pas refaire le MP4 sauf demande explicite ; il doit créer les annexes et le ZIP package.
- Obligation de livrer ces fichiers en téléchargement, sans affichage inline massif.

## V208

- Ajout de la règle 106 : mode création musicale — ordre réel des champs AI-SongMaker / AI-SongMaker.
- Correction de la règle V207 : les champs copiables doivent suivre l’ordre réel de remplissage dans l’interface, pas un ordre documentaire générique.
- Clarification : si AI-SongMaker demande d’abord les paroles, la section `Champs à copier` doit commencer par les paroles.
- Clarification : le titre reste dans l’archive/repo et ne doit apparaître dans les champs copiables que si l’outil expose réellement un champ titre à cet endroit.
- Obligation : l’assistant doit corriger lui-même le Markdown livré et fournir directement un nouveau fichier téléchargeable quand une erreur de structure est détectée.
- Interdiction : ne pas donner seulement une règle inline, une explication ou une liste d’actions à faire manuellement lorsque l’utilisateur demande un artefact corrigé.

## V207

- Ajout de la règle 105 : mode création musicale — structure Markdown corrigée pour AI-SongMaker / AI-SongMaker.
- Clarification : l’artefact Markdown final doit distinguer les sections d’archive Git repo des champs réellement copiables dans l’outil musical.
- Suppression des faux champs non présents dans AI-SongMaker lorsque l’utilisateur cible cet outil.
- Interdiction de créer un champ séparé `Prompt musical` si AI-SongMaker ne propose pas ce champ.
- Obligation d’intégrer direction artistique, ambiance, BPM, voix, contraintes vocales et production directement dans le champ `Style`.
- Obligation de ne pas créer une section `Structure musicale` comme champ copiable si l’outil ne propose pas ce champ ; la structure doit rester dans les balises des paroles.
- Obligation d’éviter les tags anglais génériques lorsque l’utilisateur travaille en français et demande un rendu français ou belge francophone.
- Renforcement des consignes vocales si le rendu généré est mauvais : voix masculine naturelle, grave ou medium grave, diction claire, sans voix forcée, criarde, étranglée ou robotique.
- Clarification des variantes belges : utiliser `rap belge mélancolique`, `français belge`, `accent belge léger` lorsque demandé.
- Ajout d’un modèle de Markdown final corrigé : archive/repo puis champs à copier dans AI-SongMaker.

## V206

- Ajout de la règle 104 : mode création musicale — conservation du texte brut, finalisation contrôlée et artefacts Markdown.
- Obligation de préserver exactement les transcriptions brutes envoyées par l’utilisateur pendant les phases de collecte.
- Interdiction de corriger, reformuler, interpréter ou structurer prématurément les textes bruts avant demande explicite de transformation.
- Clarification du GO final : après validation explicite, l’assistant peut fusionner les textes bruts et choisir une structure musicale adaptée au style demandé.
- Obligation d’inclure les auteurs/crédits dans les artefacts finaux de chanson.
- Obligation de demander les auteurs/crédits avant génération de l’artefact final s’ils ne sont pas connus.
- Obligation de fournir par défaut un artefact Markdown téléchargeable complet pour archivage Git repo et réutilisation dans AI-SongMaker, Suno ou Udio.
- Clarification du contenu minimal du Markdown final : titre, auteurs, paramètres musicaux, direction artistique, lyrics, prompt musical, tags, styles à exclure, voix, options avancées, structure, relances/corrections, texte brut source et notes de version.
- Obligation d’utiliser des noms de fichiers sans espaces pour les artefacts musicaux, avec underscores, par exemple `Les_Vieux_Amis.md`.
- Correction d’exemple validé : pour la chanson `Les Vieux Amis`, les auteurs exacts sont `ANONYNOXOZ` et `PALOMé`.

## V205

- Ajout de la règle 103 : mode création musicale — workflow brainstorming-first.
- Clarification du workflow corrigé : l’utilisateur peut d’abord fournir seulement style ambiance BPM voix et contraintes générales.
- Interdiction d’imposer ou de figer une structure musicale avant réception du texte brut des idées ou du brainstorming.
- Clarification du champ sortie voulue : avant réception du texte/idées il sert à définir le livrable final attendu et non à générer une chanson complète prématurée.
- Obligation de corriger les erreurs de transcription sur les paramètres fournis sans redemander inutilement.
- Obligation de construire la structure seulement après analyse du texte brut des idées de l’intention du ton et de l’énergie.
- Ajout de sous-règles 103.1 à 103.10 pour préciser l’ordre de travail en mode création musicale.

## V204

- Ajout de la règle 102 : mode création musicale AI-SongMaker.
- Activation par expressions telles que mode création musicale mode musical création chanson AI-SongMaker prépare pour AI-SongMaker ou variante proche.
- Obligation de produire des champs directement copiables dans AI-SongMaker : titre paroles style styles à exclure voix options avancées structure musicale et conseils de relance.
- Obligation de respecter la limite de caractères fournie par l’utilisateur et de viser 4500 à 5000 caractères lorsque la limite AI-SongMaker est de 5000 caractères sauf demande explicite de version courte.
- Ajout d’un workflow d’itération après génération MP3 : analyse réelle uniquement si possible sinon demande d’une description courte et correction des champs AI-SongMaker.
- Ajout de sous-règles 102.1 à 102.16 pour préciser le déclenchement les entrées attendues le format des paroles les styles les exclusions la voix les options avancées et la gestion des résultats MP3.

## V203

- Ajout de la règle 101 : mode Read Aloud compatible pour le chat courant.
- Activation par expressions telles que read-aloud compatible mode Read Aloud Ridalot compatible ou variante proche.
- Obligation de formater les réponses suivantes du chat courant pour une lecture fluide par synthèse vocale navigateur.
- Obligation de conserver les commandes utiles mais de réduire les tableaux denses les notations compactes et les blocs techniques non nécessaires.
- Clarification : ce mode reste actif dans le chat courant jusqu’à désactivation explicite ou demande d’un autre style de sortie.

## V202

- Ajout de la règle 100 : mode incident temporaire et solution brute explicitement autorisée.
- Obligation de livrer directement une solution complète robuste lorsque l’utilisateur autorise explicitement full open flush mode sale ouvrir tout ou équivalent.
- Interdiction de transformer cette demande en boucle de diagnostics progressifs sauf demande explicite.
- Obligation de livrer les fichiers complets prêts à utiliser quand ils sont demandés.

## V201

### Héritage antérieur à

- V45 à V106 : consolidées historiquement dans la lignée ayant mené aux versions 200+.
- V200 : baseline de la nouvelle série CTX200 ; détail complet non présent dans les sources actuellement disponibles.

- Ajout de la règle 99 : livraison des artefacts et fichiers en mode téléchargement.
- Extension du comportement download par défaut hors scripting.
- Interdiction de remplacer un fichier demandé par un gros bloc inline lorsque le téléchargement est possible.

## Historique antérieur / notes récupérées

### NOUVELLE RÈGLE AJOUTÉE

## Correctif de nommage des modes — 2026-11-09 01:53:19 +0100
- Références aux modes externalisés harmonisées avec le préfixe canonique `_MODE_`. Aucun changement de règles, versions ni de logique de chargement.
