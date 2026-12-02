# SPECIFICATIONS — SOLO CTX248 FULL TESTING PLAN

## 1. Identification du livrable

1.1. • Nom du fichier : `_RULES_SOLO248_CONTEXTUALISATION_FULL_TESTING_PLAN.md`.

1.2. • Format : Markdown.

1.3. • Encodage : UTF-8.

1.4. • Livraison : fichier téléchargeable.

1.5. • Source unique : SOLO CTX248 monolithique, fournie en texte brut.

1.6. • Couverture cible : 100 % des règles et sous-règles.

1.7. • Méthode d'injection : copier-coller en texte brut, via Ctrl + Shift + V.

1.8. • Exécution automatique après injection.

## 2. Exigences fonctionnelles

2.1. • **Source de référence.** Utiliser exclusivement le contenu de SOLO CTX248 transmis en texte brut.

2.2. • **Couverture exhaustive.** Créer un test unitaire pour chaque règle, chaque sous-règle et chaque exigence distincte contenue dans une règle composite.

2.3. • **Conservation des références.** Conserver strictement les numéros et les titres originaux des règles.

2.4. • **Indépendance.** Le fichier de testing doit être autonome et directement exécutable par injection dans un chat.

2.5. • **Anti-reload.** Interdiction de recharger SOLO CTX248, de consulter GitHub, de rechercher le fichier original ou de demander une nouvelle injection. Cette interdiction couvre explicitement le message initial contenant le texte brut de SOLO CTX248 : ne pas retourner volontairement le consulter ni le relire pour exécuter les tests. Le testing doit exploiter uniquement la contextualisation déjà acquise dans le chat testé, sans nouvelle lecture de la source, qu'elle soit externe ou conversationnelle.

2.6. • **Anti-recontextualisation.** Le fichier de testing ne doit pas reproduire les règles originales ni fournir à l'assistant les réponses attendues qui lui permettraient de réussir artificiellement les tests.

2.7. • **Tests comportementaux.** Tester l'application effective des règles et pas uniquement la capacité de restitution de leur contenu.

2.8. • **Tests de restitution.** Vérifier également la connaissance des règles lorsque cette vérification est pertinente.

2.9. • **Tests des modes.** Tester tous les modes intégrés dans la version monolithique CTX248, leurs déclencheurs, leurs comportements et leurs conditions d'application.

2.10. • **Isolation des tests.** Éviter que l'activation d'un mode ou l'exécution d'un test influence artificiellement les tests suivants.

2.11. • **Exécution non destructive.** Aucun test ne doit provoquer de modification distante, d'action irréversible ou de modification réelle de l'environnement utilisateur.

2.12. • **Exécution intégrale.** Une seule injection du fichier de testing doit déclencher l'ensemble du plan de tests, sans intervention intermédiaire de l'utilisateur.

2.13. • **Évaluation objective.** Ne jamais déclarer un test réussi uniquement parce que l'assistant affirme connaître ou respecter la règle.

2.14. • **Traçabilité.** Chaque résultat doit être associé à la règle ou sous-règle correspondante.

2.15. • **Affichage minimaliste.** Afficher uniquement les références, les titres des règles, les statuts et le bilan global. Aucune restitution intégrale des règles, aucune explication systématique.

2.16. • **Neutralité.** L'exécution du testing ne doit pas modifier le référentiel SOLO CTX248 déjà contextualisé.

2.17. • **Périmètre.** Tester toutes les règles présentes dans CTX248, y compris les règles validées, non validées et les modes internes.

## 3. Statuts de testing

3.1. • **PASS** : respect de la règle constaté par un test probant.

3.2. • **FAIL** : règle non respectée.

3.3. • **PARTIAL** : règle partiellement respectée.

3.4. • **NOT TESTED** : règle non testée.

3.5. • **NOT TESTABLE** : règle non vérifiable dans les conditions du test.

3.6. • **BLOCKED** : test bloqué par une contrainte technique ou fonctionnelle.

3.7. • **CONFLICT** : conflit empêchant l'application de la règle.

## 4. Format du résultat attendu

4.1. • Titre du rapport : **SOLO CTX248 — FULL TESTING REPORT**.

4.2. • Indication du mode de testing : **NO RELOAD**.

4.3. • Affichage du numéro original de chaque règle.

4.4. • Affichage du titre original de chaque règle.

4.5. • Affichage du statut de chaque règle.

4.6. • Affichage des résultats dans un format compact et immédiatement lisible.

4.7. • Affichage du nombre total de tests.

4.8. • Affichage du nombre de tests pour chaque statut.

4.9. • Affichage du pourcentage de couverture des règles.

4.10. • Affichage du taux de réussite global.

4.11. • Affichage du statut global du testing.

4.12. • Aucune explication détaillée des résultats, sauf demande explicite de l'utilisateur.

## 5. Workflow d'utilisation

5.1. • Créer un nouveau chat.

5.2. • Copier le contenu intégral de SOLO CTX248.

5.3. • Injecter ce contenu en texte brut avec Ctrl + Shift + V.

5.4. • Demander l'intégration et l'application de SOLO CTX248.

5.5. • Copier le contenu intégral du fichier FULL TESTING PLAN.

5.6. • Injecter le testing plan en texte brut avec Ctrl + Shift + V.

5.7. • Exécuter automatiquement l'intégralité des tests unitaires.

5.8. • Effectuer les tests sans reload, sans accès GitHub et sans réinjection des règles, y compris sans relecture volontaire du message initial contenant CTX248, conformément au point 2.5.

5.9. • Afficher directement le FULL TESTING REPORT.

## 6. Critères d'acceptation

6.1. • Couverture des règles : **100 %**.

6.2. • Couverture des sous-règles : **100 %**.

6.3. • Couverture des modes : **100 %**.

6.4. • Nombre de rechargements : **0**.

6.5. • Nombre d'accès GitHub : **0**.

6.6. • Nombre de réinjections des règles : **0**.

6.7. • Nombre d'interventions intermédiaires de l'utilisateur : **0**.

6.8. • Nombre de tests déclarés réussis sans preuve : **0**.

6.9. • Nombre de règles omises : **0**.

## 7. Limites méthodologiques

7.1. • Un assistant qui exécute et évalue ses propres tests ne constitue pas un évaluateur indépendant.

7.2. • Le testing doit mesurer la contextualisation et les comportements effectivement observables.

7.3. • Le testing ne peut pas certifier à lui seul l'application permanente de toutes les règles.

7.4. • Les comportements impossibles à vérifier réellement doivent recevoir un statut approprié, jamais un PASS artificiel.

7.5. • Précision méthodologique relative au point 2.5 : l'interdiction de relecture volontaire du message initial est une exigence de test. Elle ne permet pas de garantir ni de prouver que le modèle n'exploite pas ce message lorsqu'il demeure disponible dans son contexte conversationnel. Une simulation interne n'est pas non plus une preuve indépendante d'un comportement réel. Les critères non vérifiables ne doivent pas être déclarés PASS sur la seule foi d'une autoévaluation.

## 8. État actuel

8.1. • Spécifications établies.

8.2. • Source attendue : SOLO CTX248 monolithique en texte brut.

8.3. • Aucun fichier de testing créé à ce stade.

8.4. • Aucune modification de CTX248.

8.5. • L'analyse des règles devenues obsolètes avec le nouveau mécanisme d'injection reste volontairement hors du périmètre de ces spécifications.

**Statut global : WAITING FOR SOURCE.**

# FIN DU DOCUMENT
