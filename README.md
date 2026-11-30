# ALPINA RETAIL — Infrastructure réseau sécurisée et redondante

**Laboratoire personnel Cisco Packet Tracer | Formation Administrateur d'infrastructures sécurisées (AIS)**

Projet réalisé en environnement simulé, dans la continuité de mon [laboratoire TSSR ALPINA RETAIL](https://github.com/vincent-scannella/alpina-retail-tssr). Les manipulations ont été effectuées les 26 et 30 novembre 2026 dans le cadre de ma formation, avec un accompagnement pédagogique. L'objectif est de sécuriser l'administration des équipements et de maintenir la connectivité lors d'une défaillance de liaison.

## Réalisations

| Domaine | Mise en œuvre | Validation |
|---|---|---|
| Adressage | IPv4, interface VLAN 1, passerelle | Configuration et tests de connectivité |
| Administration | Comptes locaux, privilèges, SSH v2, VTY | Connexion SSH réussie depuis le poste autorisé |
| Contrôle d'accès | ACL standard appliquée aux VTY | Ping autorisé et SSH refusé depuis le second poste (test rapporté) |
| Durcissement | Désactivation des interfaces inutilisées | Réactivation ciblée des ports nécessaires |
| Redondance L2 | STP, priorité, Root Bridge, Rapid PVST+ | Changement de racine et recalcul du chemin après coupure |
| Agrégation | EtherChannel, négociation LACP | Deux ports intégrés, puis maintien du port-channel avec un seul lien |

## Architecture

- 1 routeur Cisco 2911 (R1), 3 commutateurs Cisco 2960 (SW1, SW2, SW3), 2 postes clients.
- Réseau de laboratoire : `192.168.10.0/24`, VLAN 1. Utilisation du VLAN 1 pour simplifier le TP ; un VLAN d'administration dédié est préférable dans un réseau d'entreprise.
- SW1 est le commutateur racine. SW1 et SW2 sont reliés par un EtherChannel de deux ports FastEthernet.

[Plan d'adressage et câblage](documentation/architecture.md)

## Résultats de vérification

- Élection de SW1 comme Root Bridge : priorité configurée 4096, identifiant affiché 4097 pour le VLAN 1.
- Agrégation LACP : `Po1(SU)` et deux ports `(P)` avant panne.
- Résilience LACP : `Po1(SU)` reste opérationnel après la perte de Fa0/23 ; Fa0/22 reste intégré `(P)`.

Les 14 captures originales sont disponibles dans le [dossier des captures](captures/README.md) et intégrées aux procédures techniques.

### Exemple de validation : perte d'un lien LACP

![Port-channel opérationnel malgré la perte du port Fa0/23](captures/14-lacp-lien-hors-service.png)

Le port-channel reste en service (`SU`) ; Fa0/22 est intégré (`P`) et Fa0/23 est hors service (`D`).

## Documentation

- [01 — Adressage, comptes, SSH et ACL](documentation/01-securisation.md)
- [02 — STP et RSTP](documentation/02-stp-rstp.md)
- [03 — EtherChannel et LACP](documentation/03-lacp.md)
- [Tests et dépannage](documentation/04-tests-depannage.md)
- [Extraits de configuration reconstitués](configurations/README.md)

## État du projet

Les deux premiers modules sont documentés. Les protocoles de redondance de passerelle (HSRP, VRRP) et la supervision (SNMP, journalisation) restent à réaliser. Le fichier Packet Tracer `.pkt` n'est pas encore joint. Les extraits IOS sont reconstitués à partir des manipulations et ne constituent pas des exports complets des équipements. Les secrets ne sont pas publiés. Les résultats décrivent un laboratoire simulé et non un déploiement en production.
