# Architecture et adressage

## Topologie de travail après déplacement de PC1

```text
                  R1 (2911)
                  G0/0
                    |
                  Fa0/2
PC0 Fa0 --- Fa0/1 SW1 (Root Bridge)
                   / \
       Fa0/22-23  /   \ Fa0/24
       Po1 (LACP) ||    \
       Fa0/22-23  ||     \ Fa0/24
                 SW2-----SW3
              Fa0/24     Fa0/23
                |
              Fa0/1
                |
              PC1 Fa0
```

Le triangle de commutation est protégé par STP/RSTP, et l'agrégation SW1–SW2 apparaît comme un lien logique Po1. Le schéma représente l'architecture cible du TP avec les deux câbles LACP rétablis ; la capture de panne montre un seul membre actif.

| Équipement | Interface | IPv4 | Masque | Passerelle |
|---|---|---|---|---|
| R1 | Gi0/0 | 192.168.10.254 | 255.255.255.0 | — |
| SW1 | VLAN 1 (SVI) | 192.168.10.2 | 255.255.255.0 | 192.168.10.254 |
| PC0 / administration | Fa0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.254 |
| PC1 / test | Fa0 | 192.168.10.20 | 255.255.255.0 | 192.168.10.254 |
| SW2, SW3 | — | Non configurée dans les manipulations documentées | — | — |

Le premier montage utilisait les deux PC sur SW1. PC1 a ensuite été déplacé sur SW2 pour tester réellement la communication entre commutateurs. Le routeur est connecté à Fa0/2 de SW1, conformément aux captures, et non à Gi0/1 comme dans le premier schéma pédagogique.

![Topologie avant déplacement du PC](../captures/02-topologie-stp.png)
