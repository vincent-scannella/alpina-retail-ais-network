# 03 — EtherChannel avec LACP

## Objectif

Regrouper deux liaisons physiques FastEthernet entre SW1 et SW2 dans un port-channel logique pour augmenter la capacité agrégée et tolérer la perte d'un membre. Deux liens de 100 Mbit/s offrent une capacité théorique totale de 200 Mbit/s dans chaque sens, sans garantir 200 Mbit/s pour un flux individuel.

## Configuration

Sur SW1 puis SW2, ports Fa0/22 et Fa0/23 :

```cisco
configure terminal
interface range fa0/22-23
 no shutdown
 channel-group 1 mode active
end
show etherchannel summary
```

`active` initie la négociation LACP. `passive` répond aux propositions ; deux extrémités passives ne négocient pas. PAgP est une alternative Cisco, étudiée mais non configurée.

## Validation

Avant la configuration du voisin, l'agrégation apparaît `Po1(SD)` et les ports `(I)` : négociation non aboutie.

![Négociation incomplète](../captures/11-lacp-negociation-incomplete.png)

Après configuration de SW2 : `Po1(SU)` avec Fa0/22(P) et Fa0/23(P).

![Agrégation active](../captures/12-lacp-operationnel.png)

| Indicateur | Interprétation |
|---|---|
| S | Agrégation couche 2 |
| U | En service |
| P | Port intégré au port-channel |
| D | Hors service |
| I | Port autonome, non intégré |

## Test de panne

Le ping continu PC1 vers PC0 reste visible sans perte. La commande sur SW2 indique ensuite `Po1(SU)`, Fa0/22(P), Fa0/23(D) : le port-channel reste opérationnel avec un membre hors service. La redondance RSTP reste également présente dans la topologie ; le ping seul ne permettrait pas d'isoler le mécanisme de basculement. La commande EtherChannel apporte la preuve de l'état de l'agrégation. Aucun débit réel n'a été mesuré.

![Ping continu](../captures/13-ping-lacp.png)
![Port-channel avec un seul lien](../captures/14-lacp-lien-hors-service.png)
