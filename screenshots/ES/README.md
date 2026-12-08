# Interfaz de Usuario — Español (38 Pantallas + Bonus Imperial US)

[← Volver al inicio del proyecto](../../README.md)

## 1. Arranque, Actualización Wi-Fi OTA y Repostaje Inicial

| Cuenta atrás OTA al inicio | Modo Actualización Wi-Fi | Recibiendo Firmware |
| :---: | :---: | :---: |
| ![Boot OTA](ES_01_boot_ota_countdown.png)<br>**01. Cuenta atrás al encender**<br>Mantener pulsado 3s al dar contacto para entrar en modo OTA. | ![Mode OTA](ES_02_mode_ota.png)<br>**02. Punto de acceso Wi-Fi**<br>Muestra el SSID único, contraseña generada y URL local. | ![Recv OTA](ES_03_ota_reception.png)<br>**03. Subiendo Firmware**<br>Estado en vivo durante la carga del archivo `.bin`. |

| Pantalla de bienvenida | Detección automática de repostaje |
| :---: | :---: |
| ![Splash](ES_04_splash.png)<br>**04. Pantalla de inicio**<br>Inicialización del bus CAN al dar contacto (`v7.0`). | ![Refuel Prompt](ES_05_ajout_essence.png)<br>**05. Pregunta de repostaje**<br>Aparece al arrancar tras salir de reserva (temporizador 60s). |

## 2. Nivel de Combustible y Subpágina Velocidad (Página 1)

| Depósito lleno (8.2 L) | Nivel intermedio (5.2 L) | Modo Espera y Alerta Sensor |
| :---: | :---: | :---: |
| ![Full](ES_06_p1_jauge_pleine.png)<br>**06. Nivel normal**<br>Muestra litros restantes, porcentaje y barra verde. | ![Mid](ES_07_p1_jauge_milieu.png)<br>**07. Nivel intermedio**<br>Seguimiento en tiempo real mediante pulso de inyección ECU. | ![Standby](ES_08_p1_jauge_attente.png)<br>**08. Espera de reserva**<br>Se congela en 2.8 L en amarillo hasta que actúa el sensor. |

| Reserva activa (1.8 L) | Fallo Bus CAN | Subpágina 1: Velocidad + Autonomía |
| :---: | :---: | :---: |
| ![Reserve](ES_09_p1_jauge_reserve.png)<br>**09. Reserva de combustible**<br>Cambia a rojo con aviso parpadeante bajo 2.7 L. | ![CAN Fault](ES_10_p1_defaut_can.png)<br>**10. Pérdida comunicación CAN**<br>Alerta tras 5s sin señal mostrando el último nivel conocido. | ![Speed Range](ES_11_sous1_vitesse_auto.png)<br>**11. Velocidad gigante y Autonomía**<br>Pulsación larga 2s en Pág. 1. Muestra autonomía si lleno 100 %. |

| Subpágina 1: Solo Velocidad |
| :---: |
| ![Speed Only](ES_12_sous1_vitesse_seule.png)<br>**12. Velocidad gigante (Llenado parcial)**<br>Oculta la autonomía estimada si no se llenó al 100 %. |

## 3. Consumo, Autonomía y Cronómetro (Página 2)

| Consumo en marcha (L/100) | Consumo al ralentí (L/h) | Motor apagado / CAN OFF |
| :---: | :---: | :---: |
| ![Conso](ES_13_p2_conso_route.png)<br>**13. Consumo en movimiento**<br>Instantáneo (L/100), promedio 1 min y autonomía estimada. | ![Idle](ES_14_p2_conso_ralenti.png)<br>**14. Consumo al ralentí**<br>Cambia automáticamente a L/h por debajo de 3 km/h. | ![Off](ES_15_p2_conso_off.png)<br>**15. Motor detenido**<br>Muestra `---` cuando las RPM son inferiores a 400. |

| Notificación inferior | Reinicio de consumo medio | Menú Cronómetro (detenido) |
| :---: | :---: | :---: |
| ![Notif](ES_16_p2_conso_notif.png)<br>**16. Confirmación de acción**<br>Aviso temporal confirmando repostaje o calibración. | ![Reset Avg](ES_17_p2_reset_moy.png)<br>**17. Reinicio promedio**<br>Pulsar 2s en Página 2 para poner a cero el promedio 1 min. | ![Chrono Menu](ES_18_sous2_chrono_menu.png)<br>**18. Selección de prueba**<br>Pulsar 5s detenido (`<= 5 km/h`) para elegir 0-100 o 400m. |

| Menú Cronómetro (bloqueado en marcha) | Detención requerida (`STOP`) | Cronómetro armado (`LISTO!`) |
| :---: | :---: | :---: |
| ![Chrono Gray](ES_19_sous2_chrono_menu_grise.png)<br>**19. Bloqueo en movimiento**<br>Pruebas en gris sobre 5 km/h; solo `VOLVER` permanece activo. | ![Stop](ES_20_sous2_chrono_stop.png)<br>**20. Moto en movimiento (`STOP`)**<br>Requiere detención total (`0 km/h`) para armar la salida. | ![Ready](ES_21_sous2_chrono_pret.png)<br>**21. Listo para salir**<br>El cronómetro inicia automáticamente al mover la moto. |

| Carrera 400m en vivo | Resultado final 400m | Resultado final 0–100 km/h |
| :---: | :---: | :---: |
| ![Run 400m](ES_22_sous2_chrono_course_400m.png)<br>**22. Telemetría 400m en vivo**<br>Tiempo transcurrido, distancia y barra de progreso. | ![Res 400m](ES_23_sous2_chrono_res_400m.png)<br>**23. Resultado final 400m**<br>Muestra el tiempo total y velocidad final. | ![Res 100](ES_24_sous2_chrono_res_100.png)<br>**24. Resultado final 0–100 km/h**<br>Muestra el tiempo de aceleración al alcanzar la meta. |

## 4. Historial, Opciones y Calibración de Velocidad (Página 3)

| Historial últimos 7 repostajes | Menú Opciones (Superior) | Menú Opciones (Inferior) |
| :---: | :---: | :---: |
| ![History](ES_25_p3_historique.png)<br>**25. Historial de repostajes**<br>Volumen y consumo promedio de los últimos 7 llenados. | ![Menu Top](ES_26_sous3_menu_haut.png)<br>**26. Opciones (1–5)**<br>Llenado manual, luz noche, idioma, capacidad, unidades. | ![Menu Bottom](ES_27_sous3_menu_bas.png)<br>**27. Opciones (4–8)**<br>Calibración velocidad, reset total y salir del menú. |

| Opciones (bloqueado en marcha) | Edición de parámetro | Vista previa Luz Noche |
| :---: | :---: | :---: |
| ![Menu Moving](ES_28_sous3_menu_roulant.png)<br>**28. Seguridad en marcha**<br>Sobre 5 km/h, opciones 2–7 en gris; Llenado y Salir activos. | ![Edit](ES_29_sous3_menu_edition.png)<br>**29. Modo edición activo**<br>Resaltado verde: clic corto cambia, largo guarda. | ![Night](ES_30_sous3_luminosite_nuit.png)<br>**30. Brillo nocturno en vivo**<br>Ajusta el brillo mínimo nocturno directamente en Página 1. |

| Calib. Velocidad (Modo ROAD) | Calib. Velocidad (Alerta OFFROAD) | Calib. Velocidad (Medición 5s) |
| :---: | :---: | :---: |
| ![Cal Street](ES_31_sous3_calib_vit_street.png)<br>**31. Instrucciones calibración**<br>Muestra factor actual y confirma modo `ROAD` activo. | ![Cal Offroad](ES_32_sous3_calib_vit_offroad.png)<br>**32. Aviso modo OFFROAD**<br>Bloquea la calibración mientras el modo `OFFROAD` esté activo. | ![Cal Measure](ES_33_sous3_calib_vit_mesure.png)<br>**33. Muestreo de 5 segundos**<br>Estabilizar a 100 km/h GPS y pulsar botón `ABS` del manillar. |

| Calibración confirmada | Calibración cancelada (OFFROAD) | Confirmación Reset (NO) |
| :---: | :---: | :---: |
| ![Cal OK](ES_34_sous3_calib_vit_ok.png)<br>**34. Calibración guardada**<br>Muestra el nuevo factor de corrección antes de volver a Pág. 1. | ![Cal Cancel](ES_35_sous3_calib_vit_annule.png)<br>**35. Cancelación auto OFFROAD**<br>Alerta de 3s y retorno a Pág. 1 si circula en modo `OFFROAD`. | ![Reset No](ES_36_sous3_confirm_non.png)<br>**36. Confirmación de seguridad**<br>Por defecto en NO para evitar borrados accidentales. |

| Confirmación Reset (SI) | Reset Total completado |
| :---: | :---: |
| ![Reset Yes](ES_37_sous3_confirm_oui.png)<br>**37. Confirmar borrado**<br>SI en rojo para borrar ajustes y calibraciones. | ![Reset Done](ES_38_sous3_reset_effectue.png)<br>**38. Reinicio completado**<br>Restaura valores de fábrica, velocidad e inyector. |