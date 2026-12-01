\# Docker Swarm : cluster haute disponibilité et sécurisé



Projet du module Virtualisation et conteneurs (ISIMa, IRS3, 2026-2027).

Réalisé par Hamza Baccouch et Omar Ben Said. Encadrante : Mme Sana Ghannay.



\## Architecture

\- 3 VM Ubuntu 24.04 sous VirtualBox : vm3 (192.168.1.42), vm2 (192.168.1.41), worker (192.168.1.43)

\- Les 3 nœuds sont managers (quorum Raft)

\- Application : Nginx (5 réplicas, port 8080) et PostgreSQL (1 réplica)



\## Fonctionnalités

\- Création du cluster, scaling et routing mesh

\- Haute disponibilité : panne de vm2, élection d'un nouveau Leader

\- Config Nginx et secret PostgreSQL

\- Sécurité : rotation du secret, réseau overlay chiffré, base non exposée, règles UFW



\## Lancer le projet

&#x20;   docker swarm init --advertise-addr 192.168.1.42

&#x20;   docker secret create db\_password\_v2 mdp2.txt

&#x20;   docker config create nginx\_conf default.conf

&#x20;   docker network create --driver overlay --opt encrypted secure\_net

&#x20;   docker stack deploy -c docker-stack.yml monapp



\## Vérifier

&#x20;   docker node ls

&#x20;   docker service ls

&#x20;   for i in $(seq 1 12); do curl -s http://192.168.1.41:8080; done



\## Documentation

Voir le dossier docs/ (rapport et compte rendu).



\## Limites et améliorations

\- Volume pour PostgreSQL, activation de UFW, autolock du Swarm

