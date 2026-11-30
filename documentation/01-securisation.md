# 01 — Adressage et sécurisation des équipements

## Objectif

Administrer SW1 à distance depuis un poste identifié, limiter les droits des comptes et désactiver les interfaces sans usage.

## Mise en œuvre

La SVI `interface vlan 1` porte l'adresse de gestion du switch. Le routeur reçoit son adresse sur `interface gigabitEthernet 0/0`. Configuration statique des deux clients, puis tests ICMP.

Sur SW1 : compte local de technicien (privilège 1), compte administrateur (15 prévu), protection de l'accès privilégié par `enable secret`, authentification console `login local`. L'accès distant utilise SSH v2, une paire de clés RSA, `login local`, `transport input ssh` et une temporisation d'inactivité de cinq minutes sur les lignes VTY.

L'ACL standard 10 limite l'accès aux VTY à l'adresse du poste d'administration :

```cisco
access-list 10 permit host 192.168.10.10
access-list 10 deny any
line vty 0 15
 access-class 10 in
```

Cette ACL filtre l'accès administratif, pas le trafic IP général. Le test depuis PC1 a donné un ping fonctionnel et une connexion SSH refusée (résultat rapporté pendant le TP). La connexion depuis PC0 a été confirmée. L'insertion et la suppression de règles par numéro de séquence ont été étudiées, sans preuve de modification effective ; l'extrait conserve la restriction initiale.

Les ports Fa0/3 à Fa0/24 ont été désactivés dans le premier montage, puis les interfaces nécessaires aux nouveaux branchements ont été réactivées. Toute désactivation doit être précédée d'une vérification de leur utilisation réelle.

## Vérification

```cisco
show ip interface brief
show interfaces status
show ip ssh
show access-lists
show users
copy running-config startup-config
```

![Sauvegarde confirmée et interfaces](../captures/01-sauvegarde-et-interfaces.png)

## Maintenance IOS (étudiée, non exécutée)

Identifier la version (`show version`), vérifier la version recommandée et la compatibilité constructeur, sauvegarder la configuration hors équipement, planifier une intervention et un retour arrière, installer l'image officielle vérifiée, contrôler les interfaces, la connectivité et les journaux. Aucune mise à jour réelle d'IOS n'est revendiquée.
