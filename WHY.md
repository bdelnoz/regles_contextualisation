<!--
DOCUMENT INFORMATION
Document Name: WHY.md
Author: Bruno Delnoz
Email: bruno.delnoz@protonmail.com
Version: CTX268 / SCRIPT501 / OP170 / CI018 / TODO027
Date / Time: 2026-12-22 02:39:27 +0100
Project: NoXoZ-SOLO-AI-Contextualization-Framework
Short description: Raison d’être du framework
-->

## Distribution OP170

README.md global est en clair à la racine. CHANGELOG.md et les documents associés aux règles et modes restent protégés, sauf CTX et SCRIPTING. Le .gitignore exclut spécifiquement README.md.zip.

## Distribution et confidentialité OP169

Le chiffrement individuel permet de distribuer les fichiers de règles et leur documentation avec un contrôle d’ouverture par mot de passe. La confidentialité dépend notamment de la robustesse et du partage du mot de passe. CTX et SCRIPTING restent disponibles en clair.

# Pourquoi NoXoZ-SOLO-AI-Contextualization-Framework ?

Les conversations avec des IA souffrent de pertes de contexte, de répétitions de consignes, de réponses incohérentes et de régressions entre itérations. SOLO vise à rendre la collaboration reproductible : conserver les décisions, le périmètre, les validations et les conventions métier sans réexpliquer le projet à chaque message.

## Objectifs

1. Contextualiser explicitement le modèle, avec un socle général et des référentiels spécialisés.
2. Réduire les réinjections, répétitions et dépenses de tokens inutiles par modularisation, renvois et réponses différentielles.
3. Assurer la continuité, la traçabilité, le versionnement, les GO, la restitution intégrale après correction et la non-régression.
4. Garder l'utilisateur maître du chargement des corpus, des livraisons et du dépôt GitHub, strictement en lecture seule pour l'assistant.
5. Permettre de reproduire le cadre dans des projets différents, sans divulguer de données privées.

## Limites

SOLO est un cadre d'organisation, pas un dispositif qui augmente un quota ou neutralise les limites du service. Le respect effectif des règles dépend du modèle, du contexte disponible, des outils et des contraintes supérieures. Les validations réelles restent distinctes des confirmations de réception. Voir QUOTA_MITIGATION.md.
