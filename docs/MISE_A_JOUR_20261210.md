# Version test synchronisée — 10 décembre 2026

Le schéma local, le PCB et la version publiée conservent toutes les corrections réalisées :

- LTR-303ALS-01 U4 et découplage C5 de 1 µF ajoutés, SHT40 conservé.
- R1 et R5 de 4,7 kΩ partagées sur le bus I²C, sans résistances supplémentaires.
- ROK1 = 4,22 MΩ ; ROK2 = 7,87 MΩ ; ROK3 = 1,10 MΩ, identiques dans le schéma et le PCB.
- Seuils nominaux recalculés : 3,4666 V et 3,7820 V ; hystérésis : 0,3154 V.
- Connecteur U.FL J3 intégré au trajet RF entre R4 et R6.
- Bornier solaire J10 orienté pour l'accès des fils depuis le bord gauche.
- Sept résistances alternatives inutiles supprimées ; 42 repères visibles en sérigraphie.
- Connecteurs J2 et J4 conservés, conformément au choix de l'utilisateur.
- Carte de 35 × 55 mm, deux couches, épaisseur 1,6 mm ; antenne A2 conservée.

Les suppressions locales qui retiraient U4, C5 et des connecteurs ont été annulées après sauvegarde locale dans `.history/`.

## Contrôles du 10 décembre

- DRC : 0 violation, 0 connexion manquante, 0 écart schéma/PCB.
- ERC : 0 erreur, 6 avertissements identiques à la version précédente.
- Valeurs ROK1/2/3 et présence des composants vérifiées dans les fichiers enregistrés.

[Rapport DRC](test_ltr_20261202/DRC_verification_20261210.json) · [Rapport ERC](test_ltr_20261202/ERC_verification_20261210.json)

Les calculs détaillés, les sources et les réserves de validation restent décrits dans [le rapport LTR et hystérésis](TEST_LTR_20261202.md) et [le rapport RF et implantation](TEST_35x55.md). Le stockage exact, les commandes J19/EN et la validation RF restent à vérifier avant fabrication.
