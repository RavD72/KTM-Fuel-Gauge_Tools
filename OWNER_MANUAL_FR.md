# Jauge d'essence KTM — Manuel du propriétaire

**Micrologiciel v7.3 · Skynette RvD**

[English](OWNER_MANUAL_EN.md)

> Les images d'écran de ce manuel sont des simulations faites à partir du micrologiciel. Les valeurs montrées (par exemple 5,4 L et 60 %) sont des exemples seulement. Votre jauge affiche les vraies valeurs de votre moto.

## 1. Présentation

Votre KTM en sait déjà beaucoup. Elle ne vous dit juste pas, en chiffres clairs, combien d'essence il reste pour vrai. Cette jauge le fait.

<img src="screenshots/product-studio.webp" alt="Jauge d'essence KTM et convertisseur" width="640">

Un seul connecteur. Aucun bouton à ajouter, aucune application de téléphone à ouvrir, aucun compte. Vous contrôlez la jauge avec le bouton ABS déjà sur votre guidon, et l'écran couleur se lit d'un coup d'œil, avec ou sans lunettes.

<img src="screenshots/product-installed.webp" alt="Jauge d'essence KTM installée au-dessus de l'écran de la moto" width="640">

Ce qu'elle vous donne, y compris une capacité de réservoir ajustable si vous installez un réservoir plus gros (par exemple un réservoir Acerbis plus gros) : réglez la nouvelle capacité dans le menu (TankCap) et recalibrez.

- **La quantité d'essence en chiffres** — litres ou gallons, pourcentage et une grosse barre, au lieu de deviner avec des blocs.
- **Un vrai avertissement de réserve** à 2,7 L, confirmé par la moto elle-même, qui reste allumé jusqu'au remplissage.
- **L'autonomie estimée**, la consommation instantanée et moyenne, et l'historique de vos derniers pleins.
- **Un avertissement de batterie faible** — une icône batterie rouge apparaît seulement quand le voltage est vraiment bas. Rien ne s'affiche quand tout va bien, la page 1 reste propre.
- **Un chrono de performance** — 0–100 km/h (0–60 mph) et 400 m (quart de mille), armé à l'arrêt et démarré automatiquement quand la moto bouge.
- **Cinq langues** — français, anglais, espagnol, allemand et italien — et unités métriques ou impériales.
- **Des mises à jour Wi-Fi depuis la jauge elle-même**, moteur arrêté, plus un mode de mise à jour de secours automatique si la jauge n'arrive pas à démarrer trois fois de suite. Vos réglages et votre calibration sont conservés lors des mises à jour.
- **Elle apprend votre moto.** Faites le plein, roulez, et la jauge raffine sa calibration à partir de vos vrais pleins et du signal de réserve de la moto. Vous n'avez jamais à l'ouvrir.

Si vous ne faites rien du tout, la jauge montre simplement votre quantité d'essence. Tout le reste est là quand vous le voulez.

## 2. Installation

1. Coupez le contact (**OFF**) avant de brancher ou débrancher quoi que ce soit.
2. Installez l'écran où vous pouvez le lire sans quitter la route des yeux longtemps, normalement au-dessus de l'écran de la moto. Passez le câble pour qu'il ne soit pas pincé par la direction, tiré au braquage maximum, ou frotté par un bord coupant. Tournez le guidon complètement à gauche et à droite et revérifiez le câble.
3. Branchez le connecteur unique jusqu'au fond. Ce seul connecteur apporte l'alimentation et les données de la moto que la jauge écoute. La jauge écoute seulement; elle ne change rien au fonctionnement de la moto.
4. Mettez le contact. La jauge montre un écran de démarrage, puis la page 1, la quantité d'essence.

### Le bouton ABS et MENU

En **mode Route (STREET)**, le bouton ABS du guidon sert aussi de bouton pour la jauge :

- **Clic court** (appuyer et relâcher) : page suivante, ou déplacer la sélection dans un menu.
- **Appui long** (tenir environ 1,5 seconde ou plus) : confirmer, ouvrir ou revenir, selon l'écran. Chaque section ci-dessous dit exactement ce que l'appui long y fait.

À la page 1, le mot **MENU** vous dit dans quel mode vous êtes :

- **MENU en vert** — mode Route. Le bouton ABS contrôle la jauge.
- **MENU en rouge, barré** — mode Offroad. Le bouton ABS appartient de nouveau à la moto, alors la jauge se verrouille à la page 1, quantité d'essence seulement, et ferme tout menu ouvert. C'est voulu : en hors-route, rien ne doit vous distraire ni se battre avec la moto pour son propre bouton. Revenez en mode Route et les fonctions de la jauge reviennent.

Une exception : si un chrono est déjà en cours quand vous passez en Offroad, la course se termine et montre son résultat 3 secondes, puis la jauge revient à la page 1 avec MENU rouge barré.

Si vous ne faites rien, la jauge reste sur la page où vous l'avez laissée et continue de mettre ses valeurs à jour.

## 3. Page 1 — Quantité d'essence

<img src="screenshots/01-page1-quantity-fr.png" alt="Exemple page 1 quantité d'essence" width="360">

La page 1 est l'écran principal. Elle montre :

- Une grosse barre verticale. La partie rouge en bas est la zone de réserve; la partie verte est l'essence au-dessus de la réserve.
- La quantité en gros chiffres, en litres ou en gallons, avec le pourcentage en dessous.
- **MENU** en vert ou en rouge barré, comme expliqué ci-dessus.
- Le rappel d'essence, 91 octane.

Un clic court passe à la page 2. Les pages vont 1 → 2 → 3 → 1.

### Réserve

<img src="screenshots/02-page1-reserve-fr.png" alt="Exemple page 1 en réserve" width="360">

Quand la moto elle-même signale la réserve (2,7 L), la jauge le confirme par des lectures répétées, recalibre le niveau à 2,7 L, et l'avertissement **RESERVE** reste allumé pour le reste de ce plein. Il ne clignote pas dans les courbes ni dans les pentes. Faites le plein et l'avertissement s'efface. Si vous l'ignorez, la quantité continue de descendre à partir de 2,7 L — prévoyez votre arrêt.

### Icône de batterie faible

<img src="screenshots/11-page1-low-battery-fr.png" alt="Page 1 avec icône batterie rouge à droite de MENU" width="360">

Une **icône batterie rouge**, à droite de MENU, apparaît seulement quand le voltage mesuré est bas :

- **Sous 12,0 V moteur arrêté** — la batterie elle-même est faible. Rechargez-la ou faites-la tester avant qu'elle vous laisse en plan.
- **Sous 12,7 V moteur en marche au-dessus de 1000 tr/min** — le système de charge ne fournit pas assez. Faites vérifier le système de charge.

Entre 400 et 1000 tr/min, le moteur est considéré en démarrage, donc aucun avertissement pendant le coup de démarreur. Si le voltage ne peut pas être lu, aucune icône ne s'affiche — la jauge n'invente jamais un voltage. Quand le voltage revient à la normale, l'icône disparaît toute seule. L'icône est un avertissement seulement; elle n'arrête ni la moto ni la jauge.

### Bandeaux SONDE et ATTENTE

- **SONDE** — le signal de niveau d'essence de la moto est devenu muet alors que le reste des données arrive encore. La jauge continue de montrer sa quantité calculée. Si ce bandeau reste allumé sortie après sortie, faites vérifier le connecteur et le câblage.
- **ATTENTE** — le calcul de la jauge a atteint la zone de réserve, mais la moto n'a pas encore signalé la réserve. La quantité affichée est tenue à 2,8 L, juste au-dessus de la réserve, et la jauge croit la moto : quand la moto signale la réserve, le niveau est mis à 2,7 L et l'avertissement RESERVE prend le relais. Si vous roulez très loin en ATTENTE sans signal de réserve, quelque chose ne va pas avec la sonde — faites le plein et faites-la vérifier.

Si vous ne faites rien, ces bandeaux restent simplement jusqu'à ce que leur condition disparaisse.

### Question après un remplissage

Quand la jauge détecte que de l'essence a été ajoutée, elle peut demander **AJOUT ESSENCE ?** avec trois choix : plein, partiel ou ignorer. Les clics courts déplacent le choix; un appui long confirme. Si vous ne faites rien, la question s'ignore toute seule après 60 secondes et la jauge continue avec sa propre détection. Répondre honnêtement — surtout un plein complet — aide la jauge à apprendre votre moto plus vite.

## 4. Sous-page vitesse et autonomie

<img src="screenshots/03-speed-subpage-fr.png" alt="Exemple sous-page vitesse" width="360">

Depuis la page 1, un appui long ouvre la sous-page vitesse quand aucune alerte n'est active. Elle montre votre vitesse actuelle en gros chiffres et, en bas dans un cadre cyan, l'**autonomie estimée** restante — la distance que l'essence dans le réservoir devrait vous permettre de faire à votre consommation récente. Le cadre d'autonomie apparaît seulement quand la jauge a une référence de plein valide; s'il est absent, le bas de l'écran reste vide plutôt que de montrer un chiffre inventé.

Un appui long d'environ 2 secondes revient à la quantité d'essence. Si vous ne faites rien, la vitesse et l'autonomie continuent de se mettre à jour en roulant. En mode Offroad, cette sous-page est fermée et la quantité page 1 s'affiche à la place.

## 5. Page 2 — Consommation

<img src="screenshots/04-page2-consumption-fr.png" alt="Exemple page 2 consommation" width="360">

Un clic court depuis la page 1 vous amène ici. La page 2 montre :

- La consommation **INSTANTANEE** en haut — ce que le moteur utilise en ce moment. En roulant, elle est montrée par distance (L/100 km ou MPG); à l'arrêt moteur en marche, par heure. Moteur arrêté, elle montre des tirets, pas un faux chiffre.
- La consommation **MOYENNE** — votre moyenne en cours. Elle survit aux cycles de contact jusqu'à ce que vous la remettiez à zéro.
- L'**AUTONOMIE ESTIMEE** et l'essence **Utilise** depuis le dernier plein.

Pour remettre la moyenne à zéro : à la page 2, appuyez et **tenez 5 secondes**. Un écran de confirmation apparaît avec **NON** sélectionné par défaut, donc un maintien accidentel n'efface rien. Clic court pour passer entre NON et OUI; appui long pour confirmer. Si vous ne faites rien pendant 10 secondes, la confirmation se ferme et la moyenne est conservée.

## 6. Chrono de performance

<img src="screenshots/05-chrono-menu-fr.png" alt="Exemple menu chrono" width="360">

À la page 2, appuyez sur le bouton ABS et **relâchez-le après environ 2 secondes** (avant 5 secondes). Le menu chrono s'ouvre avec deux courses et un retour :

- **0–100 km/h** (0–60 mph en unités impériales)
- **400 m départ arrêté** (quart de mille en unités impériales), avec vitesse au passage
- **RETOUR** à la page 2

Les clics courts déplacent la sélection; un appui long confirme. Le menu chrono s'ouvre seulement à basse vitesse, et si vous ne faites rien pendant 10 secondes, il se ferme tout seul et rien n'est lancé.

<img src="screenshots/06-chrono-ready-fr.png" alt="Exemple chrono prêt" width="360">

Une fois la course choisie, arrêtez-vous complètement. L'écran montre **PRET !** et le chrono s'arme tout seul. Il démarre automatiquement dès que la moto bouge — aucun bouton à presser au départ.

<img src="screenshots/07-chrono-result-fr.png" alt="Exemple résultat chrono" width="360">

À la vitesse ou à la distance cible, le résultat final s'affiche : le temps, et pour la course de distance, la vitesse à l'arrivée. Un clic court réarme pour une autre course; un appui long revient au menu chrono. En mode Route, le résultat reste à l'écran jusqu'à ce que vous le quittiez. Utilisez le chrono seulement où c'est légal et sécuritaire.

## 7. Page 3 — Historique

<img src="screenshots/08-page3-history-fr.png" alt="Exemple page 3 historique" width="360">

Un clic court depuis la page 2 vous amène ici. La page 3 liste vos pleins récents, le plus récent en premier : la consommation de ce plein et l'essence utilisée. Jusqu'à 7 pleins sont conservés. Les lignes vides veulent simplement dire que ces pleins n'ont pas encore eu lieu.

Depuis la page 3, un **appui long ouvre le menu des réglages** (section suivante). Un clic court revient à la page 1. Si vous ne faites rien, l'historique reste à l'écran.

## 8. Menu des réglages — 9 options

<img src="screenshots/09-menu-9-options-fr.png" alt="Menu des réglages, option 8 Maj OTA WiFi sélectionnée, option 9 Quitter Menu" width="360">

Ouvrez le menu depuis la page 3 par un appui long. Cinq options sont visibles à la fois; les clics courts déplacent la sélection et la liste défile, en bouclant de l'option 9 à l'option 1. Un appui long confirme l'option surlignée. Les petites lignes sous la liste montrent des informations injecteur et sonde et la lecture du capteur de lumière — utiles pour le support, rien à ajuster pour vous.

Les 9 options :

1. **Plein Manuel** — dites à la jauge ce que vous venez de faire à la pompe : plein 100 %, partiel ou ignorer. Clics courts pour changer le choix, appui long pour confirmer.
2. **Lum. Nuit** — luminosité minimum de l'écran la nuit, en pourcentage. L'écran suit sinon la lumière ambiante. Les clics courts ajoutent 2 % (retour au début après 70 %); appui long pour sauvegarder.
3. **Langue** — français, anglais, espagnol, allemand, italien. Clics courts pour défiler; appui long pour sauvegarder. Le menu se redessine dans la nouvelle langue.
4. **Capac.** — capacité du réservoir, 9,0 à 18,0 L (ou gallons). Si vous remplacez le réservoir par un plus gros (par exemple un réservoir Acerbis plus gros), ajustez ce réglage de capacité à la nouvelle taille du réservoir, puis recalibrez. Les clics courts ajoutent 0,5 L (0,1 gal); appui long pour sauvegarder. Réglez-la une fois à la vraie capacité de votre réservoir.
5. **Unites** — métrique ou impérial. Ça change ensemble litres/gallons, km/milles, L/100 km/MPG et les cibles du chrono.
6. **Calib. Vit.** — calibrer la lecture de vitesse contre un GPS. Le mode Route est requis. Roulez à la vitesse cible GPS montrée à l'écran, tenez-la stable et cliquez le bouton ABS; la jauge mesure quelques secondes et rapporte OK ou hors plage (correction valide 0,75 à 1,25). Un appui long annule. Ne calibrez jamais dans le trafic — utilisez un bout de route tranquille et légal, ou passez votre tour : la lecture d'usine est déjà proche.
7. **Reset Total** — efface les réglages, la calibration injecteur et l'historique. Un écran de confirmation apparaît avec **NON** sélectionné par défaut. Clic court pour passer à OUI; appui long pour confirmer. Aucun retour en arrière. Si vous ne faites rien pendant 10 secondes, la confirmation se ferme et rien n'est effacé.
8. **Maj OTA WiFi** — démarrer une mise à jour Wi-Fi du micrologiciel. Voir section 9.
9. **Quitter Menu** — quitter le menu et revenir aux pages normales.

Pendant que la moto roule, les options 2 à 8 sont montrées désactivées et ne peuvent pas être confirmées — les réglages et les mises à jour sont pour une moto arrêtée. Si vous ouvrez le menu et ne faites rien pendant 10 secondes, il se ferme tout seul sans rien changer.

<img src="screenshots/10-confirmation-reset-fr.png" alt="Exemple écran de confirmation avec NON sélectionné" width="360">

## 9. Mise à jour Wi-Fi (OTA)

Les mises à jour sont gratuites et conservent vos réglages, votre calibration et votre historique. Il vous faut d'abord le fichier `.bin` de mise à jour téléchargé sur votre téléphone ou votre ordinateur, depuis la page des versions du projet sur GitHub.

**Règle de sécurité : le moteur doit être arrêté.** La jauge l'impose elle-même.

1. Arrêtez-vous, mettez la moto en mode Route, contact **mis**, moteur **arrêté**.
2. Allez à la page 3, appui long pour ouvrir le menu, sélectionnez **8. Maj OTA WiFi**, appui long pour confirmer.
3. L'écran montre **VERIF. MOTEUR** pendant que la jauge vérifie, à partir des données de la moto elle-même, que le régime moteur est sous 400 tr/min et la vitesse à zéro, continuellement pendant 5 secondes. Ça prend quelques secondes.
   - Si le moteur tourne, l'écran montre **MOTEUR EN MARCHE** et la mise à jour est refusée. La jauge redémarre normalement. Arrêtez le moteur et réessayez.
   - Si la moto ne répond pas, l'écran montre **ATTENTE DU CAN** et la mise à jour est refusée. Vérifiez que le contact est mis et le connecteur bien enfoncé, puis réessayez.
4. Quand la vérification passe, l'écran montre **MODE UPDATE** avec trois étapes : le nom du réseau Wi-Fi (il ressemble à `FuelGauge-XXXXXX`), l'adresse `http://192.168.4.1`, et un avertissement de garder le contact mis.
5. Sur votre téléphone, joignez ce réseau Wi-Fi. Il n'a pas de mot de passe et pas d'Internet — c'est normal; votre téléphone peut vous avertir, restez connecté quand même. Ouvrez ensuite `http://192.168.4.1` dans le navigateur.
6. Choisissez le fichier `.bin` et touchez **ENVOYER**. Une barre de progression montre le transfert. Gardez le contact mis et ne roulez pas.
7. Quand l'écran et la page disent que c'est terminé, la jauge redémarre toute seule dans la nouvelle version, de retour à la page 1. Rejoignez votre Wi-Fi normal sur votre téléphone.

Sorties, si vous changez d'idée :

- Touchez **ANNULER** sur la page web de mise à jour. La jauge redémarre normalement.
- Coupez le contact et remettez-le. La jauge redémarre normalement.
- Ne faites rien : après 5 minutes sans activité, la jauge redémarre normalement toute seule.

Un fichier invalide ou mauvais est refusé avec un message d'erreur et la jauge garde sa version actuelle. Ne coupez jamais le contact pendant que la barre de progression avance.

## 10. Mise à jour de secours automatique

Si la jauge plante un jour à répétition — trois redémarrages anormaux de suite, sans atteindre 5 minutes de fonctionnement stable — elle se protège : au démarrage suivant, elle va directement en mode mise à jour, avec la même vérification moteur arrêté, le même réseau Wi-Fi, la même page web et le même bouton ANNULER qu'à la section 9. Aucun appui de bouton requis, aucun outil requis.

L'usage normal ne déclenche jamais ça. Les cycles courts de contact ne comptent pas. Un seul plantage isolé ne mène pas au secours non plus : après 5 minutes de fonctionnement stable, le compteur est effacé.

Si vous voyez un jour le mode mise à jour apparaître tout seul :

- Pour réparer la jauge, envoyez le fichier `.bin` le plus récent exactement comme à la section 9, étapes 5 à 7.
- Pour simplement rouler, touchez **ANNULER** sur la page web, ou coupez et remettez le contact, ou attendez 5 minutes. La jauge redémarre normalement. Si elle revient encore en mode secours, envoyez le fichier de mise à jour, et contactez le support si le problème persiste.

## 11. Dépannage

- **Icône batterie rouge à la page 1** — voltage sous 12,0 V moteur arrêté, ou sous 12,7 V en marche au-dessus de 1000 tr/min. Rechargez/testez la batterie, ou faites vérifier le système de charge. Voir section 3.
- **MENU rouge barré, le bouton ne fait rien** — la moto est en mode Offroad. La jauge est verrouillée à la quantité d'essence exprès. Passez en mode Route pour utiliser le bouton.
- **Bandeau SONDE** — signal de niveau d'essence muet. Vérifiez que le connecteur est enfoncé au fond. Si ça persiste, contactez le support.
- **ATTENTE sur une très longue distance** — la moto n'a jamais signalé la réserve. Faites le plein, puis faites vérifier la sonde.
- **Écran défaut bus CAN avec dernier niveau** — la jauge n'entend pas la moto. Vérifiez contact mis et connecteur enfoncé. Le dernier niveau connu est montré pour ne pas vous laisser deviner.
- **MOTEUR EN MARCHE / mise à jour refusée** — arrêtez le moteur, gardez le contact mis, réessayez. Les mises à jour ne sont jamais permises moteur en marche.
- **ATTENTE DU CAN / mise à jour refusée** — contact mis, connecteur enfoncé, réessayez.
- **Le téléphone ne trouve pas le Wi-Fi FuelGauge** — assurez-vous que l'écran de la jauge montre MODE UPDATE, restez près de la moto, et coupez puis rallumez le Wi-Fi du téléphone. Le réseau existe seulement pendant le mode mise à jour.
- **La page de mise à jour ne s'ouvre pas** — confirmez que le téléphone est toujours joint au réseau FuelGauge (les téléphones aiment sauter vers un réseau avec Internet), puis rouvrez `http://192.168.4.1`.
- **Message fichier invalide** — retéléchargez le `.bin` depuis la page officielle des versions et réessayez. La jauge garde sa version actuelle après un fichier refusé.
- **Quantité qui semble fausse après un plein** — répondez honnêtement à la question de remplissage, ou utilisez l'option 1 du menu, Plein Manuel. Quelques cycles plein-à-réserve permettent à la jauge de raffiner sa calibration.
- **Écran trop brillant ou trop faible la nuit** — ajustez l'option 2 du menu, Lum. Nuit.

## 12. Spécifications

- Écran : couleur 2 pouces, 240 × 320, portrait, luminosité automatique suivant la lumière ambiante, minimum de nuit ajustable.
- Connexion : un seul connecteur à brancher; écoute le bus de données de la moto; contrôlée par le bouton ABS du guidon en mode Route.
- Essence : quantité en litres ou gallons US, pourcentage, avertissement de réserve à 2,7 L confirmé par la moto, capacité de réservoir ajustable 9,0–18,0 L, auto-calibration à partir des pleins.
- Consommation : instantanée et moyenne, L/100 km ou MPG (par heure à l'arrêt); autonomie estimée; historique des 7 derniers pleins.
- Avertissement batterie : icône rouge sous 12,0 V moteur arrêté, sous 12,7 V en marche au-dessus de 1000 tr/min.
- Chrono : 0–100 km/h / 0–60 mph; 400 m / quart de mille avec vitesse au passage.
- Langues : français, anglais, espagnol, allemand, italien. Unités : métrique ou impérial.
- Mises à jour : Wi-Fi depuis la jauge (moteur arrêté, vérifié), réglages et calibration conservés; mode de mise à jour de secours automatique après 3 redémarrages anormaux sans 5 minutes de fonctionnement stable.
- Micrologiciel couvert par ce manuel : v7.3.

**Skynette RvD**
