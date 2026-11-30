# Tests et dépannage

| Incident ou test | Diagnostic / action | Résultat et preuve |
|---|---|---|
| Accès SSH depuis un poste non autorisé | Vérification de l'ACL standard appliquée aux VTY (`access-class 10 in`) | Ping fonctionnel, SSH refusé ; test rapporté, pas de capture dédiée |
| Liaisons rouges après ajout de switchs | Interfaces précédemment désactivées ; réactivation ciblée avec `no shutdown` | Topologie avec liens actifs et un port STP bloqué ([capture](../captures/02-topologie-stp.png)) |
| Câble rebranché sur Fa0/4 au lieu de Fa0/23 | Fa0/4 était probablement encore désactivé ; retour aux interfaces prévues | [Câblage incorrect](../captures/07-erreur-cablage.png) ; correction confirmée pendant le TP |
| Connexion console refusée / mode utilisateur | Contrôle du mode IOS, test de l'accès SSH depuis PC0 | Accès SSH rétabli, cause console non déterminée ; ne pas présenter comme résolu en console |
| Élection du Root Bridge | `show spanning-tree`, puis diminution de la priorité de SW1 | [SW1 racine](../captures/04-sw1-root-bridge.png) |
| Rupture liaison SW1–SW2 | Observation du nouveau chemin et de l'état `Root FWD` | [SW2 après convergence](../captures/06-recalcul-stp-sw2.png) |
| LACP inactif sur SW1 | Message indiquant que LACP n'est pas activé chez le voisin ; configuration de SW2 | [Avant](../captures/11-lacp-negociation-incomplete.png) / [après](../captures/12-lacp-operationnel.png) |
| Perte d'un membre LACP | Ping continu et `show etherchannel summary` | [Po1 reste actif](../captures/14-lacp-lien-hors-service.png) |

## Méthode de diagnostic retenue

Vérifier la liaison physique, l'adressage et la connectivité, puis la configuration du service ou du protocole concerné. Après correction, vérifier le résultat et sauvegarder. Les commandes et les captures constituent des éléments reproductibles ; les confirmations orales sont signalées comme telles.
