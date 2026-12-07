# VSCB — Effectifs des sorties + publication GitHub (faisabilité)

> Décisions prises lors de l'échange « VSCB effectifs : saisie locale + publication GitHub (faisabilité) ».
> Rien n'a été modifié dans le calendrier à ce stade — tout ceci est un plan pour plus tard.

## Ce qui a été décidé

1. **Effectifs des sorties** : l'utilisateur veut, à terme, afficher le nombre de cyclistes
   présents le jour de la sortie dans les cases du calendrier.
2. **Solution retenue (option C via GitHub)** : saisie manuelle en local → consolidation
   périodique (ex. tous les mois) → publication sur GitHub Pages pour tout le club.
3. **Bouton de publication dans le programme** : un bouton « 📤 Publier sur GitHub »
   enverra les saisies locales vers le dépôt — via un relais, pas en direct.

## Architecture convenue

```
Téléphone (file://)                    Relais Google Apps Script           GitHub
saisie effectifs + autres infos  →  vérifie mot de passe club  →  écrit effectifs.json
(localStorage, bouton export          + détient le jeton GitHub       dans le dépôt
secours)                                 (propriétés du script)       (Contents API)
                                                                          ↓
                                            site GitHub Pages à jour (~1 min) pour tout le club
```

- **Variante rejetée** : jeton GitHub embarqué dans le HTML (variante A) → lisible
  par quiconque dans le code source public. Refusée.
- **Variante retenue (B)** : relais Google Apps Script gratuit, mot de passe club +
  jeton stockés dans les **propriétés du script** (compte Google de l'utilisateur).
  Le téléphone ne connaît que le mot de passe ; le public ne connaît rien.
- **Lecture de `effectifs.js`** : petit fichier à côté du HTML, chargé par la page ;
  mise à jour mensuelle = remplacer ce fichier seulement (pas de régénération du
  gros HTML). Fonctionne aussi en local s'il est posé à côté du fichier.

## Rôles

- **Membres du club** : consultent l'URL du site — aucun mot de passe, rien à télécharger.
- **Diffuseurs** (l'utilisateur, éventuellement 1-2 personnes du bureau) : détiennent
  le mot de passe club pour publier. Ne pas le distribuer à tous les membres.
- Option future possible : inscription « Je participe » par les membres → liste
  provisoire modérable côté relais, chiffre définitif publié par le diffuseur.

## Points de vigilance à rappeler au moment de faire

1. Dépôt GitHub **public** obligatoire (Pages gratuite) — le calendrier sera visible de tous.
2. Vie privée : n'afficher que le compteur (+ prénoms éventuels), trancher avec le club (RGPD).
3. Le mot de passe peut être mémorisé sur le téléphone (localStorage) — risque limité
   au vol physique du téléphone ; sinon le retaper à chaque publication (1×/mois).
4. Version locale `file://` : le compteur temps réel n'y marche pas, mais tout le reste
   fonctionne ; le bouton de publication passe par le relais (CORS GitHub OK depuis file://).
5. Ordre de mise en œuvre conseillé : ① création dépôt + activation Pages,
   ② saisie locale + bouton export, ③ bouton de publication via relais Apps Script,
   ④ (plus tard, si voulu) inscription en ligne par les membres.
6. Suivi GPS du cycliste (souhait exprimé le 15/11) : afficher en TEMPS RÉEL la position
   du cycliste sur la carte du circuit quand le GPS est engagé — en mode PÉRIODIQUE :
   capter le signal toutes les 30 s (getCurrentPosition dans une boucle, GPS rendu au
   système entre deux prises = économie de batterie) et déplacer le point bleu de la
   carte. Possibles : réglage 15/30/60 s, lissage d'affichage entre deux prises,
   verrouillage d'écran (Wake Lock), alerte « hors tracé ». Conditions : ne fonctionne
   que sur la version hébergée HTTPS (GitHub Pages) — file:// bloque le GPS ; écran
   allumé/page visible requis. Position strictement locale (rien n'est envoyé).
   Constat technique : le GPS est refusé par les navigateurs sur les pages non HTTPS
   (file://) — d'où le rattachement de ce souhait à l'étape ① (GitHub Pages).
7. Enregistrement du parcours roulé (souhait exprimé le 15/11) — RÉALISÉ v29
   (16/11, commit 5d66efe) : bouton 🔴 Démarrer/⏹ Arrêter dans la barre de chaque
   circuit, badge 🔴 km cliquable dans le bandeau du haut, ligne d'info sous les
   boutons, tracé rouge pointillé sur la carte ouverte, recâblage automatique
   après navigation (reattacheRec dans openDay/ouvrirSelVent), export GPX 1.1
   horodaté ROULE_C<label>_<date>.gpx avec altitude lissée (moyenne glissante ±2) ;
   filtres : précision > 40 m ignorée, saut > 90 km/h ignoré, point gardé si
   ≥ 8 m ou ≥ 15 s ; copies de secours localStorage (vscb_rec_en_cours pendant,
   vscb_dernier_gpx_roule après). Reste voulu : réglage 15/30/60 s si besoin.
   → SIMPLIFIÉ v30 (16/11, commit ca6c1ad) sur décision utilisateur : le bouton 🔴
   (et tout le moteur d'enregistrement) est RETIRÉ, remplacé par l'IMPORT d'un
   GPX roulé exporté d'une appli (Strava, enregistreur du téléphone…) : bouton
   📥 Importer un GPX sur chaque fiche (marche même hors connexion file://),
   remplace tracé + km + profil + roadbook + GPX téléchargeable du circuit,
   mémorisé en localStorage (vscb_gpx_roule, ré-appliqué avant buildList via
   restaurerImports), réversible par ♻️ Tracé officiel (originaux gardés en
   t._officiel) ; décimation à 2 500 pts, altitudes manquantes recopiées.
   → v35 (16/11, commit d6eefb4) : à l'import, les COMMUNES TRAVERSÉES sont
   recalculées automatiquement sur le parcours roulé (table embarquée des 193
   lieux du secteur issue de geo_stop.json, dédupliquée ; détection ≤ 800 m du
   centre, ordre du parcours ; 21-32 ms). Sont mis à jour : chaîne de communes
   de la fiche, marqueurs de la carte, roadbook (km/cap/alt réels), recherche,
   GPX exporté. Calibré sur les 156 circuits officiels : 99,9 % des communes
   officielles retrouvées (la liste roulée est plus complète : villages frôlés
   inclus). ♻️ Tracé officiel restaure communes officielles incluses.
   → v36 (17/11, commit 9a26ca5) : l'import est possible sur N'IMPORTE QUELLE
   date du calendrier, même SANS circuit officiel (jour de semaine hors sortie
   ou date hors saison perpétuelle). Sur le calendrier, le numéro du jour est
   cliquable ; une fiche « 🚴 Parcours roulé (importé) » est créée à la volée
   (assureCircuitRoule, label R, km —), l'import la remplit (tracé, km, profil,
   communes, roadbook) et restaurerImports la recrée au rechargement
   (evDe(iso) crée l'entrée calendrier si besoin, weekday calculé).
   → v37 (17/11, commit 05f6ca2) : panneau « 💾 Mes parcours » dans la barre
   du haut (bouton à droite de 📅 Aujourd'hui). Liste les GPX roulés importés
   de l'appareil (date, circuit, km, points, fichier) avec retrait individuel
   ♻️ (officiel → annuleImport ; roulé sans officiel → fiche supprimée).
   ⬇ Sauvegarder JSON : tous les imports dans parcours_roules_vscb.json
   (showSaveFilePicker sur PC, a.download sur mobile). ⬆ Charger JSON :
   fusion dans IMPORTS (entrées invalides rejetées) + persist + reload.
   Le JSON = sauvegarde/synchronisation entre appareils ; localStorage reste
   le stockage primaire. Round-trip testé en node (2 parcours, 108 Ko).
   → v38 (17/11, commit 7dcac46) : ARCHITECTURE — les tracés GPX quittent le
   HTML (qui passe de 10,5 Mo à 320 Ko : TRACKS metadata sans pts + FULLPTS
   vide) pour circuits_gpx.json dans le dépôt (~10,2 Mo, 156 tracés décimés
   + 156 complets, v/date incluses). Au démarrage : chargerGpx() fetch
   circuits_gpx.json (cache:no-cache, repli URL absolue Pages), copie dans
   IndexedDB (base vscb_gpx, store traces, clé circuits_gpx) pour le
   hors-ligne ; bascule sur la copie si pas de connexion ; écran d'attente
   #gpxLoading (spinner + msg + 🔄 Réessayer). restaurerImports/buildList/
   renderMonth déplacés APRÈS le chargement du JSON. Import, communes, 💾
   Mes parcours inchangés (tests node : pipeline complet OK, ♻️ = valeurs du
   JSON). Zip inclut désormais les 2 fichiers. Étape ③ simplifiée : le
   relais écrira un JSON de données au lieu de réécrire le HTML.
   → Étape ③ DÉCIDÉE (17/11, à faire) : bouton 📤 Publier RÉSERVÉ
   (l'utilisateur seul). Montant validé : relais Apps Script chez Google
   (script.google.com, compte de l'utilisateur, ~5 min de déploiement de
   son côté) — clé secrète + jeton GitHub fine-grained limité au SEUL
   fichier circuits_gpx.json, stockés dans le script Apps Script (jamais
   dans le HTML public) ; clé demandée 1re fois puis mémorisée en
   localStorage de l'appareil ; bouton 📤 visible seulement après clé
   acceptée. Le relais met à jour circuits_gpx.json (10,2 Mo) via l'API
   GitHub — possible et sûr depuis la v38 (plus de réécriture du HTML).
   Priorité demain : soit étape ③, soit étape ② (effectifs) — au choix.
   → v39 (18/11, commit 894c829) : CORRECTION BUG — après ♻️ Tracé officiel (ou import), le kilométrage affiché dans les pastilles du calendrier restait l'ancien (importé) tant qu'on ne rechargeait pas la page. majApresImport appelle maintenant renderMonth() pour que le calendrier se régénère immédiatement avec le bon km. Testé sur la date du 3 octobre 2026.
   → v40 (18/11, commit 0d592c8) : ♻️ Tracé officiel sur une date SANS circuit
   officiel (fiche « Parcours roulé » créée à la volée) retire complètement
   la fiche (tracé, km, communes, localStorage) au lieu de laisser une coquille
   « — km » dans le calendrier ; la cellule redevient vide et renderMonth()
   régénère le calendrier immédiatement.
   → v41 (18/11, commit c15077b) : différenciation visuelle des circuits roulés dans le calendrier — les pastilles km des parcours importés (c.roule) s'affichent avec un fond orangé (#f39c12, texte blanc) via la classe .chip.roule ; les circuits officiels conservent leur couleur classique (dimanche/mardi). Nouvelle classe CSS ajoutée, rendu modifié dans renderMonth().
   → v42 (18/11, commit 7e65df9) : le bouton « 💾 Mes parcours » n'apparaît plus que sur l'écran principal du calendrier — masqué automatiquement en mode liste, circuit plein écran et roadbook grâce aux classes existantes .toolbar.mode-liste / .mode-circ / .mode-rb (3 règles CSS, pas de JS ajouté).
   → v43 (18/11, commit e5b21cd) : CORRECTION BUG DONNÉES — sur le circuit 34.2
   (dates 2027-05-23 et 2027-05-25, versions normale et à l'envers), les
   coordonnées de Chabosse étaient aberrantes ([46.64631,-0.38878]) et
   remplacées par les bonnes ([46.11615,-0.67939]) dans le tableau geo de
   DATA. La table COMMUNES contenait déjà une valeur proche.
   → v44 (18/11, commit 6bc9a7f) : EFFETIFS PAR SORTIE — chaque cellule du
   calendrier comporte maintenant un petit input à côté de la puce km pour
   saisir le nombre de cyclistes présents (stockage localStorage clé
   vscb_effectifs, persistant entre visites). Panneau « 👥 Effectifs » avec
   liste des saisies, export JSON (effectifs_vscb.json) et import JSON
   (fusion). Au démarrage, la page tente aussi de charger effectifs.json
   depuis GitHub (cache:no-cache) et fusionne les valeurs avec le localStorage.
   Pour partager : exporter le JSON, me l'envoyer, je le dépose sur GitHub
   (fichier effectifs.json) et il se recharge automatiquement sur tous les
   appareils.
   → v45 (18/11, commit 2f2583c) : PANNEau D'AIDE — nouveau bouton « 📖 Aide » dans la barre du haut
   ouvrant un panneau expliquant toutes les fonctionnalités : calendrier, fiche circuit,
   import GPX, Mes parcours, Effectifs, filtre vent, recherche commune, aujourd'hui,
   hors-ligne. Masqué automatiquement en mode liste/circuit/roadbook (règle CSS #helpBtn).
   → v46 (18/11, commit d6a4654) : scroll glissant du calendrier sur mobile — #calView
   reçoit overflow-x:auto, -webkit-overflow-scrolling:touch et overscroll-behavior:contain
   pour un défilement inertiel à gauche/droite au lieu d'un arrêt brutal (notamment sur iOS).
   → v47 (18/11, commit dbba998) : SWIPE GLISSANT du calendrier — un geste franc vers la gauche
   fait glisser le mois en cours hors de l'écran (translation 90% sur 0,28 s) avant d'afficher le
   mois suivant ; un geste vers la droite fait revenir au mois précédent (borne : oct. 2026).
   Bien plus fluide que le changement brutal précédent.
   → v48 (19/11, commit d0cd092) : panneau d'aide — suppression du bouton ✕ (helpClose)
   qui s'affichait en bandeau centré (pas de style .vfermer sur #helpPanel) et faisait
   doublon avec le bouton « ✅ Fermer » en bas du panneau. CSS #helpPanel h3 sans marge droite.
   → v49 (19/11, commit 7d6aa59) : MÉTÉO — chaque cellule du calendrier affiche la météo du jour
   (icône WMO, température à l'heure de départ : Dim 9 h/8 h 30, Mar 13 h 30/14 h, 9 h les autres
   jours) et le vent (flèche orientée + km/h, infobulle min/max/pluie/direction). Source : meteo.json
   lu sur GitHub au démarrage (fait référence pour les dates qu'il contient) ; si une date manque,
   appel Open-Meteo forecast (past_days=92 + forecast_days=16) puis archive ERA5 au-delà de 92 jours,
   cache localStorage vscb_meteo + vscb_meteo_maj (anti-rebond 3 h). meteo.json généré pour le
   1/10/2026 → J+15 (65 jours, 4,4 Ko), arrondis alignés sur Math.round. Fichier ajouté au zip
   téléphone (3 fichiers) et à la liste blanche .gitignore.
   → v50 (19/11, commit f0e10b8) : icônes météo agrandies de 0,66 → 1,05 rem, température 0,68 rem,
   ligne météo centrée verticalement (align-items:center, gap 3 px).
   → v51 (19/11, commit 2732cb5) : icônes météo encore agrandies à 1,3 rem, température 0,72 rem.
   → v52 (20/11, commit 79f30f0) : CALENDRIER VERTICAL — l'ancienne grille 7 colonnes est
   remplacée par une liste : une ligne par journée (date, chips km, champ effectifs, météo, chevron),
   empilées verticalement. Défilement de haut en bas et inversement avec enchaînement automatique
   des mois (prepend en haut avec compensation de scroll, append en bas), flèches ‹ › et swipe
   conservés, libellé du mois suivant la ligne visible, bouton Aujourd'hui qui défile jusqu'à la
   ligne du jour. Bandeau « programme reconduit » désormais par bloc de mois. Correctif au passage :
   renderMonth() après lecture de meteo.json (la météo n'apparaissait pas si le fichier arrivait
   avant le premier rendu). meteo.json régénéré (66 jours, 1/10 → 5/12).
   → v53 (20/11, commit aecc7f7) : suppression des flèches ‹ › (le seul défilement enchaîne
   les mois ; swipe horizontal retiré, bouton Aujourd'hui conservé). Chaque ligne reprend les
   données de la vue Liste : « Circuit X », km, D+ (m), orientation (🧭) et communes traversées
   (c.route) sous chaque sortie, en plus du champ effectifs et de la météo.
   → v54 (20/11, commit ba0cc30) : suppression du libellé de mois centré « Octobre 2026 » en haut
   du calendrier (bloc .mois-nav retiré, plus de maj de #moisLabel) ; chaque bloc de mois garde son
   propre titre .mhead. CSS .mois-nav supprimé.
   → v55 (20/11, commit 3b8f9b3) : ORIENTATION DES IMPORTS — un parcours importé reçoit désormais
   une orientation calculée selon la règle « axe de la plus grande diagonale du parcours » :
   orientationTrace(pts) échantillonne ~800 points (dernier conservé), projette en équirectangulaire
   (longitudes × cos lat moyenne) et cherche le couple de points le plus éloigné (O(n²) borné).
   Le cap de la diagonale est orienté dans le sens du parcours (premier point visité → second),
   converti en rose des 16 points (COMPASS) et affiché « A → B ». Branchement dans appliqueImport
   (t.ori recalculé ; t._officiel.ori mémorise l'orientation du club) et dans annuleImport
   (restauration de l'orientation officielle). Fiche « parcours roulé » : ori vide au départ.
   Les ori officielles des 156 circuits ne sont pas recalculées (règle non reproductible à 100 %).
   Tests : 21 contrôles jsdom + 21 contrôles orientation (dont GPX réel 12 235 pts → SE → NO en 3 ms).
   → v56 (20/11, commit f6c4030) : RECHERCHE DE COMMUNE — la zone de saisie permanente de la barre
   est remplacée par un bouton « 🔍 Commune ». Au clic, une fenêtre (#rechPanel, style des autres
   panneaux) s'ouvre avec un champ, OK et Annuler. OK (ou touche Entrée) lance la recherche dans
   c.route : si des circuits traversent la commune, la fenêtre se ferme et la liste des résultats
   s'affiche (commune surlignée, km, date) ; sinon un message d'anomalie rouge reste affiché dans la
   fenêtre, qui reste ouverte pour corriger. Annuler / ✕ / Échap referment. CSS .searchwrap et #search
   supprimés, règles d'affichage de la barre (mode-liste/circ/rb) et impression mises à jour
   (#rechPanel masqué à l'impression), aide réécrite. Tests : 26 contrôles jsdom dédiés + suites
   calendrier (22) et orientation (21) toujours OK.
   → v57 (20/11, commit f389cfd) : retouches de la recherche — la surcharge CSS #searchBtn
   (font-size 1rem / padding) est retirée : le bouton « 🔍 Commune » a exactement la typographie
   des autres boutons (Vent, Aujourd'hui…). La liste des résultats remonte en haut de page
   (window.scrollTo(0) + padding-top 8px sur #results) : elle commence sous la barre de boutons.
   Nouveau bouton « ↩ Calendrier complet » dans le bandeau de résultats (lui-même dans la barre
   fixe, donc toujours visible en défilant) : runSearch("") ferme les résultats et réaffiche tout
   le calendrier. Le bandeau #searchHint est passé en flex (span #searchHintTxt + bouton).
   Tests : 33 contrôles jsdom recherche + calendrier (22) + orientation (21) OK.
   → v58 (21/11, commit 303dd0d) : MÉTÉO — le vent (flèche de direction + vitesse) est agrandi à
   0,72 rem avec line-height 1, exactement comme la température : la flèche (.wfl) et le bloc .wnd
   ont désormais la même hauteur que .wtemp (avant : 0,58/0,62 rem). Unité « km/h » ajoutée après la
   vitesse dans la ligne météo (l'infobulle la donnait déjà). Test : 22 contrôles jsdom (dont
   ↑14 km/h, tailles CSS identiques, flèche orientée) OK.
   → v59/v60 (21/11, commits 58a24e6 / aa3a924) : FLÈCHE DU VENT BIEN PLUS VISIBLE — le fin glyphe
   « ↑ » gris (0,62 rem) est remplacé par une icône SVG à trait épais (stroke-width 2,9, 11 px)
   posée sur une pastille ronde vert clair (--accent-soft, bordure verte, 1,05 rem) avec la flèche
   en vert foncé #1f5c39 ; la vitesse passe en #3f5260. Rotation inline conservée (sens du vent).
   Vérifié dans le navigateur sur la page en ligne (pastille 16,8 px, SVG 11x11, rotation 81°)
   + capture zoomée. Tests jsdom (22 contrôles) OK.
   → v61 (21/11, commit 6c3733a) : BOUTON « AUJOURD'HUI » SUR MOBILE — la journée sélectionnée
   restait cachée sous la barre d'icônes (3 lignes sur petit écran). Cause : demanderScroll() calculait
   le décalage avec header.offsetHeight + topbar.offsetHeight (hauteurs de mise en page, fausses quand
   l'en-tête se replie et que la barre d'adresse change la hauteur de la fenêtre) et ne se recalait
   qu'une seule fois, 420 ms après le début du défilement doux. Correctif : nouvelle fonction
   basBarres() qui lit le bas RÉEL de la barre fixe à l'écran (getBoundingClientRect().bottom) ;
   demanderScroll() attend ensuite que window.scrollY se stabilise (3 mesures à 80 ms d'intervalle,
   max 3,2 s) puis recale sur basBarres() + 6 px, avec un second recalage 350 ms plus tard pour la fin
   du repli de l'en-tête ; si l'utilisateur fait défiler (wheel/touchmove) le recalage est annulé.
   decalageHaut() supprimée ; majMoisVisible() utilise basBarres(). Mesuré dans le navigateur sur la
   page en ligne, barre sur 3 lignes (147 px) : écart journée/barre = 6 px après stabilisation
   (avant : journée entièrement sous la barre). PC : 6 px également. Tests jsdom (22) OK.
   → v62 (21/11, commit c20739b) : BOUTON 👥 EFFECTIFS RÉSERVÉ AU CALENDRIER — il n'apparaît plus
   sur les autres écrans : résultats de recherche de commune, Liste / Imprimer, fiche d'un circuit,
   roadbook. Mécanisme : majVueEff() appelée par un MutationObserver sur l'attribut style de #calView
   (le bouton est visible uniquement quand #calView est affiché), + ajout de #effBtn aux règles CSS
   .toolbar.mode-liste / .mode-circ / .mode-rb qui masquent déjà les autres boutons (évite tout
   clignotement). Vérifié sur la page en ligne : calendrier → block, résultats → none, retour → block,
   liste → none, retour → block ; aucune erreur console. 36 contrôles jsdom OK (dont 5 nouveaux).
   → v63 (22/11, commit 0a0b0f5) : ANALYSE DES GPX IMPORTÉS REVUE — les communes ne sont plus
   déduites d'un rayon de 800 m autour du bourg (ce qui ratait Villiers en Bois, La Chauvière mal
   positionnée, Ensigné à 1,9 km, et ne gardait qu'un seul passage par commune, d'où « La Villedieu –
   Asnières… – Usseau »). Désormais : contours communaux simplifiés (IGN / geo.api.gouv.fr, tolérance
   ~200 m, 247 communes du secteur, 86 Ko embarqués dans le HTML) + index spatial par grille de 0,02° ;
   chaque point du GPX est rattaché à sa commune (lacunes de lisière comblées par la limite la plus
   proche). Les passages successifs sont conservés (une commune réapparaît si on y repasse), les
   micro-passages < 150 m sont ignorés (longueur prise entre les milieux des segments d'entrée/sortie,
   donc un passage d'un seul point compte quand même). Noms affichés : Beauvoir, Villiers en Bois,
   La Villedieu, La Foye-Monjault, Brioux s/Boutonne, Villiers s/Chizé, Brieuil s/Chizé,
   St Mandé s/Brédoire, Asnières en Poitou. Résultat sur le GPX du 21/11 (81 km) :
   Beauvoir – Villiers en Bois – Chizé – La Villedieu – St Mandé s/Brédoire – Ensigné – Asnières en
   Poitou – Brioux s/Boutonne – Villefollet – Brieuil s/Chizé – Villiers s/Chizé – Chizé – Villiers en
   Bois – Beauvoir – La Foye-Monjault – Usseau – La Foye-Monjault – Beauvoir (18 passages), identique
   avec l'export Openrunner (817 pts) et l'export Suunto (10 420 pts) ; analyse 37–115 ms.
   Note : La Chauvière est un hameau d'Asnières-en-Poitou (son ancienne coordonnée dans COMMUNES
   pointait « Ré », Paizay-le-Chapt) ; à l'échelle des communes, il est couvert par Asnières en Poitou.
   Tests : 20 contrôles jsdom (chaîne exacte sur les 2 GPX, répétitions Chizé/La Foye/Villiers, Ensigné,
   aucun lieu-dit, aller-retour synthétique) + import réel dans le navigateur sur la page en ligne.
   → v64 (22/11) : EFFECTIFS ET PARCOURS ROULÉS PARTAGÉS VIA GITHUB — deux fichiers du dépôt
   deviennent la référence, rechargée à chaque démarrage :
   • effectifs.json : 5 sorties renseignées, dont 2 présents le 17/11/2026 (circuit 7.2) et
     2 présents le 21/11/2026 (parcours roulé du jour, clé 2026-11-21#R). Le fichier est relu au
     démarrage (cache: no-cache, puis repli sur l'adresse GitHub Pages) et les valeurs sont reportées
     dans les champs 👥 du calendrier.
   • parcours_roules_vscb.json (nouveau, 19 Ko) : GPX du 21/11/2026 (81,0 km, 817 pts, D+ 568 m,
     ONO → ESE, 18 passages de communes) enregistré sous 2026-11-21#R — samedi sans sortie au
     calendrier, la fiche « 🚴 Parcours roulé (importé) » est donc créée automatiquement. Au
     démarrage, la page télécharge ce fichier et fusionne les parcours AVANT de restaurer les imports
     (chargerGpx attend la promesse parcoursPret). Arbitrage par horodatage t : un import local plus
     récent garde la priorité ; un parcours retiré (♻️ ou « Mes parcours ») laisse une pierre tombale
     dans localStorage « vscb_gpx_suppr » et ne revient pas ; « ⬇ Sauvegarder JSON » réestampille
     les entrées (t = maintenant) pour que le fichier publié fasse foi. Libellé calendrier : « 🚴 Roulé »
     au lieu de « Circuit R ». Aide et panneau « Mes parcours » mis à jour.
   Tests : 15 contrôles jsdom (ligne du 21/11 créée, 81 km, D+ 568 m, ONO → ESE, chaîne des communes,
   effectifs 2 et 2, fusion, non-résurrection après retrait) + chargement réel dans le navigateur
   (avant/après rechargement) sans erreur console.
   → v65 (22/11) : LIBELLÉS COHÉRENTS POUR UN PARCOURS ROULÉ — plus aucun « Circuit R » à l'écran :
   helper nomCircuit(c) → « 🚴 Roulé » (calendrier, vue Liste / Imprimer, roadbook, filtre vent) et
   « parcours roulé » dans le panneau Effectifs. Aucun changement de données (clé 2026-11-21#R inchangée).
   → v66 (22/11) : PANNEAU « 👥 EFFECTIFS PAR SORTIE » — les sorties à 0 cycliste ne sont plus
   affichées (filtre EFFETIFS[k] > 0 dans majEffListe) ; passer une valeur à 0 depuis le panneau
   retire la ligne immédiatement (majEffListe rappelée). Une valeur 0 (ou un champ vidé) supprime
   carrément l'entrée (calendrier et panneau), l'export JSON et la fusion du fichier ignorent les 0 :
   une sortie non courue ne laisse aucune trace. L'aide et la note du panneau le précisent.
   6 contrôles jsdom ajoutés (masquage, disparition de la ligne, suppression de la clé et du
   localStorage). Constat : l'utilisateur a édité effectifs.json sur GitHub le 22/11 à 17 h 41
   (commit 8daaae1) pour ne garder que les deux sorties de novembre ; le fichier et sa copie de
   secours effectifs_vscb.json sont alignés sur cette version (2 présents le 17/11 circuit 7.2,
   2 présents le 21/11 parcours roulé).
   → v67 (22/11) : CORRECTION BOUTON CARTE — cliquer sur une commune dans la fiche circuit ouvre bien
   la carte Leaflet, mais le bouton « 🗺️ Tracé GPX » n'était pas passé en « ✖ Masquer le tracé ».
   Ajout de btn.textContent = "✖ Masquer le tracé" après btn.click() dans l'écouteur de clic sur
   #circView (ligne commune .stop), pour que le texte du bouton suive systématiquement l'ouverture de
   la carte. Tests jsdom : clic sur une commune avec carte masquée → bouton mis à jour, carte ouverte.
   → v68 (22/11) : CORRECTION BOUTON CARTE (suite) — le bouton visible « 🗺️ Tracé GPX » dans la
   barre du haut n'était pas mis à jour quand on ouvrait la carte en cliquant sur une commune.
   L'écouteur de clic sur #circView appelait toggleMap sur le bouton caché dans .mapbar puis
   modifiait seulement son texte, sans répercuter sur #cbMap. Appel à majCircBar() après
   btn.click() pour synchroniser le bouton visible de la barre du haut. Même fix quand la carte
   est déjà ouverte : majCircBar() garantit que le libellé reflète l'état réel.
   → v69 (22/11) : PROFIL ALTIMÉTRIQUE — affichage de la pente (%) au point du curseur.
   Quand on survole/clique le profil ou la carte, le bandeau infos affiche en plus :
   « Pente : +x.x % » (montée) ou « Pente : −x.x % » (descente), calculée sur le segment
   du tracé où se trouve le curseur (dénivelé / distance horizontale du segment).
   Affiché en même temps que Altitude, Distance et Restant jusqu'à Beauvoir.
   → v70 (23/11) : DÉMARRAGE ET CARTE AUTOMATIQUES —
   • Au chargement de la page, le calendrier se cale automatiquement sur la date du jour (mois courant + ligne du jour visible sous la barre fixe), sans devoir cliquer sur « 📅 Aujourd'hui ».
   • Quand on sélectionne un circuit (clic sur une journée du calendrier → openDay), la carte Leaflet avec le tracé GPX et le profil altimétrique s'ouvre automatiquement (plus besoin de cliquer sur « 🗺️ Tracé GPX »). Si le circuit n'a pas de données géographiques, rien ne s'ouvre.
   → v71 (23/11) : ROSE DES VENTS PRÉ-CALÉE — au clic sur le bouton « 🧭 Vent », si aucune
   direction n'a encore été choisie, la rose se cale automatiquement sur la direction du vent
   du jour (METEO[todayISO].d, convertie en 8 points N/NE/E/SE/S/SO/O/NO par dir8()). La pale
   correspondante est surbrillée sur la rose ; le filtre reste désactivé jusqu'à ce
   que l'utilisateur clique sur le centre pour l'activer.
   → v72 (23/11) : ROSE DES VENTS PRÉ-CALÉE (corrigée) — au clic sur « 🧭 Vent », si aucune
   direction n'a encore été choisie, la rose se cale sur le vent du jour sélectionné
   (circuit ouvert) ou d'aujourd'hui (todayISO), avec lecture de METEO et repli sur
   « vscb_meteo » dans le localStorage (chargement asynchrone de la météo). Le filtre est
   activé automatiquement pour que les circuits correspondants s'affichent.
   → v73 (23/11) : LOGO OFFICIEL — la photo JPEG (base64, ~60 Ko) du header et de la vue route est
   remplacée par un logo vectoriel SVG (hampe de vent + barbule, texte VSCB, couleurs vert club).
   Le logo est désormais un data-URI SVG inline, plus léger et net à toutes les résolutions.
   Si vous disposez du fichier officiel (PNG/SVG), remplacez simplement le data-URI dans
   « header .logo » src.
   → v74 (23/11) : LOGO OFFICIEL — la photo JPEG du header remplacée par un logo vectoriel SVG
   « hampe de vent avec barbule » (symbole météo officiel) : hampe verte du club, barbules rouges
   indiquant la force du vent, flèche de direction, texte VSCB. Le logo est un data-URI SVG inline,
   net à toutes les résolutions. La vue route récupère automatiquement le src du header.
   → v75 (23/11) : CORRECTION LOGO ET FLÈCHE VENT —
   • Le logo VSCB dans le bandeau (à gauche de « Vélo Sport du Club de Beauvoir ») est restauré (photo JPEG originale, non modifiée).
   • La flèche de direction du vent sur chaque ligne du calendrier est remplacée par un symbole officiel de barbule et hampe de vent : hampe qui pointe vers d'où vient le vent, barbules indiquant la force, le tout tournant selon la direction du vent (w.d).
   → v76 (23/11) : SYMBOLE VENT PLUS VISIBLE — la flèche de direction du vent sur chaque ligne du
   calendrier est maintenant plus grande (1.15 rem, au moins aussi grosse que le texte « km/h »)
   et sans cercle ni fond autour : seul le symbole de barbule et hampe de vent reste, en vert club.
   → v77 (23/11) : SYMBOLE VENT ENCORE PLUS GRIS — le conteneur du symbole de vent passe à 1.6 rem
   (plus grand que le texte « km/h ») et le SVG remplit tout le conteneur (width/height 100 %).
   Le symbole de barbule et hampe de vent est ainsi bien lisible sur chaque ligne du calendrier,
   sans cercle ni fond autour.
   → v78 (23/11) : SYMBOLE VENT AFFINÉ — le symbole de barbule et hampe de vent passe à 1.8 rem (plus grand que le texte « km/h ») et ses traits sont affinés (hampe 1.0, barbules 0.8) pour ressembler à l'épaisseur de la police de température (.72 rem). Le symbole reste sans cercle ni fond autour.
   → v79 (23/11) : SYMBOLE VENT PROPORTIONNEL AUX PROPORTIONS DE L'IMAGE — le symbole de barbule
   et hampe de vent est redessiné pour correspondre aux proportions de l'exemple fourni : hampe
   verticale pleine hauteur, barbule au milieu, pointe de flèche à l'extrémité pour la direction.
   Conteneur à 1.8 rem (taille du texte « km/h »), traits affinés (hampe 1.2, barbule 0.9).
   Sans cercle ni fond autour.
   → v80 (23/11) : SYMBOLE VENT SELON IMAGE FOURNIE — le symbole de barbule et hampe de vent
   est redessiné pour correspondre au fichier fourni : cercle pointillé autour, croix des axes
   (N/S/E/O) pointillée, hampe centrale verticale avec pointe de flèche à l'extrémité et barbule
   au milieu. Le symbole tourne selon la direction du vent (w.d). Conteneur à 1.8 rem.
   → v81 (23/11) : RETOUR À LA VERSION V72 — annulation des modifications de logo (v73-v74) et de
   symbole de vent (v75-v80). Le calendrier redevient tel qu'en v72 : logo VSCB inchangé dans le
   bandeau, petite flèche verte dans un cercle pour la direction du vent sur chaque ligne.
   Les autres améliorations (démarrage date du jour, carte GPX auto, rose des vents pré-calée,
   pente sur profil, effectifs 0 masqués, etc.) sont conservées dans le HTML restauré de v72.
   → v82 (24/11) : NOUVEL HABILLAGE VISUEL — couleurs du maillot VSCB appliquées à l'interface :
   • Orange maillot #EA580C : boutons principaux, accents, bordures actives, texte accent
   • Orange doux #FDBA74 : fonds de badges, états légers, hover
   • Bleu cyan #0EA5E9 : mardi, flèche vent, éléments secondaires
   • Bleu cuissard #1E3A8A : texte important, titres, éléments de contraste
   • Blanc #FFFFFF : cartes, modales, texte sur fond coloré
   • Gris texte #374151 : texte courant, légendes
   • Fond très clair #F8FAFC : arrière-plan global
   • Header : dégradé orange/bleu du maillot
   • Toutes les fonctionnalités sont conservées (météo, effectifs, GPX, carte Leaflet, profil, roadbook, import, hors-ligne, etc.)
   → v83 (24/11) : NOUVELLES VUES MAQUETTE 2 — intégration visuelle des 3 vues (Flux & Cartes, Split-View, Grille Semaine) au-dessus du calendrier existant. Sélecteur de vues en haut, données vraies (DATA, TRACKS, METEO, EFFETIFS), filtres commune et vent opérationnels dans chaque vue. Toutes les fonctionnalités existantes conservées (analyse GPX, carte Leaflet, profil altimétrique, roadbook, import, hors-ligne, etc.).
   → v84 (24/11) : INTÉGRATION FONCTIONNALITÉS AVANCÉES (partie 1) — boutons « Voir carte + profil + roadbook » dans les 3 vues maquette 2 (Flux, Split-View, Grille). Effectifs affichés à côté de chaque circuit. openDay() masque désormais #appView quand ouvert depuis une vue maquette 2. Toutes les fonctionnalités existantes conservées.
   → v85 (25/11) : CARTE LEAFLET DIRECTE DANS LE SPLIT-VIEW — chaque circuit dans la fiche droite affiche maintenant sa carte Leaflet avec le tracé, le point de départ, et l'auto-zoom. Les cartes sont détruites/recréées au changement de jour. Bouton « Voir carte + profil + roadbook » conservé pour ouvrir la fiche complète openDay().
   → v86 (25/11) : BOUTON TÉLÉCHARGER GPX DANS LE SPLIT-VIEW — chaque circuit dans la fiche droite affiche maintenant un bouton « ⬇ GPX » pour télécharger directement le fichier GPX du circuit, sans passer par openDay(). Carte Leaflet directe, bouton carte+profil+roadbook, effectifs, et téléchargement GPX sont tous accessibles depuis le Split-View.
   → v87 (25/11) : PROFIL ALTIMÉTRIQUE + ROADBOOK DANS LE SPLIT-VIEW — chaque circuit dans la fiche droite affiche maintenant son profil altimétrique SVG (avec D+ et distance) et son roadbook simplifié (km, altitude, cap). Les éléments sont recréés à chaque changement de jour. Toutes les fonctionnalités existantes conservées.
   → v88 (25/11) : DÉTAILS ET FINITIONS (Phase 4) —
   • Bouton « 📅 Aujourd'hui » bascule vers le calendrier depuis les vues maquette 2 puis se cale sur le jour actuel (scroll mobile préservé).
   • Bouton « 👥 Effectifs » masqué dans les vues Flux / Split-View / Grille (règle CSS #appView[style*="display:block"] #effBtn).
   • Rose des vents pré-calée sur le vent du jour (v72 conservée).
   • Pente (%) affichée sur le profil altimétrique (v69 conservée).
   • Téléchargement GPX direct depuis le Split-View (v86), roadbook via openDay().
   → v89 (25/11) : RESTAURATION VERSION V82 — retour à l'habillage visuel aux couleurs du maillot VSCB
   (orange, bleu cyan, bleu foncé) sans les vues maquette 2 (Flux / Split-View / Grille). Toutes les
   fonctionnalités sont conservées : analyse GPX par limites communales, carte Leaflet, profil
   altimétrique, roadbook, import GPX, hors-ligne, effectifs, météo, etc.
   → v90 (25/11) : BANDEAU EN BLEU — le bandeau en haut de page passe d’un dégradé orange à un dégradé bleu du maillot VSCB (bleu cuissard #1e3a8a vers bleu cyan #0ea5e9).
   → v91 (25/11) : BOUTONS EN BLEU — tous les boutons du calendrier passent au bleu du maillot VSCB :
   • Non sélectionné : lettres en bleu #1e3a8a sur fond blanc, contour bleu #1e3a8a
   • Sélectionné (survol/actif) : lettres en blanc sur fond bleu #1e3a8a
   • S'applique à : .btn, .btn:hover, .btn.navbtn, .btn.navbtn:hover, .btn.chiptri.seltri,
     .mapbtn, .mapbtn:hover, #ventBtn.actif
   → v92 (25/11) : REMPLACEMENT GPX CIRCUIT 8.2 DU 24/11/2026 — le fichier
   suuntoapp-Cycling-2026-11-24T12-34-25Z-route.gpx (86,5 km, D+ 674 m, 12 289 pts →
   2 459 après décimation) remplace le tracé officiel du circuit 8.2 du mardi 24/11/2026
   dans circuits_gpx.json et dans TRACKS du HTML (km 68,8 → 86,5, D+ 563 → 674, min 36 → 27,
   max 136 → 152). Le fichier GPX source est conservé dans le dépôt pour référence.
   → v93 (25/11) : REMPLACEMENT GPX CIRCUIT 8.2 DU 24/11/2026 — le fichier
   suuntoapp_cycling_2026_11_24t12_34_25z-25706183-1795643657-207.gpx (Openrunner,
   66,5 km, D+ 495 m, 926 pts) remplace le tracé officiel du circuit 8.2 du mardi
   24/11/2026 dans circuits_gpx.json et TRACKS (km 68,8 → 66,5, D+ 563 → 495,
   min 36 → 34, max 136 → 150). Communes traversées recalculées par limites
   communales : Beauvoir – Marigny – Juscorps – Saint-Martin-de-Bernegoue –
   Prahecq – Mougon-Thorigné – Beaussais-Vitré – Celles-sur-Belle – Périgné –
   Secondigné-sur-Belle – Brieuil s/Chizé – Chizé – Villiers en Bois – Beauvoir
   (14 passages). DATA (stops, geo, route) mise à jour en conséquence.
   → v94 (25/11) : FILTRE PAR JOURS DE LA SEMAINE — nouveau bouton « 📅 Jours » dans la barre d'outils ouvrant une modale avec les 7 jours de la semaine à cocher. Par défaut tous les jours sont affichés ; après sélection et OK, le calendrier ne montre que les jours cochés (filtre appliqué au calendrier et au défilement mois par mois).
   → v95 (26/11) : CORRECTION MODALE JOURS — suppression du conflit CSS sur #joursModal
   (display:none et display:flex dans la même règle faisaient s'afficher la modale au démarrage).
   La modale reste maintenant cachée par défaut et ne s'affiche qu'au clic sur « 📅 Jours ».
   → v96 (26/11) : CORRECTION MODALE JOURS — hauteur limitée (max-height:80vh avec scroll) et ordre des jours corrigé (Lundi → Dimanche au lieu de Dimanche → Samedi).
   → v97 (26/11) : NOUVEAU BOUTON « 👁️ VUE » — bascule entre le calendrier vertical et une nouvelle vue « Carte » affichant chaque circuit avec sa carte GPX (placeholder pour l'instant), les infos km/D+/orientation, la météo et les communes traversées.
   → v98 (28/11) : CORRECTION DU BOUTON « 👁️ VUE » — le bouton déclenchait deux fois la bascule
   (attribut onclick + addEventListener), donc la vue s'ouvrait puis se refermait aussitôt.
   Un seul gestionnaire subsiste ; variables de portée nettoyées (plus de window.viewModeVue).
   → v99 (28/11) : CARTE DU MODE VUE — chaque circuit affiche désormais son tracé réel sur un
   fond vert (SVG calculé à partir des points GPX, sans tuiles ni dépendance réseau : fonctionne
   hors ligne dans le zip). Titre « Circuit X.X » + date, km / D+ / orientation / effectif,
   météo, puis communes traversées. Affichage empilé sur téléphone.
   → v100 (28/11) : MODE VUE — saisie des effectifs directement dans chaque fiche (champ 👥,
   même règle qu'ailleurs : 0 ou vide efface la sortie) et clic sur un circuit pour ouvrir sa
   fiche détaillée (tracé, position, roadbook…). Le bouton ↩ Retour de la fiche ramène au mode
   Vue ; le bouton « Vue » est masqué dans la fiche détaillée.
   → v101 (28/11) : FOND DE CARTE DU MODE VUE — le fond vert est remplacé par une image de carte
   OpenStreetMap figée (720 × 551 px, embarquée en base64 dans le HTML, ~87 Ko) et identique pour
   tous les circuits. Le repère géographique est commun (mêmes limites lat/lon, projection Mercator),
   donc chaque tracé se place au bon endroit sur le fond, à la même échelle, sans tuiles ni réseau
   (fonctionne hors ligne). Crédit « © OpenStreetMap » affiché sur chaque carte.
   → v102 (28/11) : MODE VUE ET FILTRE DES JOURS — la vue Carte tient désormais compte des jours
   cochés dans « 📅 Jours » (elle ne filtrait auparavant que par commune et par vent). Valider la
   modale rafraîchit aussi la vue Carte. Le message « aucun circuit » précise les filtres actifs.
   Rappel : 156 circuits au total, 104 le dimanche, 52 le mardi.
   → v103 (29/11) : MODE VUE — LISTE DES JOURNÉES ET CAS VIDE.
   • La vue ne montre que les journées qui ont réellement un circuit : planning officiel (156 sorties)
     + parcours roulés importés sur d'autres dates (ex. samedi 21/11/2026). Les dates extrapolées
     par reconduction ne sont jamais listées.
   • Le filtre « 📅 Jours » s'applique aussi à la vue (déjà en v102) et la modale rafraîchit la vue.
   • Si le résultat est vide : bandeau d'information (motif : jours cochés, vent) puis retour
     automatique au calendrier. Pendant le chargement des tracés, la vue affiche « Chargement des
     circuits… » au lieu de conclure à tort qu'il n'y a rien.
   • Le filtre « Vent » (panneau 🧭) est également appliqué à la vue, via circuitsVent().
   • Code mort supprimé (#filtre-commune / #filtre-vent, qui n'existaient pas dans la page).
   → v104 (29/11) : MODALE « 📅 JOURS » — TOUT COCHER / TOUT DÉCOCHER.
   • Nouveau bouton dans la modale : « ☑ Tout cocher » (ou « ☐ Tout décocher » si les 7 jours
     sont déjà cochés). Un clic coche les 7 jours, le clic suivant les décoche.
   • Le libellé suit l'état réel des cases, y compris quand on coche/décoche des jours à la main.
   • À l'ouverture de la modale, les cases reflètent toujours le filtre réellement appliqué
     (plus de décalage entre l'affichage et la sélection active).
   → v105 (29/11) : BARRE DE BOUTONS SUR UNE SEULE LIGNE, GLISSEMENT HORIZONTAL.
   • Les 9 boutons du haut (Commune, Liste, Vent, Aujourd'hui, Mes parcours, Effectifs, Aide,
     Vue, Jours) tiennent désormais sur une seule ligne : la barre défile horizontalement
     (glissement du doigt sur téléphone, glisser-déposer à la souris sur ordinateur).
   • Gain de hauteur : la barre fixe passe de 2 lignes à 1, ce qui laisse plus de place
     au visuel des circuits. Les boutons du mode Liste et de la fiche circuit suivent la même règle.
   • Un voile dégradé apparaît sur le bord gauche / droit quand il reste des boutons à faire glisser.
   • Au changement de mode, la barre revient automatiquement au début.
   • Un glissement ne déclenche jamais le bouton survolé (le clic est neutralisé après le geste).
   • La barre de défilement est masquée (rendu plus propre) et le geste vertical de la page
     reste possible.
   → v106 (29/11) : BARRE DE BOUTONS SUR TOUTE LA LARGEUR DE L'ÉCRAN.
   • La barre de boutons n'est plus enfermée dans la colonne centrale de 1080 px : elle occupe
     toute la largeur de l'écran (téléphone, tablette, PC), avec 12 px de marge de chaque côté.
   • Le bloc #topbar a été sorti de <main class="wrap"> pour être à la racine de la page ;
     son fond translucide s'étend donc d'un bord à l'autre, comme l'en-tête bleu.
   • Conséquence : la longueur de la zone de glissement s'adapte à l'écran et davantage de
     boutons sont visibles d'un coup sur les écrans larges ; sur téléphone, la barre va
     jusqu'aux bords.
   • Les cartes du calendrier restent, elles, dans la colonne centrée de 1080 px.
   → v107 (29/11) : TOUS LES BOUTONS VISIBLES SUR ORDINATEUR.
   • Sur ordinateur (souris détectée : pointer:fine, ou écran ≥ 900 px), la barre revient
     à la ligne autant que nécessaire : les 9 boutons sont toujours visibles, sans glissement.
     Vérifié : 1 ligne à 1220 px, 2 lignes à 700 px, 3 lignes à 420 px, 9/9 boutons visibles.
   • Sur téléphone (tactile), on conserve la barre sur une seule ligne que l'on fait glisser.
   • Le voile dégradé (mask-image) est supprimé : sur certains navigateurs il pouvait rendre
     des boutons invisibles alors que la place existait. Il est remplacé par une barre de
     défilement fine et visible (7 px) quand les boutons dépassent.
   • .toolbar reçoit width:100% et max-width:none pour qu'aucune largeur héritée ne le limite.
   → v108 (29/11) : AIDE RÉÉCRITE (14 rubriques) pour refléter l'état actuel du programme.
   • Nouvelle rubrique « Barre de boutons » : barre collée sous l'en-tête, pleine largeur,
     retour à la ligne sur ordinateur, glissement sur une ligne au doigt, fine barre bleue.
   • Rubriques actualisées : Calendrier (mois ajoutés automatiquement en haut/en bas),
     Liste / Imprimer (tri Date/km/D+/Orientation, second clic = ordre inverse sauf Date),
     Vue (fond de carte embarqué, champ 👥, clic → fiche, ↩ Retour, filtres Jours et Vent,
     message si vide), Fiche circuit (boutons de la barre + profil altimétrique interactif),
     Jours (Tout cocher / Tout décocher, cases synchronisées), Vent, Recherche commune,
     Aujourd'hui (calendrier ET liste), Importer un GPX, Mes parcours, Effectifs (0 ou vide
     = suppression partout), Météo (heures hiver/été détaillées), Hors-ligne (IndexedDB).
   • En-tête de la fenêtre : « mise à jour du 29/11/2026 ».
   → v108b (29/11) : ajout circuit vscb_2026_11_28.gpx dans circuits_gpx.json.
   • Fichier contenant les métadonnées du GPX : km (48,3 km), asc (0 m), ori (ESE → ONO), ns (ESE).
   • Clé d"accès : 2026-11-28#8,3 (format date\#numéro_circuit).
   • Intégré dans le zip telephone (217 Ko) et poussé sur GitHub.
   → v108c (29/11) : mise à jour effectifs.json sur GitHub.
   • Fichier effectifs.json poussé sur main avec entrée 2026-11-28#R : 6 cyclistes.
   • Date du fichier : 2026-11-29.
   • Les effectifs à 0 ou vide sont supprimés partout (calendrier, vue, panneau, export).
   → v108d (30/11) : INCIDENT circuits_gpx.json — message « Tracés GPX indisponibles ».
   • Cause : circuits_gpx.json avait été écrasé par un petit fichier de métadonnées (177 octets)
     au lieu de garder sa structure réelle {v, date, pts, full}. appliqueGpx() ne trouvait donc
     plus data.pts → 0 tracé chargé → écran d'alerte « pas de connexion et aucune copie locale »
     alors que la connexion était bonne.
   • Correction : fichier restauré à l'identique depuis le commit 8a57a38 (v93) : 11,7 Mo,
     156 tracés dans pts et 156 dans full. Vérifié en ligne : 158 tracés chargés avec points,
     écran de chargement masqué, plus aucun message d'erreur.
   • RAPPEL : circuits_gpx.json ne contient QUE les tracés officiels des circuits, au format
     {v, date, pts:{clé:[lat,lon,alt]}, full:{clé:[lat,lon,alt]}}. Ne jamais y écrire autre chose.
   • Le parcours roulé du 28/11/2026 (vscb_2026_11_28.gpx, 48,3 km, D+ 281 m, 303 pts) est publié
     au bon endroit : parcours_roules_vscb.json → clé 2026-11-28#R (les parcours roulés ne vont
     pas dans circuits_gpx.json). Effectif associé : 6 cyclistes.
   • Zip téléphone reconstruit avec le fichier complet (2,7 Mo).
   → v109 (30/11) : mode sombre, accessibilité et finitions (3 points retenus sur les 10 demandés).
   • Mode sombre 🌓 : bouton en fin de barre (☀️ une fois activé). Palette sombre dérivée des
     couleurs du club (fond #0b1220, cartes #141d2f, orange éclairci #fb923c pour rester lisible).
     Choix mémorisé dans localStorage (« vscb_theme ») ; sans choix explicite, on suit le réglage
     du système (prefers-color-scheme). Script appliqué AVANT l'affichage → aucun clignotement.
     L'impression reste toujours en clair, même si le mode sombre est actif.
   • Accessibilité : anneau de focus visible au clavier (3 px ambre), aria-expanded sur les boutons
     qui ouvrent un panneau (Commune, Vent, Parcours, Effectifs, Aide, Jours), aria-pressed sur
     Liste et Vue, aria-modal sur les fenêtres, aria-live sur les messages (recherche, chargement,
     toast Vue), aria-label sur tous les champs d'effectif. Contraste renforcé de l'orange sur fond
     clair : #ea580c → #c2410c pour les textes (l'orange du club reste sur les traits et aplats).
   • Finitions : défilement fluide global, transitions douces des boutons et des lignes (léger
     soulèvement au survol), respect de « animations réduites » (prefers-reduced-motion).
   • Non retenus après analyse : Leaflet (casserait le fonctionnement hors-ligne et le fond OSM
     partagé de la v99), grille de cartes auto-fit (casserait la liste une ligne par jour), tableau
     HTML filtrable (la vue 📃 Liste + recherche + filtres Jours/Vent le font déjà), tri des colonnes
     (déjà présent : Date/km/D+/Orientation), en-tête fixe et logo (déjà en place).
   • Aide : nouvelle rubrique « 🌓 Mode sombre » (15 rubriques), note datée du 30/11/2026.
   • Vérifié : node --check OK sur les 2 scripts, bascule clair/sombre (fond #f8fafc ↔ #0b1220),
     aria-expanded Aide true→false, 10 boutons visibles en 1261 px, 15 rubriques d'aide,
     zip 2 777 Ko (md5 identique).
   → v110 (01/12) : passage Liste → Vue aligné sur la même sortie.
   • Cause du décalage signalé : en quittant la liste, #listView restait affichée sous la vue
     (display:block) et la page gardait l'ancienne position de défilement ; la vue, elle,
     commence toujours au 4 octobre. Le haut de l'écran ne correspondait donc pas.
   • Correction : la liste est refermée proprement (impression, barre, bouton Liste) et la vue
     s'ouvre sur la même sortie que celle qui était en haut de l'écran précédent :
       - depuis la liste : même ligne (data-key, donc même circuit si deux le même jour) ;
       - depuis le calendrier : même journée ;
       - si la sortie est masquée par les filtres 📅 Jours / 🧭 Vent, on se cale sur la
         première sortie suivante réellement affichée.
   • Quitter la vue (bouton 👁️) ramène à l'écran d'origine (liste ou calendrier) à la même
     position ; ↩ Retour depuis une fiche ramène dans la vue à la même place, y compris avec
     le bouton ‹ du navigateur.
   • 📅 Aujourd'hui fonctionne aussi dans la vue : place la prochaine sortie en haut.
   • Correction annexe : les recalages automatiques (mois courant au démarrage, Aujourd'hui)
     pouvaient continuer à faire défiler la page après un changement d'écran (saut de ~6 000 px
     observé en passant très vite de la liste à la fiche). Ils s'arrêtent maintenant dès que
     leur cible est masquée ou qu'un autre recalage démarre.
   • Aide : rubrique 👁️ Vue complétée (alignement et retour à la même place).
   • Vérifié : liste 2027-02-21 → vue 2027-02-21, liste masquée ; fermeture → liste à la même
     position ; calendrier 2027-01-19 → vue 2027-01-19 ; Aujourd'hui dans la vue → 01/12/2026 ;
     vue vide (lundi seul) → message + calendrier ; aucune erreur console ; zip 2 778 Ko.
   → v111 (01/12) : flèche de vent allégée.
   • Le cercle autour de la flèche garde son contour orange (rgba(234,88,12,.45)) et sa forme,
     mais son fond passe de l'orange clair (#fdba74) au blanc : dessin plus léger, flèche orange
     toujours lisible. En mode sombre, le fond devient celui de la page (#0f172a) pour éviter
     un rond blanc trop lumineux, le contour et la flèche restant orange clair.
   • Concerne les lignes météo du calendrier (et donc la même puce partout où la météo s'affiche).
   • Vérifié : fond rgb(255,255,255) en clair, cercle 50 %, flèche #c2410c, bordure orange ; zip 2 778 Ko.
   → v112 (01/12) : suppression de la vue Liste, tri et impression reportés dans la vue cartes.
   • Demande : ne garder qu'une seule vue, celle où les circuits sont affichés en miniature.
   • Retirés : bouton 📃 Liste / Imprimer, conteneur #listView, barre #listActions, styles et
     code (contenuListe, buildList, afficherListe…), entrées d'historique « liste », classe
     body.printing. Le « ↺ retour liste » de la fiche circuit disparaît aussi.
   • Ajoutés à la vue 👁️ : une barre dédiée sous les boutons avec 📅 Date, 📏 km, ⛰️ D+,
     🧭 Orientation et 🖨️ Imprimer / PDF. Re-clic sur km / D+ / Orientation : ordre inverse.
     Le tri est mémorisé pendant la session ; une note explique l'ordre en cours.
   • Impression : les mini-cartes, les champs d'effectif et la barre sont masqués ; en-tête
     « VSCB 2026-2027 — … » puis une sortie compacte par ligne (date, circuit, km, D+, orientation,
     météo, communes), dans l'ordre de tri choisi. Toujours en clair, même en mode sombre.
   • Conservé de la v110 : ouverture de la vue sur la sortie en haut du calendrier, retour à la
     même place, retour d'une fiche à la même position. 📅 Aujourd'hui choisit désormais la
     prochaine sortie quel que soit le tri en cours.
   • Aide : « 📃 Liste / Imprimer » remplacée par « 🖨️ Tri et impression » ; rubriques Calendrier,
     Vue et Aujourd'hui mises à jour (toujours 15 rubriques).
   • Vérifié : 158 cartes, tri km 48,3 km → 86 km puis ordre inverse, retour au 04/10 en tri date,
     Aujourd'hui → mardi 1er décembre 2026 en haut, impression simulée (en-tête visible, cartes et
     barre masquées), vue vide → message + calendrier, recherche → vue → retour aux résultats,
     aucune erreur console ; zip 2 778 Ko.
   → v113 (01/12) : bouton ➕ Insérer — ajouter ou retirer un circuit sur une date.
   • Demande : sur une date, pouvoir ajouter un circuit et le supprimer (hors Mardi/Dimanche).
   • Solution retenue : un fichier séparé sorties_ajoutees_vscb.json, fusionné avec le calendrier
     officiel ; DATA reste dans le HTML et les 104 sorties du programme restent intouchables.
   • Trois entrées : ➕ à droite de chaque journée, ➕ Insérer dans la barre de la vue 👁️,
     ➕ Circuit dans la fiche. Même fenêtre : date, libellé, distance, communes, D+ et orientation,
     avec un GPX / KML / TCX facultatif qui remplit km, D+, orientation et communes traversées.
   • La sortie ajoutée apparaît aussitôt partout : calendrier, vue, recherche, filtre vent,
     effectifs et impression. La corbeille 🗑 (vue et fiche) ne s'affiche que sur ces circuits.
   • Mémorisation sur l'appareil (vscb_sorties, vscb_sorties_suppr), ⬇ Sauvegarder JSON /
     ⬆ Charger JSON ; un retrait est mémorisé pour ne pas revenir depuis le fichier publié.
   • Nouveau fichier publié sorties_ajoutees_vscb.json (vide au départ), chargé au démarrage ;
     .gitignore complété. Aide : rubrique « ➕ Insérer un circuit » ajoutée (16 rubriques).
   • Vérifié : ajout sans GPX puis avec GPX (km/D+/orientation/communes calculés), date libre
     (y compris hors Mardi/Dimanche), refus libellé vide ou en double, persistance après
     rechargement, recherche, carte + 🗑 dans la vue, retour fiche → vue après ajout, circuit
     officiel sans 🗑, export/import JSON, zéro erreur console ; zip 2 782 Ko.
   → v114 (02/12) : la vue cartes devient l'écran unique (suppression du calendrier).
   • Demande : supprimer aussi la liste des journées (le calendrier) et ne garder que les cartes.
   • Retirés : bouton 👁️ Vue, fonction toggleVue, affichage du calendrier au démarrage. Le bouton
     ↩ Calendrier complet devient ↩ Toutes les sorties.
   • La page s'ouvre directement sur les cartes, calées sur la prochaine sortie (ou le début de
     saison) ; 📅 Aujourd'hui y ramène ; le retour d'une fiche revient aux cartes, à la même place.
   • Recherche : les résultats remplacent les cartes ; ↩ Toutes les sorties (ou le retour du
     navigateur) revient aux cartes. Les filtres 📅 Jours et 🧭 Vent s'appliquent aux cartes ;
     si rien ne correspond, message + bouton « Afficher toutes les sorties ».
   • Impression inchangée (body.vue-active) ; message hors-ligne adapté aux cartes ; aide
     réécrite (13 rubriques, « 🖼️ Les cartes » remplace Calendrier et Vue).
   • Vérifié : démarrage sur les cartes, vent N filtre de moitié puis OFF restaure, recherche
     Chizé → 66 résultats → fiche → retour résultats → cartes, ajout ➕ Insérer visible dans les
     cartes avec la barre conservée, impression (en-tête, mini-cartes masquées), zéro erreur
     console ; zip 2 746 Ko.
   → v115 (02/12) : direction du vent visible sur les cartes.
   • Demande : en mode cartes, la direction du vent n'apparaissait pas (seuls température et vitesse).
   • Chaque carte affiche désormais, sur la ligne météo, une flèche orientée (sens où va le vent)
     suivie de « 15 km/h de ENE » ; l'info-bulle précise « Vent 15 km/h venant du ENE ».
   • Même convention que les lignes météo du calendrier (flèche = sens du vent, 16 directions).
   • Vérifié : carte du 06/12 « 🌡️ 2° · 15 km/h de ENE », flèche rotate(250deg) pour un vent de 70°,
     aucune erreur console ; zip 2 746 Ko.
   → v116 (02/12) : bouton 👥 Effectifs rétabli sur l'écran des cartes.
   • Depuis la v114, le bouton était masqué avec le calendrier (ancienne règle : visible seulement
     quand #calView était affiché) : impossible d'ouvrir le panneau et de sauvegarder les effectifs.
   • La règle conditionnelle est supprimée : 👥 Effectifs reste dans la barre sur les cartes et
     dans les résultats ; il ouvre toujours la liste, ⬇ Sauvegarder JSON et ⬆ Charger JSON.
     Il reste masqué dans la fiche circuit et le roadbook, comme les autres boutons de la barre.
   • Vérifié : bouton visible au démarrage, panneau + sauvegarde/chargement ouverts, fiche →
     retour aux cartes avec le bouton toujours présent, zéro erreur console ; zip 2 746 Ko.
   → v117 (02/12) : la sélection du panneau Vent filtre les cartes.
   • Demande : lors de la sélection des circuits selon le vent, seuls ceux retenus doivent
     apparaître dans la vue cartes.
   • Choisir une direction affiche déjà uniquement les circuits compatibles ; désormais, cliquer
     un circuit dans la liste le « retient » (max 5) et les cartes ne gardent que les jours retenus,
     en croisant avec les circuits compatibles au vent. Un second clic l'ôte ; sans sélection,
     toutes les correspondances restent affichées.
   • Le panneau ne vide plus la sélection à sa réouverture ; le bouton 🧭 Vent N affiche le nombre
     de jours retenus (ex. « Vent N · 2 »). Le clic dans la liste ne bascule plus vers l'ancienne
     pile de fiches : les cartes se mettent à jour derrière le panneau.
   • Aide « 🧭 Filtre vent » réécrite.
   • Vérifié : vent N 158→83, sélection d'un jour 83→2 cartes (2 circuits du même jour), sélection
     conservée après fermeture/réouverture du panneau et retour de fiche, désélection 2→83, OFF
     →158, aucune ouverture de la pile, zéro erreur console ; zip 2 746 Ko.
    → v118 (03/12) : page 📊 Statistiques inspirée du récapitulatif Suunto.
    • Demande : un bandeau S / M / A / 30 J, un calendrier avec un point rouge sur les jours
      d'activité, puis le nombre d'exercices, la distance et le gain d'élévation. Pas de flèches
      ◀ ▶ : un clic sur la période suffit. Règles validées : un exercice = un circuit ; A = année
      civile ; statistiques calculées sur les effectifs saisis.
    • Bouton 📊 Stats dans la barre (visible sur les cartes et les résultats, masqué dans la fiche
      circuit et le roadbook). La page affiche : S = semaine en cours (lundi→dimanche), M = mois
      en cours, A = année civile, 30 J = 30 derniers jours (aujourd'hui inclus).
    • Calendrier adapté à la période : semaine, mois, année entière (12 mini-mois) ou 30 jours.
      Point rouge sur chaque journée avec au moins un exercice ; sa taille suit le nombre de
      participants. Aujourd'hui est encadré en orange. Chaque point a une info-bulle et un libellé
      accessible (ex. « mardi 1 décembre 2026 : 1 exercice, 9 participants »).
    • Synthèse : exercices, journées actives, distance totale et moyenne par exercice, D+ total et
      moyen, participants total et moyen. Tableau « Détail des exercices » : date, circuit,
      distance, D+, participants. Distances et D+ viennent des tracés GPX (TRACKS), avec repli sur
      le km du circuit.
    • 🖨️ Imprimer / PDF n'imprime que la page de statistiques (en-tête, période, calendrier, KPI et
      tableau), en clair même en mode sombre ; les boutons et le sélecteur de période sont masqués.
      Mode sombre pris en charge. L'aide compte 16 rubriques (nouvelle rubrique « 📊 Stats »).
    • Intégration : le retour navigateur ‹ ramène aux cartes ; ↩ Toutes les sorties aussi. Une
      recherche ou le filtre 🧭 Vent quitte les statistiques. Les totaux se rafraîchissent après
      une saisie d'effectif ou le chargement des parcours roulés/effectifs publiés.
    • Vérifié : 2026 → 4 exercices, 262,5 km, 1 731 m, 18 participants (4 journées) ; M décembre
      sans effectif → 0 + message d'aide ; S semaine du 30/11 au 06/12 → 0 ; 30 J → 4 points ;
      ajout d'un effectif de test le 01/12 → 1 exercice/66,1 km/435 m/9 participants puis retrait ;
      modification d'effectif 18→19→18 en direct ; fermeture et retour navigateur → 158 cartes ;
      recherche Coulon puis retour → 158 cartes ; vent → cartes + panneau ; impression testée en
      PDF (2 pages, uniquement les stats, totaux 262,5 km/1 731 m/18) ; mode sombre ; zéro erreur
      console ; zip 2 751 847 octets, HTML md5 317788245348d776077ebf7a61668768.
    → v119 (03/12) : REMPLACEMENT GPX CIRCUIT 9.2 DU 1/12/2026 — le fichier
      suuntoapp-Cycling-2026-12-01T12-36-45Z.gpx (57,3 km, D+ 317 m, 529 pts) remplace
      le tracé officiel du circuit 9.2 du mardi 1/12/2026 (66,1 km, D+ 435 m) dans
      circuits_gpx.json et TRACKS (km 66,1 → 57,3, D+ 435 → 317, min 3 → −1,
      max 78 → 76, orientation SE → NO remplacée par SSE → NNO). Le tracé roulé
      passe par Frontenay / Amuré / Sansais / Magné (et non par Coulon / la Garette).
      Communes traversées recalculées par limites communales : Beauvoir –
      La Foye-Monjault – Vallans – Epannes – Frontenay – Amuré – Sansais – Magné –
      Frontenay – St Symphorien – Aiffres – Fors – Marigny – Beauvoir (14 passages).
      DATA (km 63 → 57, stops, geo, route) mise à jour en conséquence.
      Vérifié : 529 trkpt + 14 wpt dans le GPX téléchargé, analyse 57,3 km / 317 m /
      −1–76 m, orientation SSE → NNO, stats 2026-12-01 = 57,3 km / 317 m / 9 participants
      (avec effectif), zéro erreur console ; zip 2 747 326 octets, HTML md5
      585fcc3082720fee7730e5cc81230efb.
    → v120 (03/12) : MISE À NIVEAU DU FICHIER D'AIDE (📖 Aide).
    • Demande : actualiser l'aide compte tenu des dernières évolutions.
    • « 🖼️ Les cartes » précise que les cartes sont désormais l'écran unique (plus de
      calendrier séparé). « Fiche circuit » ajoute le bouton ♻️ Tracé officiel (après un
      import). « 📊 Stats » détaille : un exercice = un circuit avec au moins un participant,
      une sortie sans participant n'est pas comptée, période A (année civile) sélectionnée
      par défaut, distance et D+ d'après les tracés GPX, calendrier adapté à la période.
      « 🌦️ Météo » décrit la direction du vent affichée sur chaque carte (flèche orientée,
      vitesse et provenance, ex. « 15 km/h de ENE », 16 directions) et l'info-bulle.
    • Date du panneau passée au 03/12/2026. Toujours 16 rubriques.
    • Vérifié : panneau ouvert, 16 rubriques, contenus Météo/Stats conformes, zéro erreur
      console ; zip 2 747 485 octets, HTML md5 903e3c33ca4addc0fc59279e140764e0.
    → v121 (04/12) : AIDE COMPLÉTÉE (liste des boutons, effectifs, date).
    • « 🧭 Barre de boutons » énumère désormais les boutons réellement présents :
      🔍 Commune, 🧭 Vent, 📅 Aujourd'hui, 💾 Mes parcours, 👥 Effectifs, 📊 Stats,
      📖 Aide, 📅 Jours et 🌓 ; précision que la fiche circuit et le roadbook ne
      gardent que les boutons utiles.
    • « 👥 Effectifs » mentionne les boutons ⬇ Sauvegarder JSON et ⬆ Charger JSON du
      panneau, et la mise à jour automatique depuis effectifs.json publié au démarrage.
    • Date du panneau passée au 04/12/2026. Toujours 16 rubriques.
    • Vérifié : panneau ouvert, 16 rubriques, liste des boutons complète, contenus
      Effectifs/Météo/Stats/Fiche conformes, zéro erreur console ; zip 2 747 576 octets,
      HTML md5 9d929d89afe909e4d7f55a825f5d4431.
    → v122 (04/12) : APERÇU DE LA VUE LISTE AU DÉMARRAGE SUPPRIMÉ.
    • Demande : au lancement, la vue liste (calendrier) apparaissait furtivement avant les
      cartes, alors qu'elle ne doit plus exister.
    • Cause : le voile de chargement (#gpxLoading) était retiré avant les `await`
      (parcours publiés, sorties ajoutées) qui précèdent demarrerVue() ; la liste, déjà
      reconstruite par renderMonth(), restait visible pendant ces attentes.
    • Correctif : #calView est masqué dès le HTML (style="display:none") ; le voile de
      chargement n'est retiré qu'après demarrerVue(), une fois les cartes rendues.
    • Vérifié (jsdom + fetch simulé) : état initial voile visible / liste masquée / cartes
      masquées ; au retrait du voile, cartes déjà affichées (156) et liste toujours masquée ;
      aucun aperçu de la liste, zéro erreur console ; zip 2 747 623 octets, HTML md5
      3c8e18e2d57b4bdec65361537a5dce56.
    → v123 (04/12) : ANIMATION D'ACCUEIL — LE LOGO VSCB DANS UN TOURBILLON.
    • Demande : avant l'affichage des cartes, une petite animation avec le logo VSCB
      qui s'enroule dans un tourbillon.
    • L'écran de chargement (#gpxLoading) devient cette animation : le logo VSCB de
      l'en-tête (image réutilisée à l'identique, jamais modifiée) est posé sur une
      pastille blanche au centre de trois anneaux colorés (orange, cyan, bleu) qui
      tournent en sens alternés, avec un halo pulsé. Pendant le chargement, le logo
      flotte et pivote doucement.
    • Quand les cartes sont prêtes, le logo est aspiré : rotation rapide (900°),
      réduction à zéro et flou, les anneaux se dilatent et se dissipent, puis le voile
      s'efface en 0,65 s et révèle les cartes. Durée minimale de 0,8 s pour que
      l'animation reste visible même sur un chargement rapide.
    • Respect de « animations réduites » : sans mouvement, le voile est simplement
      retiré dès les cartes prêtes. Le voile reste affiché en cas d'erreur de
      chargement, avec le bouton Réessayer.
    • Vérifié : logo identique à celui de l'en-tête, 3 anneaux, classe .sortie ajoutée
      puis retirée, voile masqué après les cartes (156), aucun aperçu de la liste,
      zéro erreur console ; rendu contrôlé dans le navigateur (logo + tourbillon) ;
      zip 2 748 918 octets, HTML md5 fab738f17ce574e207a8206b39a4d35f.
    → v124 (04/12) : MODE SOMBRE DE LA FICHE CIRCUIT CORRIGÉ.
    • Demande : en mode nuit, dans la fiche d'un circuit, le kilométrage, le dénivelé
      positif et l'orientation (en gras) s'affichaient en noir sur un fond noir.
    • Cause : la règle .trackinfo b{color:#173b26} (vert très foncé) n'avait pas
      d'équivalent sombre, alors que le bloc .trackinfo devient sombre. De plus,
      #circView .cir (sélecteur d'ID) gardait un fond blanc translucide en mode sombre,
      ce qui laissait le texte clair de la carte peu lisible.
    • Correctif : en mode sombre, les valeurs en gras de .trackinfo passent en orange
      clair (#fdba74) et la carte #circView .cir reçoit le même fond sombre que les
      autres cartes (rgba(20,29,47,.88)).
    • Vérifié dans le navigateur (mode sombre, circuit 1.1) : gras #fdba74 sur fond
      rgba(20,29,47,.88), carte et titre clairs, contraste conforme ; jsdom sans
      erreur ; zip 2 748 951 octets, HTML md5 c7969ef20c64698863081895a1240def.
    → v125 (04/12) : ROADBOOK LISIBLE EN MODE SOMBRE.
    • Demande : en mode nuit, les étapes intermédiaires du roadbook (et plus largement
      son texte) apparaissaient en vert foncé / noir sur fond noir.
    • Cause : le roadbook possède son propre <style> avec des couleurs fixes
      (#1c2430 pour le texte, #173b26 pour les titres de blocs et les valeurs en gras),
      alors que #rbView passe sur un fond sombre. Ces règles n'avaient aucun équivalent
      en mode sombre.
    • Correctif : ajout d'un bloc @media screen réservé au mode sombre : texte du
      roadbook en clair (#e8eef7), titres de blocs et valeurs des puces en orange clair
      (#fdba74), puces sur fond sombre, lignes du tableau en clair, ligne Beauvoir en
      orange foncé avec texte blanc, pied de page en gris clair. Les règles sont
      limitées à l'écran : l'impression reste entièrement en clair.
    • Vérifié dans le navigateur (mode sombre, roadbook du circuit 1.1) : 11 lignes,
      étapes intermédiaires en rgb(226,232,240), titres/valeurs en rgb(253,186,116),
      ligne Beauvoir blanche sur rgb(180,83,9) ; aucune erreur ; zip 2 749 075 octets,
      HTML md5 d5375c1bc2f17f4f57d2d7ab23ab5606.
    → v126 (04/12) : BARRE DE FONCTIONS SUR 2 LIGNES MAXIMUM SUR TÉLÉPHONE.
    • Demande : en vue cartes sur téléphone, les icônes de fonction devaient tenir sur
      deux lignes au maximum, éventuellement avec une deuxième ligne coulissante comme
      la première.
    • La barre principale (🔍 Commune, 🧭 Vent, …) était déjà une ligne coulissante ;
      la ligne de tri et d'actions (📅 Date, 📏 km, ⛰️ D+, 🧭 Orientation, ➕ Insérer,
      🖨️ Imprimer / PDF) passait à la ligne et pouvait occuper deux lignes à elle seule.
    • Correctif : sur téléphone (pointeur tactile et largeur < 900 px), cette deuxième
      ligne ne passe plus à la ligne : elle glisse horizontalement comme la première,
      avec la même fine barre de défilement bleue (et son équivalent sombre). Le bouton
      Imprimer n'est plus repoussé à droite. La barre tient ainsi sur exactement deux
      lignes. Sur ordinateur, le retour à la ligne reste inchangé.
    • Aide mise à jour (rubrique « Barre de boutons »).
    • Vérifié dans le navigateur en forçant la règle média téléphone : #vueActions en
      nowrap, 6 boutons sur une seule ligne, débordement horizontal actif
      (576 px de contenu pour 336 px visibles), barre sur 2 lignes ; aucune erreur ;
      zip 2 749 257 octets, HTML md5 0f0e0476281eb2c8270f4779a7df8e05.
    → v127 (04/12) : LES STATISTIQUES SUIVENT LE FILTRE « JOURS ».
    • Demande : les statistiques doivent tenir compte des jours sélectionnés avec 📅 Jours ;
      par exemple, si seul mardi est coché, les stats doivent se limiter aux mardis avec
      participants.
    • Correctif : stCollecte() écarte désormais toute sortie dont le jour de la semaine
      n'est pas dans joursSelectionnes, en plus du filtre de période et de l'effectif > 0.
      Les totaux (exercices, km, D+, participants), les moyennes, les journées actives,
      le calendrier (points rouges) et le tableau de détail suivent donc le filtre.
    • Le sous-titre indique les jours pris en compte (« Année civile 2026 · jours : mardi »),
      et une note le rappelle dans le calendrier. Si aucun jour n'est coché, la page
      l'indique clairement. Modifier 📅 Jours pendant que les stats sont ouvertes les
      recalcule immédiatement.
    • Aide mise à jour (rubriques « 📅 Jours » et « 📊 Stats »).
    • Vérifié dans le navigateur avec 5 effectifs connus (3 mardis, 2 samedis) :
      tous les jours → 5 exercices, 319,8 km, 2 048 m, 27 participants ;
      mardi seul → 3 exercices, 190,5 km, 1 199 m, 19 participants et 3 points rouges
      (17/11, 24/11, 01/12) ; aucun jour → 0 et message explicite ; aucune erreur ;
      zip 2 749 555 octets, HTML md5 97fbbcbf7e51cca0bf0076818aa6332e.
    → v128 (04/12) : MESSAGE CLAIR QUAND AUCUN JOUR N'EST SÉLECTIONNÉ.
    • Ajustement du filtre Jours des statistiques : si l'utilisateur décoche tous les
      jours, la page n'invite plus à saisir des effectifs mais affiche « Aucun jour
      n'est sélectionné dans 📅 Jours. Cochez au moins un jour pour afficher les
      statistiques. »
    • Vérifié dans le navigateur : mardi seul → 3 exercices, 190,5 km, 1 199 m,
      19 participants ; aucun jour → 0 et message dédié ; aucune erreur ;
      zip 2 749 627 octets, HTML md5 512943fc645844790906ecb5d722bf97.
    → v129 (04/12) : CARTES PLUS COMPACTES SUR TÉLÉPHONE.
    • Demande : en vue cartes sur téléphone, l'affichage prenait trop de hauteur ; réduire
      l'espace entre les lignes et entre le bas de la carte et les libellés
      « Circuit X.X » / date.
    • Correctif (uniquement ≤ 760 px) : la carte miniature passe de 220 à 200 px ; le
      grand espace de 16 px entre la carte et les infos est supprimé (gap 0) et le
      rembourrage haut des infos passe de 16 à 7 px, soit 7 px seulement entre le bas
      de la carte et le titre. Les espacements internes passent de 10 à 5 px, le
      séparateur de 12 à 1 px de marge, la météo de 8 à 5 px, les puces de communes de
      6 à 4 px (et sont un peu plus compactes). La marge entre deux cartes passe de
      24 à 12 px, et les marges de la vue de 20 à 10 px. Les tailles de titre/date/
      météo/communes sont légèrement réduites.
    • Résultat mesuré à 360 px de large : carte de 421 px de haut (environ 100 px de
      moins qu'avant), 7 px entre la carte et le titre, carte miniature de 200 px.
      L'ordinateur (au-delà de 760 px) reste inchangé.
    • Vérifié : règle média téléphone forcée, styles calculés conformes, 158 cartes
      affichées, aucune erreur ; zip 2 749 732 octets, HTML md5
      292015c5b467769cfb5ebd770dc31599.
    → v130 (05/12) : DÉTAIL DES EXERCICES LISIBLE SUR TÉLÉPHONE.
    • Demande : dans Stats → « Détail des exercices », afficher le mois sur 3 caractères
      et rapprocher le nombre de participants pour qu'il reste visible sans faire
      défiler le tableau horizontalement, sur téléphone uniquement.
    • Correctif (uniquement ≤ 760 px) : la date passe de « 17 novembre 2026 » à
      « 17 nov 2026 » (mois abrégé, année conservée, jour de la semaine toujours sur
      sa petite ligne). Le tableau utilise une mise en page fixe avec des colonnes
      proportionnelles (date 30 %, circuit 22 %, distance 17 %, D+ 13 %,
      participants 18 %), des rembourrages et des tailles de police réduits, et des
      en-têtes courts « Dist. » / « Part. » sur mobile. Les libellés longs restent
      affichés sur ordinateur, où rien ne change.
    • Résultat mesuré à 360 px : tableau de 330 px dans un panneau de 358 px, aucun
      débordement (scrollWidth = clientWidth), colonne Participants entièrement
      visible. À 320 px : tableau de 290 px dans un panneau de 318 px, toujours sans
      défilement horizontal.
    • Vérifié : 5 exercices, 319,8 km, 2 048 m, 27 participants (totaux inchangés) ;
      dates « 17 nov 2026 » … « 1 déc 2026 » ; aucune erreur console ;
      zip 2 750 264 octets, HTML md5 d62bda0d0d4ecbc3dfbaaeb9b11eed2e.
    → v131 (05/12) : PUBLICATION DU CIRCUIT DU 05/12/2026 ET DES EFFECTIFS.
    • Demande : remonter sur GitHub l'effectifs.json mis à jour et intégrer le fichier
      Circuit_05_12_2026.gpx dans circuits_gpx.json.
    • Effectifs : effectifs.json publié tel quel (date 2026-12-05, 6 sorties dont
      « 2026-12-05#C_261205 » = 4 participants).
    • Tracé : le GPX (832 points) est ajouté à circuits_gpx.json sous la clé
      « 2026-12-05#C_261205 » (v 39, date 2026-12-05, 157 clés au lieu de 156,
      pts et full = 832 points). Analyse : 44,7 km, D+ 274 m, altitude 44–99 m,
      orientation E → O. Communes traversées : Beauvoir – Villiers en Bois – Chizé –
      Brieuil s/Chizé – Secondigné-sur-Belle – Périgné – Secondigné-sur-Belle –
      Brûlain – Secondigné-sur-Belle – Fosses – Marigny – Beauvoir.
    • Pour que la sortie existe aussi dans le calendrier, elle est publiée dans
      sorties_ajoutees_vscb.json (clé 2026-12-05#C_261205, même tracé, mêmes communes,
      km/D+/orientation/min/max), avec t = 1796491047323. Sans cette entrée, la clé
      d'effectif et le tracé GPX resteraient invisibles sur les autres appareils.
    • Vérifié sur la page locale puis en ligne : 159 cartes, circuit « C_261205 »
      présent le 05/12, fiche avec 12 communes et 832 points, effectif 4 ; statistiques
      2026 → 6 exercices, 364,5 km, 2 322 m, 31 participants ; aucune erreur console.
    • HTML inchangé (md5 d62bda0d0d4ecbc3dfbaaeb9b11eed2e) ; zip 2 764 622 octets
      avec circuits_gpx v39 et la nouvelle clé.
    → v132 (05/12) : CORRECTION — UN GPX IMPORTÉ NE VA PAS DANS circuits_gpx.json.
    • Constat : un tracé écrit dans circuits_gpx.json est un fichier statique publié :
      le programme ne peut plus le retirer. Il faisait en plus doublon avec le tracé
      déjà porté par sorties_ajoutees_vscb.json.
    • Correction : la clé 2026-12-05#C_261205 est retirée de circuits_gpx.json
      (v 40, 156 tracés officiels, identiques à ceux d'avant v131). Le GPX du 05/12
      reste dans sorties_ajoutees_vscb.json, le fichier prévu pour les sorties ajoutées :
      la corbeille 🗑 peut donc retirer la sortie ET son tracé.
    • retirerAjout() supprime aussi le TRACKS/FULLPTS local et le parcours importé de
      même clé (IMPORTS + parcours_roules_vscb.json), avec note de suppression : une
      sortie retirée ne revient plus sous forme de « parcours roulé ».
    • Statistiques : un effectif sans circuit correspondant (sortie retirée) n'est plus
      compté. Le chargement des sorties publiées rafraîchit les statistiques ouvertes.
    • Vérifié sur une copie locale sans parcours_roules : 159 cartes, fiche C_261205
      (44,7 km, 274 m, 12 communes, 832 points) servie par sorties_ajoutees ; après 🗑 :
      158 cartes, plus aucune trace, statistiques 5 exercices / 319,8 km / 2 048 m /
      27 participants ; après rechargement, la sortie ne revient pas malgré la clé
      encore présente dans effectifs.json.
    • HTML md5 247c658b075e12ad9ad298cc1c800e98 ; zip 2 750 439 octets avec
      circuits_gpx v40 (156 tracés).
    → v133 (05/12) : RENOMMAGE ET BASCULE DES SORTIES DU 21/11 ET DU 28/11.
    • Demande : renommer les circuits du 21/11/2026 en C_261121 et du 28/11/2026
      en C_261128, puis les faire passer de parcours_roules_vscb.json (parcours
      roulés) à sorties_ajoutees_vscb.json (sorties ajoutées).
    • Les deux sorties sont désormais des sorties ajoutées, avec leur tracé :
      21/11 → C_261121, 81,0 km, D+ 568 m, altitude 29–148 m, ONO → ESE,
      18 communes, 817 points ; 28/11 → C_261128, 48,3 km, D+ 281 m,
      altitude 31–95 m, NNO → SSE, 14 communes, 303 points.
    • Effectifs renommés dans effectifs.json : 2026-11-21#C_261121 = 2 et
      2026-11-28#C_261128 = 6 (mêmes valeurs qu'avant).
    • parcours_roules_vscb.json est vidé : les deux parcours roulés sont retirés,
      ainsi que le doublon du 05/12 déjà présent dans sorties_ajoutees_vscb.json.
    • Vérifié sur une copie locale neuve : 159 cartes, aucun import restant, trois
      sorties ajoutées (21/11, 28/11, 05/12) avec 817, 303 et 832 points ; totaux
      inchangés 6 exercices / 364,5 km / 2 322 m / 31 participants. Après retrait
      du 21/11 : 5 exercices / 283,5 km / 1 754 m / 29 participants, et la sortie
      ne revient pas après rechargement.
    • HTML inchangé (md5 247c658b075e12ad9ad298cc1c800e98) ; zip inchangé
      (2 750 439 octets). Seuls effectifs.json, sorties_ajoutees_vscb.json et
      parcours_roules_vscb.json sont publiés.
    → v134 (05/12) : MIGRATION DES APPAREILS APRÈS LE RENOMMAGE.
    • Sur un appareil déjà utilisé, le navigateur gardait les effectifs « #R » et les
      imports de parcours_roules_vscb.json : après la bascule, une carte ajoutée et une
      fiche roulée auraient pu apparaître en double le même jour.
    • migreEffectifs() reporte 2026-11-21#R → 2026-11-21#C_261121 et
      2026-11-28#R → 2026-11-28#C_261128 (la valeur déjà présente sous le nouveau
      libellé reste prioritaire), puis enregistre dans localStorage. La migration est
      aussi appliquée après le chargement de effectifs.json et après un ⬆ Charger JSON.
    • Les anciens imports 21/11#R et 28/11#R sont retirés du localStorage et marqués
      supprimés (vscb_gpx_suppr) : ils ne recréent plus de fiche « parcours roulé » en
      double. Le 05/12 déjà converti n'est pas touché.
    • Vérifié avec un localStorage simulant l'ancien état : aucun import R restant, une
      seule carte par date (C_261121 et C_261128), effectifs 2 et 6, totaux 6 exercices /
      364,5 km / 2 322 m / 31 participants ; aucune erreur console.
    • HTML md5 05c4a0c2f6852deff4dc4e225ff23a51 ; zip 2 750 859 octets.
    → v135 (06/12) : LE DÉFILEMENT D'UN PANNEAU NE DÉBORDE PLUS SUR LA PAGE.
    • Anomalie : dans l'aide, une fois la liste arrivée en haut (ou en bas), continuer à
      faire défiler au doigt ou à la molette entraînait l'écran des cartes situé derrière,
      alors qu'il n'avait pas le focus.
    • Correction : overscroll-behavior: contain sur les listes défilantes des panneaux
      (#helpListe, #effListe, #parcListe, #ventRes) et sur les fenêtres Jours/Ajouter.
      Le geste reste dans la liste quand elle est en butée ; au milieu, elle défile
      normalement.
    • Garde-fou JS (wheel + touch) pour les navigateurs sans overscroll-behavior
      (iOS < 16, anciens Firefox/Chrome) : le défilement n'est bloqué qu'en butée haute
      (geste vers le haut) ou basse (geste vers le bas), jamais au milieu.
    • Vérifié : aide ouverte et liste en haut, un défilement de -400 px laisse la page à
      sa position (scrollY 600) ; en bas, +400 px la laisse aussi à 600 ; au milieu, la
      liste défile (1288 → 1588) sans bouger la page. Panneau fermé, la page défile
      normalement (600 → 200). Aucune erreur console.
    • HTML md5 76b1be922c1850e0128c02f111a2faff ; zip 2 751 894 octets. Seul le HTML
      change (les données effectifs/sorties/parcours sont inchangées).
    → v136 (06/12) : CARTES COMPACTES, MINI-CARTE CADRÉE ET BOUTON + FLOTTANT.
    • Demande : à l'affichage des circuits, retrouver le visuel de la capture jointe
      (petite carte à gauche, sans les puces de communes), et remplacer le bouton
      « ➕ Insérer » de la barre par un bouton + sur l'écran, afin de voir au moins
      quatre journées au lieu d'une.
    • Chaque circuit tient maintenant sur une ligne compacte : vignette de 124 × 96 px
      sur ordinateur, 96 × 72 px sur téléphone, puis numéro, date courte, km, D+,
      orientation, effectif et météo. Les communes ne sont plus affichées sur les
      cartes : elles restent dans la fiche détaillée et dans l'impression.
    • La vignette est cadrée sur l'emprise du tracé (marge de 18 %, proportions de la
      vignette) au lieu de montrer toute la région : le tracé occupe la carte et reste
      lisible. Le fond de carte embarqué est agrandi et repositionné avec le même
      cadrage, donc l'image et le tracé restent alignés. Épaisseur du tracé et taille
      des repères start/arrivée recalculées pour rester constantes à l'écran.
    • Le bouton + flottant (bas à droite) ouvre la même fenêtre d'ajout que l'ancien
      bouton de la barre ; « ➕ Insérer » est retiré de la barre des cartes. Le bouton
      est masqué hors de la vue cartes et à l'impression. Une marge basse de 80 px
      (88 px sur téléphone) évite qu'il masque la dernière carte.
    • Aide mise à jour (ligne compacte, communes dans la fiche, bouton + flottant).
    • Vérifié sur ordinateur : 159 cartes, 8 visibles d'un coup, aucune erreur console,
      aucun viewBox ni style NaN. Sur téléphone 390 × 844 : 6 cartes visibles en haut,
      10 après défilement (5 journées), carte de 86 px, aucun débordement horizontal ;
      le bouton + ouvre bien la fenêtre d'ajout (date du jour). Mode sombre vérifié.
      Impression PDF : 20 pages, mini-cartes masquées, communes visibles, fond clair.
    • HTML md5 c558e8c9279f1cc48a22871de0cadfba ; zip 2 753 013 octets. Seul le HTML
      change (les données effectifs/sorties/parcours sont inchangées).
    → v137 (06/12) : LIGNE D'INFOS DU PROFIL — ALTITUDE CUMULÉE ET ICÔNES MOBILES.
    • Demande : sous le profil altimétrique, retirer « Restant : … jusqu'à Beauvoir »,
      ajouter l'altitude cumulée, et sur téléphone remplacer les libellés Altitude,
      Distance, Pente et Altitude cumulée par des pictogrammes comme sur la capture
      jointe.
    • La ligne affiche désormais, au passage du curseur ou du doigt : altitude,
      distance, altitude cumulée (dénivelé positif depuis le départ) et pente. La
      commune survolée reste affichée à la suite. « Restant » a disparu partout.
    • L'altitude cumulée suit le profil et se recale sur le D+ officiel affiché en
      haut de la fiche : la valeur en fin de parcours correspond exactement au D+
      (57,1 km → 430 m), malgré la simplification du profil.
    • Sur téléphone (≤ 760 px), les quatre libellés sont remplacés par de petites
      icônes SVG de 15 px : flèche + montagne (altitude), double flèche entre deux
      barres (distance), montagne pleine (altitude cumulée) et rampe (pente). Les
      libellés restent présents pour les lecteurs d'écran ; sur ordinateur, ils sont
      affichés normalement et les icônes sont masquées.
    • Vérifié sur ordinateur : à 30,2 km, 35 m / 30,2 km / 235 m / +1,5 % ; en fin de
      parcours, 430 m d'altitude cumulée, identique au D+ de la fiche. Sur téléphone
      390 × 844 : les quatre icônes tiennent sur une ligne de 26 px, aucun
      débordement horizontal. Mode sombre : icônes bleu clair lisibles. Aucune erreur
      console.
    • HTML md5 3b06a394a604b463b8edbb82c7ee5033 ; zip 2 753 810 octets. Seul le HTML
      change (les données effectifs/sorties/parcours sont inchangées).
    → v138 (06/12) : LIGNE D'INFOS VISIBLE DÈS L'OUVERTURE ET PLACÉE AU-DESSUS DU PROFIL.
    • Demande : afficher la ligne altitude / distance / altitude cumulée / pente dès
      l'apparition de l'écran, sans devoir toucher le profil, et la placer au-dessus
      du graphique au lieu de dessous.
    • La ligne est maintenant construite avec le profil et renseignée immédiatement
      avec les valeurs du départ : altitude de départ, distance 0 km, altitude cumulée
      0 m et pente du premier segment. Elle reste ensuite mise à jour au survol, au
      clic ou au glissement, comme avant.
    • Le bloc d'informations est placé avant le graphique, avec un trait pointillé de
      séparation sous la ligne. Les icônes mobiles et les libellés d'ordinateur sont
      inchangés.
    • Vérifié sur ordinateur et sur téléphone 390 × 844 : la ligne s'affiche sans
      aucune interaction (65 m / 0 km / 0 m / +0,0 % au départ), les quatre icônes
      tiennent sur une ligne de 27 px, aucun débordement horizontal, aucune erreur
      console. Le déplacement du curseur continue de mettre à jour les valeurs.
    • HTML md5 8c66eb4f48b6c5729df4284061bf4bbd ; zip 2 753 832 octets. Seul le HTML
      change (les données effectifs/sorties/parcours sont inchangées).
    → v139 (06/12) : LE CURSEUR DU PROFIL RÉAGIT DE NOUVEAU AU SURVOL, AU CLIC ET AU DOIGT.
    • Anomalie signalée : depuis la v138, la ligne d'informations ne se mettait plus à
      jour en survolant ou en touchant le profil.
    • Cause : la ligne ayant été déplacée au-dessus du graphique, le sélecteur
      profBox.querySelector("svg") trouvait d'abord la petite icône SVG de la ligne
      d'informations au lieu du graphique. Les écouteurs pointermove / pointerdown /
      click et le curseur bleu étaient donc attachés à l'icône, pas au profil.
    • Correction : le graphique porte maintenant la classe profil-svg et il est
      sélectionné explicitement (svg.profil-svg). Le curseur, la ligne pointillée et
      les mises à jour de valeurs sont de nouveau sur le bon élément.
    • Vérifié sur ordinateur : au départ 65 m / 0 km / 0 m / +0,0 % ; après un
      pointermove à 55 % 35 m / 30,2 km / 253 m / +1,5 % ; après un pointerdown à
      75 % 50 m / 42,3 km / 348 m / +3,3 % ; après un clic à 25 % 68 m / 12,1 km /
      86 m / +0,0 %. Sur téléphone 390 × 844 : un glissement met à jour la ligne
      (54 m / 33,2 km / 276 m / +0,6 %), les quatre icônes restent visibles au-dessus
      du graphique, aucun débordement horizontal, aucune erreur console.
    • HTML md5 052450ea28c7838372a6e6e4f5679e05 ; zip 2 753 844 octets. Seul le HTML
      change (les données effectifs/sorties/parcours sont inchangées).
    → v140 (07/12) : LA COMMUNE SURVOLÉE S'AFFICHE ENTRE L'ORIENTATION ET LES ICÔNES.
    • Demande : lors du survol du profil, afficher la commune sous la ligne d'orientation
      (km / D+ / orientation) et au-dessus de la ligne des icônes, au lieu de la laisser
      à la fin de cette ligne.
    • Une ligne dédiée « 🏘️ Commune : … » est maintenant placée entre le bloc
      d'orientation et la ligne altitude / distance / altitude cumulée / pente. Elle
      affiche le numéro et le nom de la commune survolée, comme la bulle de la carte.
    • La ligne garde une hauteur réservée et affiche « — » hors commune : le graphique
      ne monte ni ne descend quand la commune apparaît ou disparaît, donc le curseur
      ne saute pas pendant le glissement.
    • Vérifié sur ordinateur : à 13 km, « 2. Chizé » s'affiche entre l'orientation
      (bas à 724 px) et les icônes (haut à 765 px), au-dessus du graphique (798 px).
      Sur téléphone 390 × 844 : ligne de 19 px, icônes sur 27 px, aucun débordement
      horizontal, aucune erreur console.
    • HTML md5 b892ae9313569a169562fca73f1254dc ; zip 2 753 916 octets. Seul le HTML
      change (les données effectifs/sorties/parcours sont inchangées).
    → v141 (07/12) : LA FENÊTRE « VENT » RESTE TOUJOURS FERMABLE SUR TÉLÉPHONE.
    • Problème : sur mobile, la fenêtre du filtre vent devenait parfois plus haute que
      la zone réellement visible (barre d'adresse du navigateur, rotation ou zoom) ;
      le ✕ se retrouvait alors au-dessus de l'écran et la fenêtre ne pouvait plus être
      fermée.
    • La hauteur est maintenant bornée à la zone visible : unité dvh (avec repli vh),
      max-height calculée, et un ajustement JS à l'ouverture, au redimensionnement, à
      la rotation et au zoom (visualViewport). Le panneau est recentré dans la zone
      visible et garde 8 px de marge en haut et en bas, donc le ✕ reste accessible.
    • Vérifié sur ordinateur : panneau de 827 px centré, ✕ visible (haut à 45 px).
      Sur téléphone 390 × 844 : panneau de 776 px, ✕ visible ; en simulant une zone
      visible de 700 px : panneau de 684 px, haut à 8 px, ✕ à 17 px, aucun débordement
      horizontal. En paysage 760 × 360 : panneau de 331 px, ✕ visible, aucune erreur
      console. Fermeture par le ✕ testée.
    • HTML md5 8a353585b39e0613990835531052003c ; zip 2 754 382 octets. Seul le HTML
      change (les données effectifs/sorties/parcours sont inchangées).
    → v142 (07/12) : STATISTIQUES — COMMUNES TRAVERSÉES PAR DÉPARTEMENT.
    • Demande : dans la vue Statistiques, ajouter les communes traversées par
      département avec le nombre de passages, en comptant chaque commune une seule
      fois par circuit même si elle y apparaît plusieurs fois, et en triant par
      nombre de passages décroissant.
    • Nouveau panneau « Communes traversées » sous « Détail des exercices » :
      regroupement par département (Deux-Sèvres, Charente-Maritime, Vendée), tri des
      départements par total de passages puis des communes par passages décroissants
      (à égalité, ordre alphabétique). Chaque ligne affiche le nom et une pastille
      avec le nombre de passages ; le bandeau donne le total des communes/lieux-dits
      et des passages.
    • Le calcul porte sur tous les circuits de la période sélectionnée (S, M, A,
      30 J) et respecte le filtre 📅 Jours, avec ou sans effectif saisi : les
      effectifs restent réservés au détail des exercices. Une commune présente
      plusieurs fois sur un même circuit (départ/arrivée, boucle) n'est comptée
      qu'une fois pour ce circuit.
    • Les variantes d'écriture des stops (Beauvoir/Beauvoir-sur-Niort,
      Dampierre s/B/Dampierre-sur-Boutonne, St/St-, s/B, accents, majuscules) sont
      fusionnées. Les rattachements ont été vérifiés par géocodage inverse des
      coordonnées des stops : Le Vert, Péré, Fleury, Saint-Léger, Brie, Chabosse,
      La Chapelle-Bâton, Le Grand Bois, Saint-Pardoux, etc. sont classés dans le bon
      département ; Asnières rejoint Asnières-en-Poitou, Saint-Séverin rejoint
      Saint-Séverin-sur-Boutonne et le carrefour Saint-Félix rejoint Saint-Félix.
    • Vérifié sur ordinateur : année 2026 → 112 communes/lieux-dits, 498 passages
      (Deux-Sèvres 75/370, Charente-Maritime 35/124, Vendée 2/4) ; semaine → 26/37 ;
      mois → 64/161 ; 30 J → 69/196 ; décochage du dimanche → 54/82. Sur téléphone
      390 × 844 : 2 colonnes, aucun débordement horizontal. Mode sombre et
      impression simulée en clair (3 colonnes, texte noir, fond blanc) vérifiés.
      Zéro erreur console.
    • HTML md5 da1733623246179da049fce451d5b636 ; zip 2 758 964 octets. Seul le HTML
      change (les données effectifs/sorties/parcours sont inchangées).
    → v143 (07/12) : COMMUNES TRAVERSÉES — SEULEMENT LES CIRCUITS PARCOURUS.
    • Demande : le panneau des communes ne doit compter que les circuits réellement
      roulés (effectif supérieur à 0) dans la période et les jours sélectionnés.
    • Le calcul s'appuie désormais sur la liste des exercices de stCollecte(), qui
      applique déjà les trois filtres : effectif > 0, période S / M / A / 30 J et
      jours cochés dans 📅 Jours. Les circuits sans participant sont donc ignorés.
    • La déduplication est conservée : une commune ou un lieu-dit présent plusieurs
      fois sur un même circuit (départ/arrivée, boucle) n'est compté qu'une fois pour
      ce circuit. Un même circuit roulé deux fois compte pour deux exercices.
    • Les textes ont été ajustés : note du panneau, aide 📅 Jours et aide 📊 Stats
      indiquent que seuls les circuits parcourus (au moins un participant) sont pris
      en compte. Le panneau vide distingue « aucun jour sélectionné » et « aucun
      circuit parcouru sur cette période », avec un rappel de 👥 Effectifs.
    • Vérifié sur ordinateur : année 2026 → 6 exercices, 47 communes/lieux-dits,
      69 passages (Deux-Sèvres 42/64, Charente-Maritime 5/5) ; mois → 2 exercices,
      19/21 ; semaine → 0/0 (aucune sortie cette semaine) ; 30 J → 47/69. Filtre des
      jours : mardi seul → 3 exercices, 33/39 ; samedi seul → 3 exercices, 22/30 ;
      dimanche seul → 0/0 avec le message dédié. Sur téléphone 390 × 844 : 2 colonnes,
      panneau de 351 px, aucun débordement horizontal. Mode sombre et impression
      simulée en clair (3 colonnes, texte noir, fond blanc) vérifiés. Zéro erreur
      console.
    • HTML md5 ab2b598cd6b50f7c63cad87a31d14aa2 ; zip 2 795 352 octets. Seul le HTML
      change (les données effectifs/sorties/parcours sont inchangées).
   Objectifs : pouvoir REMPLACER
   éventuellement le GPX officiel du circuit et REVOIR les communes traversées
   (analyse de la chaîne réelle). Prévoir : lissage de l'altitude GPS (bruit ±10-20 m),
   filtrage des points aberrants, réglage 15/30/60 s. Le traitement post-sortie
   (analyse communes ↔ tracé, validation chaîne, re-routage éventuel, maj
   DATA/TRACKS/FULLPTS + GPX + zip) suit le pipe rodé du 30.2. Condition : version
   hébergée HTTPS uniquement ; téléphone sur la page avec écran allumé pendant la
   sortie ; position et tracé restent locaux jusqu'à publication volontaire.
   Synergie : le bouton « 📤 Publier » (étape ③) pourra aussi pousser le GPX roulé.

## Environnement rappelé

- PC = 192.168.0.50, téléphone = 192.168.0.81 ; serveur local arrêté ; ufw 8000/tcp en place.
- GitHub Pages activerait : fond OSM officiel (Referer), géolocalisation mobile,
  showSaveFilePicker pour les GPX.
- Fichiers clés : `calendrier_vscb_2026-2027.html` (v24, archive dans `.travail_routage/`),
  `calendrier_vscb_pour_telephone.zip`, GPX dans `gpx_vscb_2026-2027/`.
- Dernier état du calendrier : surbrillance puce de commune (`.stop.sel`) quand le
  point bleu du profil/cartes atteint un point orange (150/250 m, hystérésis).

## ÉTAPE ① RÉALISÉE le 15/11/2026 — site en ligne

- Compte GitHub : **ppccoder** ; dépôt public : **vscb-circuits**.
- Contenu : `calendrier_vscb_2026-2027.html` (10,7 Mo, téléversé par l'interface web)
  + `index.html` (redirection automatique vers le calendrier).
- URL du site (à donner aux membres) : https://ppccoder.github.io/vscb-circuits/
  (la racine redirige vers calendrier_vscb_2026-2027.html ; l'URL complète marche aussi).
- Pages : Deploy from a branch / main / root — vérifié en réel : HTTPS OK, 156 circuits,
  cartes Leaflet + tuiles OSM chargées (15 tuiles), géolocalisation disponible.
- Mises à jour du calendrier : pour l'instant par l'interface web (Upload files) ;
  git non installé sur le PC — l'installer pour les mises à jour en ligne de commande.
- Le zip téléphone reste utile HORS connexion ; en ligne, le téléphone peut mettre
  la page à l'écran d'accueil (plus besoin de re-transférer).
- Accès mobile : le 15/11, premier échec sur le téléphone (« Ce site est inaccessible »)
  malgré un serveur sain (testé depuis le PC) ; rétabli après vérifications côté
  téléphone (date/heure auto OK ; piste : DNS privé Android / saisie dans la barre
  d'adresse). URL de référence : https://ppccoder.github.io/vscb-circuits/
- Prochaine brique (étape ②) : saisie des effectifs + bouton export.
