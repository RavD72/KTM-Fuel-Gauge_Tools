# Interfaccia Utente — Italiano (38 Schermate + Bonus Imperiale US)

[← Torna alla pagina principale](../../README.md)

## 1. Avvio, Aggiornamento Wi-Fi OTA e Rifornimento Iniziale

| Conto alla rovescia OTA | Modalità Aggiornamento Wi-Fi | Ricezione Firmware |
| :---: | :---: | :---: |
| ![Boot OTA](IT_01_boot_ota_countdown.png)<br>**01. Conto alla rovescia avvio**<br>Tenere premuto 3s all'accensione per entrare in modalità OTA. | ![Mode OTA](IT_02_mode_ota.png)<br>**02. Hotspot Wi-Fi attivo**<br>Mostra SSID univoco, password generata e URL locale. | ![Recv OTA](IT_03_ota_reception.png)<br>**03. Caricamento Firmware**<br>Stato in tempo reale durante l'invio del file `.bin`. |

| Schermata iniziale | Rilevamento automatico rifornimento |
| :---: | :---: |
| ![Splash](IT_04_splash.png)<br>**04. Schermata di avvio**<br>Inizializzazione bus CAN all'accensione quadro (`v7.0`). | ![Refuel Prompt](IT_05_ajout_essence.png)<br>**05. Richiesta rifornimento**<br>Appare all'avvio uscendo dalla riserva (timer 60s). |

## 2. Livello Carburante e Sottopagina Velocità (Pagina 1)

| Serbatoio pieno (8.2 L) | Livello intermedio (5.2 L) | Modo Attesa e Avviso Sensore |
| :---: | :---: | :---: |
| ![Full](IT_06_p1_jauge_pleine.png)<br>**06. Livello normale**<br>Mostra litri residui, percentuale e barra verde. | ![Mid](IT_07_p1_jauge_milieu.png)<br>**07. Livello intermedio**<br>Monitoraggio in tempo reale tramite impulsi iniettore ECU. | ![Standby](IT_08_p1_jauge_attente.png)<br>**08. Attesa sensore riserva**<br>Congela a 2.8 L in giallo finché non scatta il sensore. |

| Riserva attiva (1.8 L) | Guasto Bus CAN | Sottopagina 1: Velocità + Autonomia |
| :---: | :---: | :---: |
| ![Reserve](IT_09_p1_jauge_reserve.png)<br>**09. Riserva carburante**<br>Diventa rosso con avviso lampeggiante sotto 2.7 L. | ![CAN Fault](IT_10_p1_defaut_can.png)<br>**10. Perdita comunicazione CAN**<br>Avviso dopo 5s di silenzio con ultimo livello noto. | ![Speed Range](IT_11_sous1_vitesse_auto.png)<br>**11. Velocità gigante e Autonomia**<br>Pressione lunga 2s su Pag. 1. Mostra autonomia se pieno 100 %. |

| Sottopagina 1: Solo Velocità |
| :---: |
| ![Speed Only](IT_12_sous1_vitesse_seule.png)<br>**12. Velocità gigante (Pieno parziale)**<br>Nasconde l'autonomia stimata se il pieno non era al 100 %. |

## 3. Consumo, Autonomia e Cronometro (Pagina 2)

| Consumo in marcia (L/100) | Consumo al minimo (L/h) | Motore spento / CAN OFF |
| :---: | :---: | :---: |
| ![Conso](IT_13_p2_conso_route.png)<br>**13. Consumo in movimento**<br>Istantaneo (L/100), medio 1 min e autonomia stimata. | ![Idle](IT_14_p2_conso_ralenti.png)<br>**14. Consumo al minimo**<br>Passa automaticamente a L/h sotto i 3 km/h. | ![Off](IT_15_p2_conso_off.png)<br>**15. Motore fermo**<br>Mostra `---` quando i giri sono inferiori a 400 RPM. |

| Notifica a piè di pagina | Azzeramento consumo medio | Menu Cronometro (da fermo) |
| :---: | :---: | :---: |
| ![Notif](IT_16_p2_conso_notif.png)<br>**16. Conferma azione**<br>Avviso temporaneo per rifornimento o calibrazione riserva. | ![Reset Avg](IT_17_p2_reset_moy.png)<br>**17. Azzeramento media**<br>Premere 2s su Pagina 2 per azzerare la media 1 min. | ![Chrono Menu](IT_18_sous2_chrono_menu.png)<br>**18. Scelta prova**<br>Premere 5s da fermo (`<= 5 km/h`) per 0–100 o 400m. |

| Menu Cronometro (bloccato in marcia) | Arresto richiesto (`STOP`) | Cronometro armato (`PRONTO!`) |
| :---: | :---: | :---: |
| ![Chrono Gray](IT_19_sous2_chrono_menu_grise.png)<br>**19. Blocco di sicurezza in marcia**<br>Prove in grigio oltre 5 km/h; solo `INDIETRO` resta attivo. | ![Stop](IT_20_sous2_chrono_stop.png)<br>**20. Moto in movimento (`STOP`)**<br>Richiede l'arresto completo (`0 km/h`) per armare la partenza. | ![Ready](IT_21_sous2_chrono_pret.png)<br>**21. Pronto al via**<br>Il cronometro parte automaticamente appena la moto si muove. |

| Corsa 400m in diretta | Risultato finale 400m | Risultato finale 0–100 km/h |
| :---: | :---: | :---: |
| ![Run 400m](IT_22_sous2_chrono_course_400m.png)<br>**22. Telemetria 400m live**<br>Tempo trascorso, distanza e barra di avanzamento. | ![Res 400m](IT_23_sous2_chrono_res_400m.png)<br>**23. Risultato finale 400m**<br>Mostra tempo impiegato e velocità d'uscita. | ![Res 100](IT_24_sous2_chrono_res_100.png)<br>**24. Risultato finale 0–100 km/h**<br>Mostra il tempo di accelerazione al raggiungimento target. |

## 4. Cronologia, Opzioni e Calibrazione Velocità (Pagina 3)

| Cronologia ultimi 7 rifornimenti | Menu Opzioni (Alto) | Menu Opzioni (Basso) |
| :---: | :---: | :---: |
| ![History](IT_25_p3_historique.png)<br>**25. Cronologia rifornimenti**<br>Volume e consumo medio degli ultimi 7 pieni. | ![Menu Top](IT_26_sous3_menu_haut.png)<br>**26. Opzioni (1–5)**<br>Pieno manuale, luce notte, lingua, capacità, unità. | ![Menu Bottom](IT_27_sous3_menu_bas.png)<br>**27. Opzioni (4–8)**<br>Calibrazione velocità, reset totale ed esci menu. |

| Opzioni (bloccate in marcia) | Modifica parametro attiva | Anteprima Luce Notte |
| :---: | :---: | :---: |
| ![Menu Moving](IT_28_sous3_menu_roulant.png)<br>**28. Sicurezza in marcia**<br>Oltre 5 km/h, opzioni 2–7 in grigio; Pieno e Esci attivi. | ![Edit](IT_29_sous3_menu_edition.png)<br>**29. Modalità modifica**<br>Evidenziato in verde: clic breve cambia, lungo salva. | ![Night](IT_30_sous3_luminosite_nuit.png)<br>**30. Luminosità notte live**<br>Regola la luminosità minima notturna direttamente su Pag. 1. |

| Calib. Velocità (Modo STREET) | Calib. Velocità (Avviso OFFROAD) | Calib. Velocità (Misura 5s) |
| :---: | :---: | :---: |
| ![Cal Street](IT_31_sous3_calib_vit_street.png)<br>**31. Istruzioni calibrazione**<br>Mostra fattore attuale e conferma modo `STREET` attivo. | ![Cal Offroad](IT_32_sous3_calib_vit_offroad.png)<br>**32. Avviso modo OFFROAD**<br>Blocca la calibrazione finché è attivo il modo `OFFROAD`. | ![Cal Measure](IT_33_sous3_calib_vit_mesure.png)<br>**33. Campionamento 5s**<br>Stabilizzare a 100 km/h GPS e premere tasto `ABS` sul manubrio. |

| Calibrazione confermata | Calibrazione annullata (OFFROAD) | Conferma Reset (NO) |
| :---: | :---: | :---: |
| ![Cal OK](IT_34_sous3_calib_vit_ok.png)<br>**34. Calibrazione salvata**<br>Mostra il nuovo fattore di correzione prima di tornare a Pag. 1. | ![Cal Cancel](IT_35_sous3_calib_vit_annule.png)<br>**35. Annullamento auto OFFROAD**<br>Avviso 3s e ritorno a Pag. 1 se si guida in modo `OFFROAD`. | ![Reset No](IT_36_sous3_confirm_non.png)<br>**36. Conferma di sicurezza**<br>Preimpostato su NO per evitare cancellazioni accidentali. |

| Conferma Reset (SI) | Reset Totale completato |
| :---: | :---: |
| ![Reset Yes](IT_37_sous3_confirm_oui.png)<br>**37. Conferma cancellazione**<br>SI in rosso per azzerare impostazioni e calibrazioni. | ![Reset Done](IT_38_sous3_reset_effectue.png)<br>**38. Reset completato**<br>Ripristina impostazioni di fabbrica, velocità e iniettore. |