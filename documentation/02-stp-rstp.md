# 02 — Redondance des commutateurs : STP et RSTP

## Problème

Une topologie en triangle apporte un chemin de secours mais crée une boucle Ethernet de niveau 2. STP bloque logiquement un port pour empêcher cette boucle. Les BPDU permettent aux commutateurs d'échanger les informations de contrôle nécessaires.

## Élection et configuration

Initialement SW3 était racine. `show spanning-tree` sur SW1 affichait un Root ID différent du Bridge ID local, et Fa0/24 comme port racine.

![Élection initiale](../captures/03-election-initiale-stp.png)

Sur SW1, la priorité du VLAN 1 a été abaissée :

```cisco
configure terminal
spanning-tree vlan 1 priority 4096
end
show spanning-tree
```

L'élection privilégie le Bridge ID le plus faible (priorité puis adresse MAC en cas d'égalité de priorité). Le résultat montre `This bridge is the root`, avec 4097 (4096 + VLAN 1).

![SW1 élu](../captures/04-sw1-root-bridge.png)

## Test de convergence STP

Suppression de la liaison directe SW1–SW2 : le chemin SW2–SW3–SW1 est devenu disponible. `show spanning-tree` sur SW2 indiquait Fa0/24 `Root FWD`, avec un coût vers la racine de 38 au lieu de 19 pour une liaison directe FastEthernet. Le chemin de secours a été observé ; les deux postes étaient encore sur SW1 à ce stade, donc ce test ne mesure pas une coupure de trafic inter-switch entre clients.

![Liaison supprimée](../captures/05-coupure-stp.png)
![Chemin recalculé](../captures/06-recalcul-stp-sw2.png)

## RSTP

Après rétablissement du triangle, passage à Rapid PVST+ sur les trois switchs :

```cisco
configure terminal
spanning-tree mode rapid-pvst
end
show spanning-tree
```

![RSTP activé sur SW3](../captures/08-activation-rstp.png)

PC1 a été déplacé sur SW2. Le ping initial vers PC0 a donné quatre réponses sur quatre. Un ping continu a ensuite été utilisé lors du test de coupure ; aucune perte n'est visible sur la capture fournie. Le temps exact de convergence n'a pas été mesuré.

![Ping initial](../captures/09-ping-initial.png)
![Ping continu RSTP](../captures/10-ping-rstp.png)
