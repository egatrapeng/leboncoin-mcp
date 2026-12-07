# Egatrap — Leboncoin MCP durci (candidat V0.1)

Fork du projet MIT [wydii/leboncoin-mcp](https://github.com/wydii/leboncoin-mcp). Conserver la licence originale. Ce candidat est en lecture seule et STDIO uniquement. Il n'est pas encore déployé ni connecté à EgAgent.

## Préparation et sécurité

Le client lbc utilise une API non officielle et sa propre logique d'émulation de client. Vérifier les conditions d'utilisation du service et respecter ses limites et refus. Aucun contournement de blocage ajouté. Les versions directes de requirements.in sont des candidates non certifiées. Générer un lock transitif sur Linux/Python 3.12 dans un environnement isolé avec pip-tools et pip-audit approuvés :

```sh
pip-compile --generate-hashes --output-file=requirements.lock requirements.in
pip-audit -r requirements.lock --require-hashes
python -m unittest discover -s tests -v
```

En cas d'erreur ou de vulnérabilité, interrompre le déploiement. Auditer les artefacts et les dépendances, vérifier la provenance de l'image Python et verrouiller son digest avant production. Les tests simulent les dépendances et ne valident pas leur compatibilité réelle. Le Dockerfile exige le lock.

```sh
docker build -t egatrap/leboncoin-mcp:local .
```

## Réseau et permissions

Configurer AVANT utilisation le réseau leboncoin-egress avec un pare-feu/proxy de confiance limitant les destinations sortantes au service Leboncoin nécessaire. Un réseau Docker nommé ne constitue pas un filtrage. Vérifier les redirections, DNS, blocage des IP privées et de l'accès à l'hôte. Aucun port publié, aucun montage de volumes, aucun accès NAS, secret ou socket Docker dans le conteneur. Le superviseur doit appliquer un quota global et empêcher les redémarrages en boucle : le délai de 15 secondes et le cooldown de 5 minutes sont par processus. En cas de refus, arrêter plutôt que contourner.

## EgAgent

mcp.example.json est un exemple générique STDIO, non vérifié avec EgAgent. Seul un runtime de confiance doit lancer cette commande fixe. Ne jamais donner au modèle accès au daemon Docker ou au shell. Réserver les six outils à un agent sourcing sans permissions de messagerie, fichiers, achats ou écriture en base. Les descriptions sont absentes des recherches, disponibles sur demande via get_ad. Même les titres et attributs bornés restent des données non fiables ; aucun lien ne doit être suivi automatiquement, aucune instruction issue d'annonce exécutée. Le marquage ne garantit pas la protection sémantique contre les injections. L'orchestrateur ne reçoit que des résultats structurés et validés, et gère le stockage via un autre service à droits limités. Aucun accès Internet public.

## Recette obligatoire

1. Vérifier le handshake initialize et tools/list avec un client réel : six outils.
2. Tester les paramètres invalides et le refus de --sse sans réseau.
3. Vérifier isolation, blocage des destinations non autorisées, absence de secrets et accès NAS.
4. Après validation, lancer une unique recherche manuelle de GPU (max 350 EUR, limit 5). Arrêter en cas de refus.
5. Tester des annonces simulées contenant des instructions hostiles et vérifier que l'agent n'exécute rien.
6. Seulement après recette, activer une veille à faible fréquence.

## Limites

Pas de lock transitif, scan CVE réel, audit complet des dépendances ni test réseau à ce stade. Pas d'intégration effective au runtime EgAgent. Le format mcpServers ne peut pas être supposé applicable à un Dot ChatGPT.
