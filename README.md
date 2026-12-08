# Tracker automobile | PCB 4 couches

Carte de télématique embarquée conçue dans KiCad pour prototyper le suivi de véhicules. Le projet combine le positionnement GNSS et la transmission cellulaire pour remonter les positions vers une plateforme de suivi. Traccar est envisagé pour consulter les trajets et gérer plusieurs véhicules.

## Vues 3D

| Face supérieure | Face inférieure |
| --- | --- |
| ![Vue 3D de la face supérieure](01_3D_top.png) | ![Vue 3D de la face inférieure](02_3D_bottom.png) |

## Couches cuivre

| Couche | Vue | Fonction |
| --- | --- | --- |
| F.Cu | ![Routage de la couche supérieure](03_F_Cu_top_routing.png) | Composants et routage de la face supérieure |
| In1.Cu | ![Première couche interne](04_In1_Cu_ground_plane.png) | Plan de masse et référence de retour |
| In2.Cu | ![Deuxième couche interne](05_In2_Cu_power_plane.png) | Distribution de l’alimentation, dont le 3,3 V |
| B.Cu | ![Routage de la couche inférieure](06_B_Cu_bottom_routing.png) | Routage de la face inférieure |

## Interfaces

- Alimentation depuis le véhicule et entrée de détection du contact **ACC**.
- Interfaces d’antenne **LTE** et **GNSS**, connecteur **nano-SIM** et port **USB-C**.

Conception PCB par **Junior Kabulo**.
