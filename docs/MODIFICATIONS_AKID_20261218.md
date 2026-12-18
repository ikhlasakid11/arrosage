# Version AKID - 18 décembre 2026

## Modifications demandées

- **AKID** ajouté en sérigraphie sur la face avant, dans l'espace libéré en bas à gauche.
- Fonctions des contacts des connecteurs conservés indiquées en sérigraphie au verso, avec le numéro de contact. BOOT et NRST sont également identifiés.
- **C2 = 100 nF** ajouté entre **PWR et GND** à proximité du LTR-303 U4, comme sur la photo fournie. Son empreinte est une 0603. Le symbole GND est présent dans le schéma.
- **C5 = 1 µF** conservé : les deux condensateurs sont en parallèle sur l'alimentation. Le SHT40 U2 et le LTR-303 U4 restent présents.
- Les connecteurs GPIO **J2 et J4**, leurs cadres et leurs branches de routage sont retirés. Les broches du RAK devenues inutilisées sont marquées non connectées.
- Les deux cadres **BOOT** et **NRST**, les boutons et leurs composants restent présents. J1 reste disponible pour la programmation.

La carte comporte maintenant **41 empreintes** : 42 auparavant, moins J2/J4, plus C2. Les dimensions 35 × 55 mm, l'épaisseur de 1,6 mm et les deux couches de cuivre sont conservées. Les valeurs et les positions des autres composants sont inchangées ; certains textes de référence ont été déplacés pour éviter les chevauchements. La géométrie complète de l'antenne A2 a été comparée à la sauvegarde et reste identique.

## Fonctions des contacts

Les numéros ci-dessous correspondent aux numéros des pastilles du PCB. La vue depuis le verso inverse l'ordre apparent de gauche à droite : utiliser les numéros imprimés.

| Connecteur | Contact | Fonction | Marquage au verso |
|---|---:|---|---|
| J1 | 1 | Alimentation commune des capteurs et du RAK | 1:PWR |
| J1 | 2 | Entrée UART2_RX du RAK ; à raccorder au TX de l'adaptateur | 2:RX |
| J1 | 3 | Sortie UART2_TX du RAK ; à raccorder au RX de l'adaptateur | 3:TX |
| J1 | 4 | Masse | 4:GND |
| J10 | 1 | Positif du panneau solaire | J10 1:+PV |
| J10 | 2 | Masse du panneau | 2:GND |
| J19 | 1 | Masse du stockage | 1:GND |
| J19 | 2 | Positif du stockage, réseau VSTOR nommé VOUT_EN | 2:STOR |
| J5 | 1 | Côté positif du panneau | 1:PV |
| J5 | 2 | Côté VIN_DC du convertisseur | 2:VIN |
| J6 | 1 | Sortie VOUT du buck | 1:OUT |
| J6 | 2 | Réseau PWR des circuits | 2:PWR |
| J3 | 1 | Signal RF_MATCH | J3 RF |
| J3 | 2 | Masse RF | GND |

J5 et J6 sont des points d'ouverture en série avec l'alimentation. **J19 est une prise de stockage, pas un cavalier à shunter.** SW1 sélectionne BOOT ; SW2 tire NRST à la masse pour réinitialiser le RAK. J3 conserve son statut DNP de la version précédente.

Le [tableau de toutes les broches des composants conservés](modifications_20261218/broches_tous_composants.csv) donne les fonctions et réseaux exportés du schéma, y compris les broches non connectées des circuits intégrés.

## Vues et vérifications

![Dessus avec AKID](modifications_20261218/dessus_3d.png)

![Verso avec les fonctions des contacts](modifications_20261218/dessous_3d.png)

![Capteurs et C2 ajouté](modifications_20261218/schema_capteur.png)

![Disposition du LTR reproduite depuis la photo](modifications_20261218/detail_LTR_photo.png)

![Module et deux cadres conservés](modifications_20261218/schema_Microcontroleur.png)

- [DRC](modifications_20261218/DRC.json) : **0 violation, 0 connexion manquante, 0 écart schéma/PCB**.
- [ERC](modifications_20261218/ERC.json) : **0 erreur, 6 avertissements préexistants**.
- [Vérification des modifications et empreinte numérique du PCB](modifications_20261218/verification.json).
- Schémas vectoriels : [capteurs](modifications_20261218/arrosage-capteur.svg), [module](modifications_20261218/arrosage-Microcontroleur.svg).

Les règles de conception et les exclusions du projet sont conservées. Les pistes de C2 utilisent une largeur de 0,2 mm ; ses deux nouveaux vias utilisent des perçages de 0,3 mm et des diamètres cuivre de 0,5 mm (PWR) et 0,6 mm (GND), dans les contraintes existantes.

## Périmètre de validation

Cette mise à jour applique les demandes de marquage, de découplage et de retrait des extensions GPIO. Les réglages ROK, ROV et ROUT sont conservés. Elle ne modifie pas la commande /EN, la destination de VBAT_OK, l'architecture de stockage ou l'accord de l'antenne. Les réserves de validation électrique et RF décrites dans les rapports précédents restent applicables avant fabrication. Les anciennes vues montrent les configurations de leurs dates respectives.

Sauvegarde locale avant modification : `.history/avant_modifs_20261218/`, hors Git.
