<!--
DOCUMENT INFORMATION
Document Name: QUOTA_MITIGATION.md
Author: Bruno Delnoz
Email: bruno.delnoz@protonmail.com
Version: CTX268 / SCRIPT501 / OP170 / CI018 / TODO027
Date / Time: 2026-12-22 02:39:27 +0100
Project: NoXoZ-SOLO-AI-Contextualization-Framework
Short description: Réduction de la consommation de tokens et évolution des quotas
-->

## Distribution OP170

README.md global est en clair à la racine. CHANGELOG.md et les documents associés aux règles et modes restent protégés, sauf CTX et SCRIPTING. Le .gitignore exclut spécifiquement README.md.zip.

## Distribution OP169

Le chiffrement des archives ne réduit pas les tokens consommés par un Markdown injecté. La sélection des seuls corpus nécessaires et l’externalisation restent les mécanismes de réduction. Ne déchiffrer et injecter que les fichiers utiles à la tâche.

# QUOTA MITIGATION — optimisation du contexte et de l'usage

## 1. Contexte historique et dates

Le passage à un quota partagé en décembre 2026 a été annoncé par OpenAI. Le propriétaire de SOLO indique avoir constaté une modification dans son interface aux environs de minuit, environ trois à quatre jours avant le 9 décembre 2026 (observation personnelle : 5–6 décembre environ, date et heure exactes non confirmées). Il ne s'agit pas d'une date universelle de déploiement.

## 2. Comprendre le nouveau fonctionnement

Selon le centre d'aide OpenAI consulté le 9 décembre 2026, les offres Plus, Pro et Business évoluent vers une allocation commune entre les usages de ChatGPT concernés et Codex, liée au rapprochement des capacités agentiques Work. La consommation dépend des tokens traités/générés, du modèle, de la complexité et du contexte de la tâche ; les requêtes complexes et modèles avancés consomment généralement davantage. L'article distingue le mode Instant, qui ne puisera pas dans cette allocation partagée. Les fonctionnalités et conditions varient selon les offres et le déploiement.

Des fenêtres de cinq heures et hebdomadaires peuvent coexister selon l'offre et le service. Arriver à une limite d'une fenêtre peut bloquer les tâches éligibles malgré un solde dans l'autre fenêtre. Consulter Settings → Usage : solde, fenêtres et échéances de renouvellement. Selon le compte, attendre la réinitialisation, changer d'offre ou recourir aux crédits éligibles sont les options documentées. Les quotas exacts et le coût réel d'une requête ne sont pas universels ; l'API a une facturation distincte. Aucune quantité ou heure de réinitialisation n'est inventée.

## 3. Custom Instructions : socle minimal

Les instructions personnalisées s'appliquent aux conversations ChatGPT et constituent un contexte récurrent. Éviter les longs corpus métier dans ces instructions : garder seulement les réflexes d'entrée et de priorité, puis injecter CTX ou les familles utiles à la demande. OpenAI ne documente pas intégralement le traitement interne de chaque instruction à chaque tour ni le coût exact facturé par token ; ne pas assimiler le nombre de caractères récurrents à un débit garanti du quota. CI018 est une référence compacte sans header, inchangée en contenu dans cette release.

## 4. Externalisation et injection sélective

L'ancien CTX monolithique contenait les modes dans un seul document. Les modes ont été externalisés progressivement, dont les deux modes documentaires ; ils sont désormais indépendants et chargés uniquement selon le besoin. La séparation en 3 familles, CI et 13 modes évite de réinjecter des règles étrangères à une tâche. Les fichiers SOLOLAST sont des alias de distribution, non des corpus supplémentaires. Une injection exige une action utilisateur ; l'anti-reload évite de réinjecter des corpus encore disponibles. SCRIPTING n'a pas été externalisé : SCRIPT500 a fusionné les redondances et SCRIPT501 ajuste les obligations documentaires sans supprimer les fonctionnalités hors périmètre.

## 5. Mécanismes d'économie

1. Réponses directes, anti-répétition, acquis conversationnels et réduction des introductions inutiles.
2. SPECS SHORT : ne présenter que les changements non validés ; SPECS LONG quand le contenu complet est nécessaire. Préserver les numéros et les GO.
3. Audit NOK : anomalie, action restante, incertitude ; ne pas répéter tous les OK.
4. Snapshot de continuité ciblé plutôt que réinjecter tout un historique ; ne pas prétendre garantir la mémoire persistante.
5. Fichiers complémentaires seulement sur accord ; livraison intégrale quand requise, pas de réduction fonctionnelle arbitraire.
6. Choisir un modèle et un niveau de raisonnement adaptés à la tâche. Éviter les traitements lourds non nécessaires ; contrôles obligatoires et non-régression restent prioritaires.

## 6. Mesurer les effets

Comparer tailles en octets, lignes, caractères et tokens avec un tokenizer identifié (modèle/version). Les écarts d'octets ne sont pas des mesures exactes de tokens ni des économies de quota. Une comparaison contrôlée doit utiliser des tâches et modèles comparables et distinguer input, output, raisonnement, outils et contexte préexistant. Consigner la date et la fenêtre de mesure ; ne pas attribuer au split seul une baisse de quota observée. Les chiffres historiques connus de SCRIPT434 → SCRIPT500 sont 109 105 → 102 349 octets (-6,19 %), pas des tokens ; voir historique SCRIPTING. La mesure d'usage réel reste ouverte.

## 7. Limites et sources

SOLO réduit la consommation inutile ; il ne modifie pas l'allocation du compte, ne contourne pas les restrictions de service et ne garantit pas d'économie exacte. Aucun outil tiers de suivi n'est recommandé à ce stade ; vérifier sa confidentialité indépendamment.

Sources officielles consultées le 9 décembre 2026 :

- [Understanding ChatGPT and Codex usage limits](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits) — transition de décembre et allocation partagée.
- [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) — usages et limites.
- [Managing usage with GPT-6 Astra in Work and Codex](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex) — fenêtres et dépendance au modèle, à interpréter selon l'offre.
- [Using Credits for Flexible Usage in ChatGPT](https://help.openai.com/en/articles/12642688-using-credits-for-flexible-usage-in-chatgpt-personal-plans) — crédits sur fonctionnalités éligibles.
- [ChatGPT Custom Instructions](https://help.openai.com/en/articles/8096356-custom-instructions-for-chatgpt) — application des instructions personnalisées aux chats.
