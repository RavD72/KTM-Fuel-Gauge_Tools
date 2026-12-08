# Interface Utilisateur — Français (38 Écrans + Bonus Impérial US)

[← Retour à l'accueil du projet](../../README.md)

## 1. Démarrage, Mise à jour Wi-Fi OTA & Ajout d'essence

| Décompte OTA au démarrage | Mode Mise à jour Wi-Fi | Réception du firmware |
| :---: | :---: | :---: |
| ![Boot OTA](FR_01_boot_ota_countdown.png)<br>**01. Décompte au démarrage**<br>Maintenir le bouton 3s à la mise du contact pour le mode OTA. | ![Mode OTA](FR_02_mode_ota.png)<br>**02. Point d'accès Wi-Fi actif**<br>Affiche le nom Wi-Fi unique, le mot de passe et l'URL locale. | ![Recv OTA](FR_03_ota_reception.png)<br>**03. Téléversement en cours**<br>Progression en direct lors de l'envoi du fichier `.bin`. |

| Écran de démarrage | Détection automatique de plein |
| :---: | :---: |
| ![Splash](FR_04_splash.png)<br>**04. Écran d'accueil**<br>Initialisation du bus CAN à la mise du contact (`v7.0`). | ![Refuel Prompt](FR_05_ajout_essence.png)<br>**05. Fenêtre Ajout Essence**<br>Proposée au démarrage en sortant de réserve (minuterie 60s). |

## 2. Jauge Carburant & Sous-page Vitesse (Page 1)

| Réservoir plein (8.2 L) | Niveau intermédiaire (5.2 L) | Mode Attente & Alerte Sonde |
| :---: | :---: | :---: |
| ![Full](FR_06_p1_jauge_pleine.png)<br>**06. Niveau normal**<br>Affiche les litres restants, le pourcentage et la barre verte. | ![Mid](FR_07_p1_jauge_milieu.png)<br>**07. Niveau intermédiaire**<br>Suivi précis en temps réel via le temps d'injection ECU. | ![Standby](FR_08_p1_jauge_attente.png)<br>**08. Attente sonde réserve**<br>Fige l'affichage à 2.8 L en jaune jusqu'au basculement sonde. |

| Réserve active (1.8 L) | Défaut Bus CAN | Sous-page 1 : Vitesse + Autonomie |
| :---: | :---: | :---: |
| ![Reserve](FR_09_p1_jauge_reserve.png)<br>**09. Réserve carburant**<br>Passe au rouge avec bandeau clignotant sous 2.7 L. | ![CAN Fault](FR_10_p1_defaut_can.png)<br>**10. Perte communication CAN**<br>Alerte après 5s de silence avec dernier niveau connu. | ![Speed Range](FR_11_sous1_vitesse_auto.png)<br>**11. Vitesse géante & Autonomie**<br>Appui long 2s sur Page 1. Affiche l'autonomie si plein 100 % valide. |

| Sous-page 1 : Vitesse seule |
| :---: |
| ![Speed Only](FR_12_sous1_vitesse_seule.png)<br>**12. Vitesse géante (Plein partiel)**<br>Masque l'autonomie estimée si le plein n'était pas à 100 %. |

## 3. Consommation, Autonomie & Chrono Performance (Page 2)

| Consommation en roulant (L/100) | Consommation au ralenti (L/h) | Moteur coupé / CAN OFF |
| :---: | :---: | :---: |
| ![Conso](FR_13_p2_conso_route.png)<br>**13. Consommation en mouvement**<br>Instantanée (L/100), moyenne 1 min et autonomie estimée. | ![Idle](FR_14_p2_conso_ralenti.png)<br>**14. Consommation au ralenti**<br>Bascule automatiquement en L/h sous 3 km/h. | ![Off](FR_15_p2_conso_off.png)<br>**15. Moteur arrêté**<br>Affiche `---` lorsque le régime est sous 400 tr/min. |

| Notification en pied de page | Reset de la moyenne | Menu Chrono (à l'arrêt) |
| :---: | :---: | :---: |
| ![Notif](FR_16_p2_conso_notif.png)<br>**16. Confirmation d'action**<br>Bandeau temporaire confirmant un plein ou une calibration. | ![Reset Avg](FR_17_p2_reset_moy.png)<br>**17. Remise à zéro moyenne**<br>Appui de 2s sur la Page 2 pour réinitialiser la moyenne 1 min. | ![Chrono Menu](FR_18_sous2_chrono_menu.png)<br>**18. Choix de l'épreuve**<br>Appui 5s à l'arrêt (`<= 5 km/h`) pour choisir 0-100 ou 400m. |

| Menu Chrono (verrouillé en roulant) | Arrêt requis (`STOP`) | Chrono armé (`PRET !`) |
| :---: | :---: | :---: |
| ![Chrono Gray](FR_19_sous2_chrono_menu_grise.png)<br>**19. Sécurité en mouvement**<br>Courses grisées au-dessus de 5 km/h ; seul `RETOUR` reste actif. | ![Stop](FR_20_sous2_chrono_stop.png)<br>**20. Moto en mouvement (`STOP`)**<br>Exige l'arrêt complet (`0 km/h`) avant d'armer le départ. | ![Ready](FR_21_sous2_chrono_pret.png)<br>**21. Prêt au départ**<br>Le chronomètre démarre dès le premier mouvement de la moto. |

| Course 400m en direct | Résultat final 400m | Résultat final 0–100 km/h |
| :---: | :---: | :---: |
| ![Run 400m](FR_22_sous2_chrono_course_400m.png)<br>**22. Télémétrie 400m en direct**<br>Temps écoulé, distance parcourue et barre de progression. | ![Res 400m](FR_23_sous2_chrono_res_400m.png)<br>**23. Résultat final 400m**<br>Affiche le temps réalisé et la vitesse de passage. | ![Res 100](FR_24_sous2_chrono_res_100.png)<br>**24. Résultat final 0–100 km/h**<br>Affiche le temps d'accélération une fois la cible atteinte. |

## 4. Historique, Réglages & Calibration Vitesse (Page 3)

| Historique des 7 derniers pleins | Menu Options (Haut) | Menu Options (Bas) |
| :---: | :---: | :---: |
| ![History](FR_25_p3_historique.png)<br>**25. Historique des pleins**<br>Volume et consommation moyenne des 7 derniers pleins. | ![Menu Top](FR_26_sous3_menu_haut.png)<br>**26. Réglages (Options 1–5)**<br>Plein manuel, luminosité nuit, langue, capacité, unités. | ![Menu Bottom](FR_27_sous3_menu_bas.png)<br>**27. Réglages (Options 4–8)**<br>Calibration vitesse, reset total et quitter le menu. |

| Menu Options (verrouillé en roulant) | Édition d'un paramètre | Aperçu Luminosité Nuit |
| :---: | :---: | :---: |
| ![Menu Moving](FR_28_sous3_menu_roulant.png)<br>**28. Verrouillage en roulant**<br>Au-dessus de 5 km/h, options 2–7 grisées ; Plein Manuel et Quitter actifs. | ![Edit](FR_29_sous3_menu_edition.png)<br>**29. Mode édition actif**<br>Surlignage vert : clic court modifie, appui long valide. | ![Night](FR_30_sous3_luminosite_nuit.png)<br>**30. Luminosité nuit en direct**<br>Réglage de la luminosité minimale directement sur la Page 1. |

| Calib. Vitesse (Mode ROUTE) | Calib. Vitesse (Alerte OFFROAD) | Calib. Vitesse (Mesure 5s) |
| :---: | :---: | :---: |
| ![Cal Street](FR_31_sous3_calib_vit_street.png)<br>**31. Consignes de calibration**<br>Affiche le facteur actuel et confirme le mode `ROUTE`. | ![Cal Offroad](FR_32_sous3_calib_vit_offroad.png)<br>**32. Avertissement mode OFFROAD**<br>Bloque la calibration tant que le mode `OFFROAD` est actif. | ![Cal Measure](FR_33_sous3_calib_vit_mesure.png)<br>**33. Échantillonnage 5s**<br>Stabiliser à 100 km/h GPS et cliquer le bouton `ABS` au guidon. |

| Calibration confirmée | Calibration annulée (OFFROAD) | Confirmation Reset (NON) |
| :---: | :---: | :---: |
| ![Cal OK](FR_34_sous3_calib_vit_ok.png)<br>**34. Calibration enregistrée**<br>Affiche le nouveau facteur de correction avant retour Page 1. | ![Cal Cancel](FR_35_sous3_calib_vit_annule.png)<br>**35. Annulation auto OFFROAD**<br>Alerte 3s avec retour Page 1 si roulage en mode `OFFROAD`. | ![Reset No](FR_36_sous3_confirm_non.png)<br>**36. Confirmation de sécurité**<br>Positionné sur NON par défaut pour éviter tout effacement accidentel. |

| Confirmation Reset (OUI) | Reset Total effectué |
| :---: | :---: |
| ![Reset Yes](FR_37_sous3_confirm_oui.png)<br>**37. Confirmer l'effacement**<br>OUI en rouge pour réinitialiser réglages et calibrations. | ![Reset Done](FR_38_sous3_reset_effectue.png)<br>**38. Réinitialisation terminée**<br>Restaure les valeurs d'usine, vitesse et injecteur. |

---

## Bonus : Unités Impériales US (`GAL` / `MPG` / `MPH`)

| Jauge Carburant (Gallons) | Sous-page 1 : Vitesse (`MPH` / `mi`) | Consommation (`MPG`) & Autonomie (`mi`) |
| :---: | :---: | :---: |
| ![Imp Gauge](EN_IMP_01_p1_jauge_imp.png)<br>**Jauge en Gallons US**<br>Affiche la capacité et le carburant restant en Gallons US. | ![Imp Speed](EN_IMP_02_sous1_vitesse_imp.png)<br>**Sous-page Vitesse Impériale**<br>Affichage géant en `MPH` et autonomie en miles. | ![Imp Conso](EN_IMP_03_p2_conso_imp.png)<br>**Consommation Impériale**<br>Affiche instantanée/moyenne en MPG et autonomie en miles. |

| Chrono (`0–60 MPH` / `1/4 Mile`) | Calib. Vitesse (`60 MPH` GPS) | Calibration confirmée (`MPH`) |
| :---: | :---: | :---: |
| ![Imp Chrono](EN_IMP_04_sous2_chrono_imp.png)<br>**Chrono Impérial**<br>Bascule les cibles sur 0–60 MPH et 1/4 Mile (1320 ft). | ![Imp Cal Run](EN_IMP_05_sous3_calib_mesure_imp.png)<br>**Calibration Vitesse Impériale**<br>Mesure 5s à 60 MPH GPS via le bouton `ABS` au guidon. | ![Imp Cal OK](EN_IMP_06_sous3_calib_ok_imp.png)<br>**Calibration Impériale OK**<br>Confirme le facteur de correction et revient à la Page 1. |