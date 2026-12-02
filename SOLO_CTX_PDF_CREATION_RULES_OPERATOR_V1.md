# SOLO CTX — Règles de création de documents PDF uniquement

**Document de transmission à SOLO Operator**  
**Version :** V1.0.0  
**Date :** 2026-12-02  
**Statut :** proposition consolidée pour intégration et validation ; aucune modification du corpus SOLO effectuée par ce chat.

## 1. Objet et périmètre

Créer dans SOLO CTX une section autonome consacrée exclusivement à la création, à la révision, à la mise en page, à l'identification, à l'accessibilité et au contrôle qualité des documents PDF, indépendante de l'activation du mode SOLO Scripting.

Les règles doivent s'appliquer aux PDF techniques et non techniques : rapports, études, spécifications, dossiers d'investigation, documents professionnels et autres PDF demandés par l'utilisateur.

Sont hors périmètre de cette section : les formats Markdown, TXT, DOCX et autres formats de livrables, la structure des archives ZIP, le packaging, les règles de dépôt Git et les workflows de livraison externes au PDF. Le présent fichier Markdown est uniquement le support de transmission à Operator, et ne définit pas de règles de création Markdown.

### 1.1. Statut et provenance des exigences

- **Existant :** SOLO428 SCRIPTING, fichier `_RULES_SOLO428_SCRIPTING.md` du 13 octobre 2026, fourni directement dans le chat, sections 15.3 et 15.4.
- **Propositions :** les 48 exigences numérotées ci-dessous reprennent les propositions du chat, complétées par les précisions d'application. Elles ne sont pas présentées comme déjà intégrées ou validées dans SOLO CTX.
- **Identité :** coordonnées et signature professionnelle explicitement fournies par l'utilisateur dans le chat ; correction du lien email explicitement autorisée.
- **Couleurs :** palette A2 retrouvée dans le contexte historique du 27 novembre 2026, où son adoption comme palette réutilisable est indiquée. Les quatre valeurs HEX sont reprises de cet historique ; les RGB sont leur conversion exacte. Le PDF graphique de référence original n'a pas été rouvert. Les détails complémentaires d'affectation, de contraste, de typographie et de déclinaison sont donc des propositions et non une transcription certifiée de ce référentiel.
- La numérotation ci-dessous est locale au document de transmission ; Operator déterminera les identifiants définitifs dans SOLO CTX, sans collision ni régression.
- Aucune consultation de GitHub et aucune modification distante ou locale des fichiers de règles existants n'ont été effectuées pour cette consolidation.

## 2. Règles existantes à transférer depuis SOLO428 SCRIPTING

### 2.1. Source : section 15.4 — Documents PDF

Texte original :

> Les documents `.pdf` doivent suivre la même logique que les documents `.docx`.
>
> Ils doivent avoir une page de garde ou un en-tête visible avec :
>
> - document ;
> - auteur ;
> - email ;
> - version ;
> - date et heure.

### 2.2. Source complémentaire : section 15.3

La règle 15.4 renvoie à la logique de la section 15.3. Pour le PDF, conserver son principe : ne pas utiliser de header technique brut de type script.

### 2.3. Obligations à conserver sans régression

1. Nom complet du document visible.
2. Nom de l'auteur visible.
3. Email de l'auteur visible.
4. Version du document visible.
5. Date visible.
6. Heure visible.
7. Présence de ces informations sur la page de garde ou dans un en-tête visible.
8. Absence d'en-tête technique brut de type script.

Les métadonnées internes ne remplacent jamais ces mentions visibles. Les valeurs personnelles réelles à employer sont définies à la section 4.

## 3. Propositions complémentaires — norme interne de création PDF

Les règles suivantes sont proposées pour validation et intégration dans SOLO CTX. Les conventions par défaut peuvent être adaptées à une demande explicite de l'utilisateur, sans supprimer les exigences d'intégrité et de lisibilité.

### 3.1. Format, composition et typographie

**PDF-01 — Format.** Utiliser le format A4 (210 × 297 mm) par défaut. Un autre format est permis sur demande ou si la nature du PDF le justifie.

**PDF-02 — Orientation.** Utiliser le portrait par défaut. Autoriser les pages paysage pour les tableaux, schémas ou contenus qui ne peuvent rester lisibles en portrait.

**PDF-03 — Marges.** Prévoir des marges de 20 mm par défaut. Réserver un espace suffisant aux en-têtes et pieds de page ; ne jamais y faire empiéter le contenu.

**PDF-04 — Police.** Employer des polices professionnelles, lisibles et incorporées au PDF lorsque techniquement possible. Assurer la couverture des caractères utilisés, notamment accents, symboles et langues du document. La famille précise de police n'est pas fixée par la source SOLO428.

**PDF-05 — Corps du texte.** Utiliser 11 points minimum par défaut pour le texte courant. Les légendes, notes, en-têtes et pieds de page peuvent utiliser une taille secondaire adaptée, sans sacrifier la lisibilité.

**PDF-06 — Titres.** Appliquer une hiérarchie visuelle cohérente des titres, sous-titres et sections. Utiliser des espacements constants et éviter les titres isolés en bas de page.

### 3.2. Identification, couverture et navigation

**PDF-07 — Couverture.** Prévoir une page de garde pour les documents importants ou volumineux ; un document court peut utiliser un en-tête visible. Dans les deux cas, conserver les six informations obligatoires de SOLO428 et appliquer les règles d'identité professionnelle de la section 4.

**PDF-08 — En-tête.** Identifier le document et sa version dans l'en-tête courant, sous forme courte si nécessaire. L'en-tête ne doit pas être un bloc technique brut.

**PDF-09 — Pied de page.** Indiquer la pagination, l'auteur et la version, de manière discrète, sans répéter toutes les coordonnées professionnelles.

**PDF-10 — Pagination.** Utiliser la forme « Page X / Y », ou son équivalent dans la langue du document, avec X correspondant à la page et Y au total réel. Assurer une pagination cohérente, y compris si certaines pages emploient une orientation différente.

**PDF-11 — Horodatage.** Indiquer date, heure et fuseau horaire. Format recommandé : `YYYY-MM-DD HH:MM CET/CEST` pour l'heure belge, selon la saison, ou un décalage UTC explicite. Ne pas inventer d'horodatage. Les versions révisées doivent distinguer la date de révision de la création initiale lorsque celle-ci est pertinente et connue.

**PDF-12 — Version initiale.** Employer `V1.0.0` pour un nouveau document, sauf convention différente explicitement demandée ou imposée par son projet.

**PDF-13 — Révision.** Incrémenter la version lors de chaque modification réelle et mettre à jour l'horodatage correspondant. Synchroniser les mentions de version présentes dans le PDF et ses métadonnées lorsque possible.

**PDF-14 — Changelog.** Pour les documents versionnés, prévoir un historique des modifications à partir de la deuxième version. Conserver les entrées historiques existantes ; chaque entrée indique la version, la date et l'heure si disponibles, l'auteur et les changements réels. Ne pas inventer de versions historiques.

**PDF-15 — Table des matières.** Prévoir un sommaire pour les documents longs comportant plusieurs sections. Le rendre cliquable lorsque possible et synchroniser les numéros de page avec le PDF final. Aucun seuil de pages n'a été validé dans le chat ; Operator peut proposer une définition explicite.

**PDF-16 — Navigation.** Ajouter des signets PDF pour les sections importantes des documents structurés. Les signets, le sommaire et les titres doivent rester cohérents.

### 3.3. Tableaux, texte, liens et données internes

**PDF-17 — Tableaux.** Éviter tout débordement horizontal ou vertical. Répéter les en-têtes de tableaux sur les pages suivantes lorsque nécessaire. Gérer les retours à la ligne et utiliser le paysage si nécessaire plutôt qu'une réduction excessive du texte.

**PDF-18 — Texte sélectionnable.** Le texte produit doit être sélectionnable, copiable et indexable. Ne pas transformer un document textuel en images de pages. Pour les pièces originales numérisées dont le texte n'est pas disponible, conserver leur fidélité et distinguer une éventuelle couche OCR de l'original.

**PDF-19 — Recherche textuelle.** Permettre la recherche de mots et d'expressions dans le contenu textuel du PDF. Vérifier la restitution des caractères importants.

**PDF-20 — Liens.** Rendre les liens hypertextes pertinents cliquables. Vérifier leur destination, leur syntaxe et leur concordance avec le texte affiché. Distinguer une vérification interne du PDF d'une vérification réseau réellement effectuée ; ne pas prétendre avoir testé un site si ce n'est pas le cas.

**PDF-21 — Métadonnées internes.** Renseigner les champs PDF pertinents : titre, auteur, sujet, dates de création et de modification, ainsi que version dans un champ approprié (XMP ou champ personnalisé si pris en charge). Ne pas confondre la version documentaire avec la version du format PDF. Les métadonnées internes complètent les mentions visibles.

**PDF-22 — Confidentialité.** N'inclure aucune information personnelle, confidentielle ou technique étrangère au périmètre autorisé. L'identité professionnelle fournie à la section 4 constitue la signature de référence demandée pour les PDF ; appliquer une exception explicite d'anonymisation ou de confidentialité quand l'utilisateur le demande. Ne pas ajouter de secret, donnée privée ou coordonnée non fournie.

### 3.4. Intégrité, accessibilité et qualité

**PDF-23 — Intégrité du contenu.** Ne pas tronquer, supprimer, condenser ou résumer une source ou une version existante sans demande explicite. Pour une conversion intégrale, préserver 100 % du contenu demandé, y compris titres, tableaux, exemples, notes, légendes, références et liens pertinents. La mise en page ne doit pas servir de prétexte à supprimer des informations.

**PDF-24 — Lisibilité.** Aucun chevauchement, caractère manquant, glyphe cassé, texte coupé, contenu hors page ou élément masqué. Prévoir des sauts de page adaptés, des paragraphes respirants et des blocs techniques lisibles.

**PDF-25 — Accessibilité.** Utiliser un contraste suffisant et un ordre de lecture cohérent. Ne pas communiquer une information uniquement par couleur ; employer également du texte ou des symboles explicités. Préférer une structure balisée et des alternatives textuelles pour les visuels informatifs lorsque l'outil le permet. Ne pas déclarer une conformité PDF/UA sans contrôle approprié.

**PDF-26 — Impression.** Le PDF doit être imprimable sans perte de contenu, y compris en niveaux de gris lorsque pertinent. Les zones de texte importantes doivent rester dans la surface imprimable.

**PDF-27 — Compatibilité.** Produire un PDF ouvrable avec les lecteurs standards, sans dépendance à un service externe pour lire son contenu principal.

**PDF-28 — Sources.** Identifier les références des affirmations importantes, avec titres, dates, liens et références précises lorsque disponibles. Séparer faits vérifiés, hypothèses, propositions et conclusions ; ne pas inventer de source ou de preuve. Dans les dossiers d'investigation, signaler les limites des vérifications effectuées.

**PDF-29 — Langue.** Respecter intégralement la langue demandée. La signature professionnelle canonique conserve sa formulation originale. Les obligations linguistiques particulières d'un projet prévalent ; ne pas imposer une langue universelle à tous les PDF sur la base de demandes anciennes propres à certains projets.

### 3.5. Contrôles finaux, restrictions et conservation

**PDF-30 — Contrôle visuel.** Rendre les pages du PDF final et inspecter toutes les pages avant de déclarer la mise en page validée : couverture, tableaux, schémas, polices, en-têtes, pieds de page et zones proches des limites de page. Corriger les défauts et vérifier à nouveau les pages concernées.

**PDF-31 — Contrôle textuel.** Extraire ou inspecter le texte réellement présent et le comparer à la source ou au contenu attendu. Contrôler les sections, caractères, tableaux, identifiants, dates et autres données importantes. Pour une nouvelle version, contrôler aussi la parité documentaire avec la version précédente disponible.

**PDF-32 — Contrôle final.** Vérifier l'intégrité du fichier PDF, son ouverture, son nombre réel de pages, sa cohérence de version, ses métadonnées, ses liens internes et les mentions d'identité requises. Répéter les contrôles si le PDF final est modifié après validation.

**PDF-33 — Restrictions.** Ne pas ajouter de mot de passe ni de restriction d'ouverture, de lecture, de copie ou d'impression sans demande explicite de l'utilisateur. Une éventuelle protection ne doit pas être confondue avec une garantie absolue de confidentialité.

**PDF-34 — Archivage.** Utiliser PDF/A lorsque demandé ou lorsque le besoin d'archivage pérenne le justifie. Choisir le profil adapté et ne déclarer une conformité PDF/A que si elle a été effectivement vérifiée.

**PDF-35 — Nommage du PDF.** Employer un nom explicite, versionné et horodaté, sauf convention utilisateur ou projet différente. Exemple proposé : `RGPD_Article12_Accessibilite_Export_ChatGPT_V1.0.0_20261202.pdf`. Le nom du fichier est traité ici comme identifiant documentaire ; aucune règle ZIP ou packaging n'est introduite.

**PDF-36 — Conservation des versions.** Ne jamais modifier rétroactivement une version documentaire validée. Créer une nouvelle version pour une modification réelle et préserver le contenu actif des versions antérieures, sauf retrait explicitement autorisé.

**PDF-37 — Validation factuelle.** Ne jamais annoncer une validation, un contrôle, une conformité normative, un test ou une vérification réussis sans les avoir réellement effectués. Signaler précisément les contrôles non réalisables ou non effectués.

## 4. Identité officielle de l'auteur et signature professionnelle PDF

### 4.1. Signature de référence — valeurs fournies par l'utilisateur

**Bruno Delnoz**

***Senior Integration, Security & Automation Architect***  
*API Platforms · Cloud Migration & Security · Applied AI & LLM Workflows · Legacy Middleware Modernization & Migration*

📍 Rochefort, Namur – Belgium  
📞 **Main (GSM + SIGNAL)** : +32 456 88 24 57  
✉️ **Email** : [bruno.delnoz@protonmail.com](mailto:bruno.delnoz@protonmail.com)  
🔗 **GitHub** : [github.com/bdelnoz](https://github.com/bdelnoz)  
🔗 **GitHub Portfolio** : [https://bdelnoz.github.io/](https://bdelnoz.github.io/)  
🔗 **LinkedIn** : [linkedin.com/in/bdelnoz](https://linkedin.com/in/bdelnoz)

**Correction explicitement autorisée :** l'ancien lien `mailto:bruno.denoz@protonmail.com` était incorrect. La destination correcte est `mailto:bruno.delnoz@protonmail.com`, identique à l'adresse affichée.

Les coordonnées, intitulés et liens ci-dessus sont les valeurs canoniques fournies dans le chat. Aucun test réseau des destinations n'a été effectué. La signature est un bloc d'identification professionnelle, et non une signature électronique cryptographique ou une signature manuscrite.

### 4.2. Règles complémentaires d'identité

**PDF-38 — Identité officielle.** Utiliser systématiquement l'identité documentaire de référence définie à la section 4.1, sauf demande explicite contraire.

**PDF-39 — Intitulé professionnel.** Respecter exactement `Senior Integration, Security & Automation Architect`.

**PDF-40 — Domaines d'expertise.** Respecter intégralement `API Platforms · Cloud Migration & Security · Applied AI & LLM Workflows · Legacy Middleware Modernization & Migration`.

**PDF-41 — Signature complète.** Intégrer la signature professionnelle complète sur la page de garde ou dans une section dédiée du PDF, sans la répéter intégralement sur chaque page. Pour un document court, l'en-tête et le bloc de signature peuvent être intégrés à la première page.

**PDF-42 — Coordonnées cliquables.** Rendre l'adresse email et les liens GitHub, Portfolio et LinkedIn cliquables. Le numéro de téléphone peut également être associé à `tel:+32456882457` si le lecteur le permet ; ne pas inventer d'URL Signal.

**PDF-43 — Auteur dans les métadonnées.** Renseigner `Bruno Delnoz` comme auteur documentaire par défaut, sauf exception explicitement demandée.

**PDF-44 — Aucun placeholder personnel.** Ne jamais remplacer les valeurs connues par des champs génériques à compléter. Si une information obligatoire non fournie est nécessaire, ne pas l'inventer.

**PDF-45 — Préservation de la signature.** Ne jamais modifier, traduire, raccourcir ou reformuler le bloc de signature complète sans autorisation explicite. Une adaptation typographique est autorisée si elle préserve le texte et les valeurs ; des pictogrammes vectoriels peuvent remplacer les emojis lorsque la police ne les restitue pas correctement.

**PDF-46 — Signature abrégée en pied de page.** Utiliser le nom de l'auteur et, si nécessaire, le titre court du document et sa version ; ne pas répéter toutes les coordonnées à chaque page. Cela ne remplace pas le bloc complet obligatoire.

**PDF-47 — Concordance des liens.** Vérifier systématiquement que les destinations intégrées correspondent aux valeurs canoniques affichées, en particulier le lien `mailto:bruno.delnoz@protonmail.com`.

**PDF-48 — Anonymisation.** Autoriser une exception explicite à l'identité et à la signature lorsque l'utilisateur demande un PDF anonyme ou une autre identité. Appliquer cette exception aussi aux métadonnées, liens, en-têtes et pieds de page concernés.

## 5. Référentiel graphique — palette A2

### 5.1. Couleurs de référence retrouvées

Le contexte historique indique que la palette A2 a été retenue le 27 novembre 2026 comme palette unique réutilisable pour les PDF et les visuels. Le tableau suivant reproduit les quatre couleurs retrouvées ; aucun autre code n'est présenté comme historiquement validé.

| Couleur | HEX | RGB | Affectation proposée |
|---|---|---|---|
| Bleu nuit | `#172538` | `23, 37, 56` | Couverture, titres principaux, bandeaux sombres, texte principal |
| Bleu acier | `#46658C` | `70, 101, 140` | Sous-titres, séparateurs, liens, graphiques et accents |
| Violet minéral | `#695887` | `105, 88, 135` | Accent secondaire, encadrés, catégories complémentaires |
| Fond clair | `#E9ECF2` | `233, 236, 242` | Fonds d'encadrés, alternance de tableaux, zones secondaires |

Le référentiel graphique original était décrit comme un document autonome couvrant les valeurs HEX/RGB, les dégradés, les contrastes, la typographie, les pictogrammes, les couvertures, les diagrammes et les règles d'application. Les paramètres détaillés de ce document n'ont pas été retrouvés dans leur forme originale.

### 5.2. Propositions d'application du référentiel A2 dans les PDF

Les règles suivantes, identifiées `PDF-COLOR`, sont des compléments à valider par Operator. Elles ne prétendent pas reproduire mot pour mot une ancienne charte.

**PDF-COLOR-01 — Palette.** Appliquer la palette A2 à tous les PDF par défaut, sauf instruction explicite contraire. Éviter les variations arbitraires de couleurs entre les documents et entre les versions.

**PDF-COLOR-02 — Neutres.** Autoriser le blanc `#FFFFFF` comme fond de page et texte inversé sur fonds sombres, ainsi que le noir `#000000` lorsque nécessaire. Ces deux neutres sont proposés en complément, et ne sont pas présentés comme des couleurs historiques A2 supplémentaires.

**PDF-COLOR-03 — Couverture.** Utiliser préférentiellement un fond bleu nuit, avec des titres blancs et des accents sobres bleu acier ou violet minéral. L'identité professionnelle, la version et l'horodatage doivent rester visibles et suffisamment contrastés.

**PDF-COLOR-04 — Pages de contenu.** Utiliser préférentiellement un fond blanc, un texte bleu nuit, des titres bleu nuit, des sous-titres bleu acier et des séparateurs discrets. Réserver le fond clair aux zones secondaires.

**PDF-COLOR-05 — Tableaux.** Employer un bandeau d'en-tête foncé et un texte clair contrasté ; alterner éventuellement des lignes blanches et fond clair. Vérifier la lisibilité de toutes les cellules et de l'impression en niveaux de gris.

**PDF-COLOR-06 — Encadrés.** Employer des fonds clairs, du texte bleu nuit et des bordures ou accents bleu acier ou violet minéral. Identifier explicitement les notes, avertissements, constats et conclusions par du texte, sans dépendre de la couleur seule.

**PDF-COLOR-07 — Code et blocs techniques.** Utiliser un fond bleu nuit et un texte clair contrasté, ou une variante claire lisible lorsque l'impression l'exige. Employer une police à chasse fixe appropriée. Les blocs de code ne doivent pas dépasser la largeur disponible ni perdre des caractères.

**PDF-COLOR-08 — Liens.** Utiliser préférentiellement le bleu acier sur fond blanc pour les liens et un soulignement ou autre indication non exclusivement chromatique lorsque nécessaire.

**PDF-COLOR-09 — Contraste.** Viser, à titre de critère interne proposé, au minimum un rapport de contraste de 4,5:1 pour le texte courant et 3:1 pour le texte de grande taille et les éléments graphiques essentiels. Mesurer le contraste des combinaisons réelles. Ce critère ne constitue pas à lui seul une certification d'accessibilité du PDF.

**PDF-COLOR-10 — Dégradés.** Autoriser des dégradés sobres issus de la palette A2 pour les couvertures ou éléments graphiques non textuels. Ne jamais placer un texte sur un dégradé dont le contraste varie au point de dégrader la lisibilité. Aucun angle ni arrêt de dégradé historique n'a été retrouvé.

**PDF-COLOR-11 — Diagrammes et graphiques.** Employer des couleurs A2 cohérentes, des légendes, des étiquettes et, si nécessaire, des motifs ou des formes distinctes. Ne pas introduire de signification sémantique fixe non validée (par exemple une couleur réservée à un statut particulier). Les couleurs d'alerte supplémentaires éventuelles doivent être justifiées et validées.

**PDF-COLOR-12 — Pictogrammes.** Employer des pictogrammes cohérents, idéalement vectoriels, sobres et lisibles à la taille réelle. Ne pas laisser un symbole manquant ou un emoji mal rendu dans le PDF.

**PDF-COLOR-13 — Qualité graphique.** Préférer les diagrammes et pictogrammes vectoriels pour préserver la netteté. Pour les images raster destinées à l'impression, viser 300 dpi à leur taille finale lorsque la source le permet, sans inventer des détails par agrandissement artificiel. Préserver la fidélité des captures et pièces originales.

**PDF-COLOR-14 — Typographie.** Utiliser une famille cohérente pour les textes et titres et une police à chasse fixe pour les éléments techniques. La famille exacte reste à valider : aucune police précise du référentiel historique n'a été retrouvée.

**PDF-COLOR-15 — Continuité visuelle.** Maintenir le même système graphique entre couverture, pages de contenu, sommaire, en-têtes, pieds de page, tableaux et figures. Vérifier la charte sur le PDF final rendu.

### 5.3. Repères historiques de mise en page à conserver comme références

Deux modèles antérieurs sont identifiés dans le contexte : `ChatGPT Export v7.0.0 — Product Guide` et `Bruno_Delnoz_Professional_PDF_Template_v1.0.pdf`. Les descriptions historiques mentionnent une couverture bleu profond, des pages de contenu blanches, des titres bleu foncé, des séparateurs bleus, des tableaux alternés, des blocs techniques sombres, des encadrés, un pied de page numéroté, un sommaire cliquable et des signets.

Ces fichiers originaux n'ont pas été rouverts. Réutiliser leur logique de présentation, pas leur structure thématique ni leurs données spécifiques. Si Operator dispose du référentiel graphique A2 original ou des modèles PDF validés, il doit les comparer aux propositions de cette section et préserver les choix graphiques déjà validés plutôt que les écraser par des valeurs supposées.

## 6. Modèle de composition d'un PDF

### 6.1. Première page ou couverture

Ordre recommandé, adaptable selon le type de document :

1. Projet, catégorie ou contexte documentaire si pertinent.
2. Titre complet du document, puis sous-titre éventuel.
3. Version documentaire et date/heure avec fuseau.
4. Bloc d'identification ou signature professionnelle complète (section 4), ou renvoi vers la section dédiée qui contient la signature complète ; l'auteur et l'email restent visibles sur la couverture ou dans l'en-tête.
5. Pagination et informations secondaires lorsque pertinentes.

### 6.2. Pages suivantes

- En-tête court identifiant le document et sa version.
- Contenu structuré, lisible, sans perte d'information.
- Titres hiérarchisés, tableaux et figures adaptés aux dimensions disponibles.
- Pied de page avec auteur, version et pagination.
- Sommaire, signets, références, annexes et historique des modifications selon le périmètre et la taille du document.

## 7. Checklist de conformité PDF

Avant de considérer le document comme conforme, contrôler les points applicables et distinguer `PASS`, `FAIL`, `NON VÉRIFIÉ` et `NON APPLICABLE`. Ne pas remplacer un contrôle réel par une déclaration de conformité.

- [ ] Périmètre, contenu et langue conformes à la demande.
- [ ] Nom du document, auteur, email, version, date et heure visibles.
- [ ] Signature complète conforme à la section 4, sauf exception explicitement demandée.
- [ ] Lien email corrigé ; autres destinations conformes aux coordonnées fournies.
- [ ] Format, orientation, marges et typographie adaptés.
- [ ] Palette A2 et conventions visuelles respectées.
- [ ] Contraste, lisibilité, ordre de lecture et qualité des pictogrammes vérifiés.
- [ ] Pagination, en-têtes et pieds de page cohérents.
- [ ] Sommaire et signets cohérents lorsque applicables.
- [ ] Tableaux, images et diagrammes sans débordement ni coupure.
- [ ] Texte sélectionnable et recherche textuelle lorsque applicable.
- [ ] Contenu complet, sans omission ni régression non autorisée.
- [ ] Sources, dates, résultats et limites correctement identifiés.
- [ ] Métadonnées cohérentes et confidentialité respectée.
- [ ] Version et historique cohérents lorsque applicables.
- [ ] Toutes les pages rendues et inspectées visuellement.
- [ ] Contenu textuel du PDF final contrôlé.
- [ ] Ouverture, intégrité, nombre de pages et restrictions vérifiés.
- [ ] Conformité PDF/A ou PDF/UA déclarée uniquement si réellement contrôlée, lorsqu'elle est demandée.

Si un défaut détecté peut être corrigé, corriger le document puis répéter les contrôles concernés. Un contrôle non effectué doit être signalé comme tel.

## 8. Instruction de reprise destinée à SOLO Operator

1. Identifier la version courante de SOLO CTX réellement fournie ou autorisée par l'utilisateur.
2. Inventorier les règles documentaires et graphiques existantes pour éviter les doublons.
3. Transférer les obligations PDF de SOLO428 §15.4 et le principe pertinent de §15.3 dans une section autonome de SOLO CTX, sans modifier les règles étrangères aux PDF.
4. Intégrer, après validation utilisateur, les 48 propositions `PDF-01` à `PDF-48` et les 15 propositions `PDF-COLOR-01` à `PDF-COLOR-15`.
5. Préserver exactement l'identité et les coordonnées fournies à la section 4, avec le lien email corrigé.
6. Préserver les quatre valeurs A2 retrouvées et réconcilier les modalités graphiques avec le référentiel original si disponible. Distinguer explicitement les choix historiques des nouvelles propositions.
7. Déterminer la numérotation définitive et les renvois dans SOLO CTX. Éviter toute suppression ou régression d'une règle active. Si une modification de SOLO Scripting est nécessaire pour supprimer une redondance, la traiter dans une opération distincte sous contrôle de l'utilisateur ; ne pas supprimer la règle DOCX au passage.
8. Présenter les changements à l'utilisateur pour validation conformément à la gouvernance SOLO Operator. Ne pas déclarer cette proposition déjà intégrée.
9. Respecter GitHub READ ONLY STRICT : aucune écriture distante par l'assistant.

**Périmètre final : PDF uniquement.** Aucun changement de règles de création Markdown, TXT, DOCX, ni de packaging n'est demandé par ce document.

## 9. Bilan de la consolidation

| Catégorie | Nombre |
|---|---:|
| Obligations existantes reprises de SOLO428 | 8 |
| Propositions PDF générales et d'identité | 48 |
| Couleurs de référence A2 retrouvées | 4 |
| Propositions complémentaires d'application graphique | 15 |

Les huit obligations historiques sont également couvertes par les propositions opérationnelles ; elles ne sont pas à compter comme huit nouvelles règles supplémentaires. Le corpus proposé comporte 63 exigences numérotées (48 PDF + 15 PDF-COLOR), à réconcilier avec les règles déjà présentes dans SOLO CTX par Operator.

Aucune règle existante n'a été modifiée. Les choix nouveaux restent soumis à validation. Le référentiel graphique original n'a pas été retrouvé intégralement ; les quatre couleurs historiques ont été récupérées, et les extensions proposées sont clairement identifiées.
