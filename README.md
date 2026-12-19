# DspFirImpulse 0.31.0 (bêta)

Créé par **Jimmy THOMAS** — © 2026 Jimmy THOMAS

Application de linéarisation de phase, d'égalisation et de génération de
filtres FIR pour haut-parleurs. Elle reprend les fonctions de rePhase dans un
code neuf, écrit en Python avec une interface Qt (PySide6). Un projet contient
autant d'onglets que de haut-parleurs ou d'enceintes, chacun produisant son
propre fichier d'impulsion.

## Démarrage

**Installeur (utilisateurs)** : `DspFirImpulse-Setup.exe`, construit et publié
automatiquement par GitHub ; voir [PUBLICATION.md](PUBLICATION.md) pour la mise en place
(dépôt privé pour le code, dépôt public pour les téléchargements et le don). Le script
de l'installeur est `installeur/DspFirImpulse.iss` (Inno Setup) ; la construction
(PyInstaller puis Inno Setup) est `installeur/construire.py`.

**Utilisation simple (poste avec Python)** : double-cliquez `lancer_dspfirimpulse.bat`.
Au premier lancement, il crée un environnement Python local (`.venv`) et y
installe les dépendances, ce qui prend quelques minutes et demande Internet.
Les lancements suivants sont immédiats.

**Construction locale** : double-cliquez `construire_exe.bat`. Il produit
`dist\DspFirImpulse\DspFirImpulse.exe` (dossier portable : copiez le dossier entier, le
.exe seul ne démarre pas) et, si Inno Setup est installé, `dist\DspFirImpulse-Setup.exe`.

Prérequis pour ces deux scripts : Python 3.10 ou plus récent (python.org,
cocher « Add python.exe to PATH »). Ce n'est utile que sur le poste qui
construit l'exécutable.

En ligne de commande : `python -m dspfirimpulse [fichier.dspfir | mesure.frd]`.

## Fonctions

| Domaine | Ce qui est disponible |
|---|---|
| Onglets | Un onglet par haut-parleur ou enceinte, sans limite de nombre, chacun avec toutes les fonctions ci-dessous. Création (＋ ou Ctrl+T), renommage (double-clic ou F2), duplication (Ctrl+D), suppression (Ctrl+W ou croix), déplacement par glisser, liste ▾ pour atteindre un onglet quand ils sont nombreux, menu clic droit. Les noms d'onglets sont uniques. Le menu Haut-parleurs propose Nouvel onglet, Dupliquer, Renommer et Supprimer ; les autres commandes restent au clavier (Ctrl+PgUp/PgDown pour changer d'onglet, Ctrl+Shift+F pour forcer la génération de l'onglet, Ctrl+Alt+F pour tous, Ctrl+Alt+Shift+F pour annuler les forçages) et au clic droit. |
| Overlay | Premier onglet de la barre du haut, toujours présent. Superpose les courbes de tous les haut-parleurs, chacun dans sa couleur, avec une légende. Courbe au choix : correction, impulsion générée, mesure ou mesure corrigée. Une case par haut-parleur pour l'afficher ou le masquer, « Tout afficher » / « Tout masquer ». Choix enregistrés dans le projet. |
| Couleurs | Une couleur par haut-parleur, attribuée automatiquement (palette de 12) et modifiable : clic droit sur l'onglet › Couleur…, bouton dans l'onglet d'outils Impulsion ou pastille dans l'Overlay. La pastille apparaît sur l'onglet. |
| État de génération | ● sur l'onglet : impulsion à régénérer (jamais générée, ou modifiée depuis la dernière génération). ⟳ : génération forcée demandée. L'état est enregistré dans le projet. Changer un réglage commun rend tous les onglets « modifiés ». |
| Génération | Menu **Impulsion** et onglet d'outils **Impulsion** : onglet en cours (F5), onglets modifiés ou forcés (F6), tous les onglets (Ctrl+F5). Un seul message pour les fichiers déjà existants. Génération bloquée si deux onglets écriraient le même fichier. Bilan des fichiers produits, des échecs et des avertissements. |
| Courbes et légende | Légende sur le graphe de chaque onglet (Correction, Mesure, Mesure corrigée, Impulsion générée ; trait plein : magnitude, pointillés : phase). Quatre cases dans la barre du graphe pour afficher ou masquer chaque courbe (magnitude et phase ensemble). Par défaut : onglet d'outils **Mesure** → Mesure + Mesure corrigée ; autres onglets d'outils → Correction + Impulsion générée. Les choix sont mémorisés séparément (Mesure / autres), enregistrés dans le projet, hors journal d'annulation. Case grisée tant que la courbe n'a pas de données (pas de mesure, impulsion pas encore générée). La mesure est intégrée à la correction selon la seule liste « Intégrer à la correction ». |
| Graphe | **Un seul graphe** dans chaque onglet et dans l'Overlay : magnitude en trait plein sur l'axe de gauche (dB), phase en **pointillés de la même couleur** sur l'axe de droite (°). Case « Phase » dans la barre du graphe (et menu Affichage › « Afficher la phase ») pour masquer la phase ; choix enregistré dans le projet. La phase est masquée là où la magnitude passe sous un seuil propre à chaque onglet (−80 dB par défaut ; réglable dans la barre du graphe, « masquée sous », ou dans l'onglet Impulsion ; −300 dB pour toujours l'afficher ; repris du « hide result phase below » d'un .rephase ; sans effet sur l'impulsion ni sur l'état de génération). Graduations de la magnitude : 10 dB chiffrés et lignes intermédiaires tous les 5 dB (plus fin sur une plage étroite : 2 / 1 dB sous 20 dB ; plus espacé au-delà de 200 dB). Échelle par défaut : **+5 à −80 dB**, **10 Hz à fs/2** (la borne haute suit la fréquence d'échantillonnage tant qu'elle vaut « Auto (fs/2) » dans Plages du graphe). Zoom par rectangle et déplacement (barre d'outils), Ctrl+0 pour revenir à la vue de départ, vues prédéfinies, plages réglables, phase repliée ou dépliée, lecture au curseur (dB et degrés), thème sombre. |
| Mesure | Import .frd/.txt/.csv (REW, ARTA, HOLMImpulse, Praxis…) par fichier, glisser-déposer ou presse-papiers. Décalage de gain et de temps, inversion de polarité, phase ignorée, magnitude masquée, interpolation log-log. Courbe de mesure corrigée. La mesure peut être **inversée** (correction automatique) ou **reproduite** dans la correction. |
| Linéarisation phase | Onglet d'outils « Linéarisation phase » : tout ce qui agit sur la **phase seule**, dans un seul tableau ; la magnitude n'est jamais modifiée. Compensation de filtres qui existent déjà dans la chaîne, et **EQ de phase** (fréquence, Q, Phase (°), même forme que rePhase ; ligne sélectionnée éditable sur le graphe de phase : Ctrl+clic ou clic milieu pour le centre et l'angle, molette pour le Q). Types : passe-haut, passe-bas, passe-tout (familles Butterworth 6 à 192 dB/oct, Linkwitz-Riley, Bessel à 3 normalisations, 1er ordre, 2e ordre avec Q), **charge close** (fc, Qtc), **charge bass-reflex** (fb + alignement LR4 « std Q » de rePhase, B4 Butterworth « high Q » de rePhase, Bessel 4, ou 4e ordre libre f1/Q1/f2/Q2). Les cellules sans objet pour le type choisi restent vides (la valeur saisie est conservée si l'on revient au type). Un encadré sous le tableau explique la ligne sélectionnée. |
| Icône | Haut-parleur stylisé traversé par une impulsion (cyan et blanc sur bleu nuit), dans `dspfirimpulse/resources` : `icon.svg` (source), `icon_small.svg` (version simplifiée pour 16 à 32 px), `icon.png`, `icon.ico` (16 à 256 px, Windows), `icon.icns` (macOS). Utilisée par la fenêtre, la barre des tâches (Windows : identifiant d'application dédié) et l'exécutable (`construire_exe.bat`). |
| Séparateurs et commentaires | Dans les tableaux (Linéarisation phase, Filtres & EQ, Courbe cible, Cible générale), « Ajouter un séparateur » insère une ligne fine qui délimite des groupes (tri par groupe) sans prendre de hauteur ; chaque ligne a son **commentaire** libre dans la dernière colonne, sans effet sur le calcul ni sur l'état « à régénérer ». L'Auto-EQ écrit « passe n – lissage, plage » dans le commentaire de ses lignes ; l'import .rephase, « Banque rePhase : … ». Les anciennes lignes de commentaire (projets < 0.28) sont supprimées à l'ouverture. |
| Filtres & EQ | Onglet d'outils « Filtres & EQ » (remplace « Filtrage » et « EQ ») : **un seul tableau** pour les filtres et les EQ de gain. Colonnes : Actif, Type, Famille, Fréquence, Pente / gain, Q, Fp / borne basse, Qp / borne haute ; cellules sans objet vides, infobulle par cellule. **Type** : passe-haut, passe-bas, transformée de Linkwitz ou **EQ** ; pour une EQ, **Famille** donne le type d'EQ (Q constant, Q proportionnel, plateaux, pente ; phase min. ou lin.). Changer le Type transforme la ligne (même place, même fréquence). Boutons « Ajouter un filtre » et « Ajouter une EQ ». L'ordre des lignes n'a pas d'effet sur le calcul. Menu **Outils EQ** : n'agit que sur les EQ (tri par groupe sur leurs places, inversion des gains, tout activer/désactiver, listes .eq, import REW ; « Coller » et « Charger » remplacent les EQ, les filtres restent). Un commentaire ajouté sous une EQ appartient aux EQ (il suit les listes .eq), sinon aux filtres. Anciens projets : filtres puis EQ, sans passer « à régénérer ». Le détail des types est donné ci-dessous. |
| Origine GÉNÉRALE | Onglet Cible générale : **Appliquer à tous les haut-parleurs** copie ses filtres et EQ (pas les house curves ni les séparateurs) dans « Filtres & EQ » de chaque haut-parleur, avec l'origine **GÉNÉRALE** ; réappliquer remplace les copies précédentes ; **Retirer de tous les haut-parleurs** les supprime. Ce sont de vraies corrections (l'impulsion change) ; une ligne GÉNÉRALE retouchée à la main passe en Manuel ; l'Auto-EQ les conserve et en tient compte. Filtres & EQ : bouton **Supprimer ▾** (la ligne sélectionnée, toutes les lignes AUTO, toutes les lignes GÉNÉRALE, toutes les EQ — filtres et séparateurs conservés, avec confirmation). |
| Colonne Origine | Première colonne de « Filtres & EQ » : **Manuel** (ligne saisie à la main) ou **AUTO** (ligne créée par la compensation automatique, étape 2 : remplacée à chaque calcul). Une ligne AUTO retouchée à la main (tableau ou graphe) passe en Manuel. Outils EQ › **Supprimer toutes les lignes AUTO** (par onglet). L'origine n'influe pas sur l'impulsion : changer d'origine ne rend pas l'onglet « à régénérer ». |
| Courbe cible | Onglet d'outils « Courbe cible » de chaque haut-parleur : réponse acoustique **visée** (gabarit), décrite avec le même tableau que « Filtres & EQ » (filtres, EQ, commentaires, édition sur le graphe, Outils EQ) ; Outils EQ › **Importer une house curve (REW)** (paires fréquence / dB, interpolation linéaire ou logarithmique, valeurs extrêmes prolongées). **Niveau de la cible** (dB) et bouton **Calculer depuis la mesure** (la cible passe par le milieu de la mesure corrigée, dans sa bande passante, 40 Hz – 16 kHz). Liste **Cible utilisée** : *Locale + générale* (par défaut), *Locale seule* ou *Générale seule* ; le niveau local s'applique dans tous les cas ; cible générale désactivée : locale seule. La cible ne modifie pas l'impulsion. |
| Cible générale | Menu Affichage › **Cible générale** (désactivée par défaut) : ajoute l'onglet du haut « Cible générale » (après Configurations, avant Overlay), avec le même tableau. Cible effective d'un haut-parleur, selon sa « Cible utilisée » : cible locale et / ou cible générale (avec son niveau), plus le niveau local, en dB. Désactivée, elle est ignorée (ses lignes sont conservées). |
| Préréglages de niveau | Menu Affichage : **Niveau +90 à +30 dB** (Ctrl+1), **+10 à −150 dB** (Ctrl+2), **0 à −50 dB** (Ctrl+3) ; agissent sur les dB du graphe affiché, fréquences inchangées. |
| Bouton Générer | Barre d'outils du graphe, à droite de la disquette : génère l'impulsion de l'onglet en cours (comme F5). |
| Échelles par graphe | Chaque graphe garde ses propres limites (fréquences et dB) : un par onglet de haut-parleur et par onglet d'outils (Mesure en dB SPL, Filtres & EQ autour de 0 dB…), plus Overlay et Cible générale (±15 dB par défaut). Zoom, déplacement à la croix, préréglages et Affichage › Plages agissent sur le graphe courant ; Ctrl+0 lui rend ses limites par défaut. Limites enregistrées dans le projet. L'axe de phase est fixe (±200° par défaut, phase repliée sur 360°) : le déplacement et le zoom n'agissent que sur la magnitude. |
| Colonnes des tableaux | Largeur calculée d'après le contenu des cellules (listes, valeurs avec unité, cases) dès l'affichage, avec un minimum ; plus besoin de changer d'onglet pour rafraîchir. Colonnes redimensionnables à la souris. |
| Courbe « Cible » du graphe | Magnitude (violet) et phase (pointillés, d'après les lignes à phase minimale), cochée par défaut dans l'onglet Courbe cible (avec la mesure corrigée), jamais affichée dans l'onglet Mesure ; disponible dès qu'une cible est définie (une ligne active ou un niveau non nul). Le curseur indique la cible et l'écart avec la mesure corrigée. Dans l'onglet Cible générale, le graphe montre la cible générale seule. |
| Niveau de la cible générale | Onglet « Cible générale » : réglage **Niveau de la cible** (dB), ajouté à la cible de tous les haut-parleurs qui la prennent en compte. |
| Phase de la mesure | Onglet Mesure, liste **Phase de la mesure** : *Mesurée* (phase du fichier), *Ignorée* (ni affichée ni prise en compte) ou *Phase minimale calculée* : la phase du fichier est écartée et la phase minimale de la magnitude mesurée (relation de Bode) est affichée (« Mesure (phase min.) ») et prise en compte partout (correction de la mesure, Auto-EQ de phase), même pour un fichier sans phase. Calcul par cepstre sur une grille uniforme jusqu'à la dernière fréquence mesurée, comme REW (rien n'est ajouté au-delà : pas de retard fictif dans l'aigu) ; sous la mesure, la magnitude suit la pente du premier tiers d'octave (±48 dB/octave au plus). Le décalage temporel s'applique aussi à la phase minimale et la légende l'indique (« Mesure (phase min. +1.2 ms) »). Anciens projets : « Ignorer la phase » coché → Ignorée. |
| Auto-EQ : passes | **Calculer** remplace les lignes AUTO (calcul sur la mesure et les corrections manuelles). **Affiner** (actif s'il existe des lignes AUTO) ajoute une passe calculée sur la **mesure corrigée**, lignes AUTO comprises, sans les écraser : par exemple une passe large au 1/3 d'octave puis une passe fine au 1/12 d'octave dans le grave. Les limites portent sur l'ensemble des passes (accentuation totale, atténuation, nombre d'EQ, rotation de phase totale) ; aucune nouvelle EQ à moins de 1/6 d'octave d'une EQ déjà à sa limite de gain. Chaque ligne AUTO porte sa passe en commentaire (« passe 2 – 1/12 octave, 20–300 Hz ») ; **Annuler la dernière passe** ne supprime que ses lignes. Une ligne retouchée à la main passe en Manuel et sort des passes. |
| Auto-EQ : phase | **Mode** : *Magnitude seule* (EQ à phase minimale dans « Filtres & EQ »), *Phase seule* (EQ de phase AUTO dans « Linéarisation phase ») ou *Magnitude + phase* (la magnitude d'abord, puis la phase du résultat). La phase visée est celle de la cible effective : les lignes à phase minimale de la cible font tourner la phase, celles à phase linéaire non ; une house curve n'a de phase que si son fichier en donne une 3e colonne. Méthodes : EQ de phase paramétriques (cloche de phase de rePhase, placement glouton puis moindres carrés) ou inversion lissée (une ligne « Compensation lissée de phase », magnitude inchangée, raccordée à 0° hors de la zone). Avant le calcul, le **délai** (temps de vol, estimé sur la phase excédentaire comme REW, ou saisi) et la **polarité** sont retirés : ils relèvent du délai de la voie. Garde-fous : plage (20 – 500 Hz), lissage (1/6 octave), rotation max par EQ (180°) et totale (360°), écart toléré (±10°), nombre max d'EQ de phase (20) ; avertissement si le retard de groupe demandé dépasse ce que permet le nombre de taps (avec le nombre conseillé). Mesure sans phase : calcul de phase refusé. « Linéarisation phase » a maintenant la colonne Origine et le bouton « Supprimer les lignes AUTO ». |
| Bandeau du bas | L'onglet Auto-EQ tient en trois colonnes (Magnitude, Phase, Compte rendu) sous une ligne Mode / Méthode / Calculer / Supprimer / progression ; le bloc inutile au mode choisi est grisé ; aide visible avec « Afficher les aides ». Les onglets à formulaire (Impulsion, Mesure, Auto-EQ) défilent si le bandeau est réduit : ils ne fixent plus la hauteur minimale, le graphe garde sa place. Partage graphe / bandeau mémorisé d'une session à l'autre. |
| Auto-EQ (option) | Onglet d'outils « Auto-EQ » (compensation automatique) : **Calculer** crée des lignes **AUTO** dans « Filtres & EQ » pour que la mesure corrigée suive la cible ; les lignes manuelles (filtres, EQ, linéarisation, gain) sont prises en compte ; chaque calcul remplace uniquement les lignes AUTO. EQ de magnitude toujours à phase minimale. Méthodes : **EQ paramétriques** (cloches RBJ, comme le PK de REW : placement au point le plus éloigné de la cible puis ajustement des gains, Q et fréquences ±10 % par moindres carrés) ou **Inversion lissée** (une ligne « Compensation lissée » : courbe de points, phase min., raccordée à 0 dB sur ½ octave hors de la zone). Garde-fous réglables (par onglet) : plage (40 – 16 000 Hz), gain max par EQ (+6 dB), accentuation totale max (+6 dB), atténuation max (−15 dB), pas d'accentuation au-delà des coupures naturelles (activé), Q max ≥ 200 Hz (5) et < 200 Hz (20), lissage (1/12 octave), planéité visée (±1 dB, minimum ±0,1), nombre max d'EQ (20), correction uniquement par atténuation. Compte rendu : zone corrigée, écart avant / après, accentuation maximale (marge), avertissement d'excursion sous 120 Hz. **Supprimer les lignes AUTO**. Pendant le calcul par EQ paramétriques : barre de progression (EQ n / max, écart max), graphe de la mesure corrigée en direct, bouton **Arrêter (Échap)** : les EQ déjà calculées sont conservées (« Calcul interrompu » au compte rendu ; Ctrl+Z pour revenir). Sans calcul, tout reste manuel. |
| — filtres | Lignes filtres de « Filtres & EQ » : **crée les filtres** de l'impulsion, dans un seul tableau. Types : passe-haut, passe-bas, **transformée de Linkwitz** (fo/Qo du caisson clos dans Fréquence/Q, fp/Qp visés dans Fp/Qp, toujours à phase minimale). La famille précise la phase : « Butterworth (phase min.) », « Linkwitz-Riley (phase lin.) »… ; phase min. = magnitude et phase, phase lin. = magnitude seule ; brickwall en phase lin. uniquement. Cellules sans objet vides. Un encadré sous le tableau explique la ligne sélectionnée, en détail pour la transformée de Linkwitz. **Pente** : choisie dans la liste ou saisie (jusqu'à 600 dB/oct) ; exacte en phase linéaire pour Butterworth et Linkwitz-Riley (ordre fractionnaire, ex. 392 dB/oct), arrondie à l'ordre entier le plus proche en phase minimale (Bessel : 25 au maximum), avec un message. |
| — EQ | Lignes EQ de « Filtres & EQ » (types dans Famille) : Q constant (équivaut à « Symmetric Q » dans REW), Q proportionnel (filtre PK de REW, « RBJ Q »), plateau bas, plateau haut (identiques aux « shelving low / high » de rePhase), **pente (f, S)** avec bornes optionnelles ; chacun en phase minimale ou linéaire. Menu **Outils** : tri par fréquence à l'intérieur de chaque groupe de commentaires, inversion des gains, tout activer / désactiver, copier-coller, fichiers .eq, import des filtres REW. |
| Édition graphique | Sélectionnez une ligne d'EQ (onglet Filtres & EQ) ou d'EQ de phase (onglet Linéarisation phase) : un repère jaune apparaît. Ctrl+clic ou clic milieu sur le graphe place la fréquence et le gain lu sur l'axe des dB (ou l'angle lu sur l'axe des degrés pour une EQ de phase, phase affichée) ; la molette règle le Q, ou la pente S d'un filtre de pente. Le tableau se met à jour en direct. |
| Points d'EQ | Onglet EQ : un carré sur la courbe de magnitude à la fréquence de chaque EQ active (pivot pour une pente) ; onglet Linéarisation phase : un carré sur la courbe de phase pour chaque EQ de phase active. Posés sur la mesure corrigée si cette courbe est affichée, sinon sur la correction. La ligne sélectionnée est en jaune ; un clic sur un carré sélectionne sa ligne. Case « Points d'EQ » dans la barre du graphe et menu Affichage (activé par défaut, enregistré dans le projet). |
| Langue | Menu Affichage › « Language / Langue » : English ou Français. Anglais par défaut au premier démarrage ; le choix est mémorisé. Le changement est immédiat : la fenêtre se reconstruit dans la nouvelle langue en gardant le projet ouvert, l'onglet actif et les modifications non enregistrées. Les noms et commentaires saisis ne sont pas traduits. |
| Manuel | Aide › « Manuel d'utilisation » (F1) : manuel complet en français et en anglais (selon la langue de l'application) dans une fenêtre, sommaire cliquable, recherche (Ctrl+F), ouverture dans le navigateur pour l'imprimer ou en faire un PDF. « Utilisation rapide » : Shift+F1. Fichiers : `dspfirimpulse/resources/manuel/`. |
| Installeur | `DspFirImpulse-Setup.exe` (Inno Setup, `installeur/DspFirImpulse.iss`) : installation pour l'utilisateur courant sans droits administrateur, raccourcis bureau et menu Démarrer, ouverture des `.dspfir` et import des `.rephase` par double-clic, langue de l'application = langue de l'installation au premier lancement, mise à jour par-dessus la version précédente, désinstallation depuis Paramètres › Applications (projets et impulsions conservés). Windows 10/11 64 bits. |
| Publication | GitHub : code dans un dépôt privé, téléchargements dans un dépôt public. Une version (« Create release », tag = `APP_VERSION`) lance la construction Windows (`.github/workflows/publication.yml`, `installeur/construire.py`) et publie le setup dans le dépôt public ; lien permanent `…/releases/latest/download/DspFirImpulse-Setup.exe`. Mise en place : [PUBLICATION.md](PUBLICATION.md) ; page du dépôt public : `depot_public/`. |
| Don | Lien PayPal (`DONATE_URL` dans `dspfirimpulse/core/model.py`) : menu Aide › « Soutenir le projet (don PayPal)… », fenêtre À propos, notes des versions publiées, bouton Sponsor du dépôt public. Vide : aucun lien affiché. |
| Aides | Menu Affichage › « Afficher les aides » : montre ou masque l'indication en haut des tableaux et l'encadré d'explication en bas (affichées par défaut, choix mémorisé). |
| Commentaires et ordre | Dans les tableaux Linéarisation phase et Filtres & EQ : « Ajouter un commentaire » insère une ligne de texte libre (en italique, sur toute la largeur), sans effet sur le calcul ni sur l'état de génération. « Monter » / « Descendre » déplacent la ligne sélectionnée ; « Ajouter » insère sous la ligne sélectionnée. |
| Impulsion | **Réglages communs à tous les onglets** (menu Impulsion › Réglages…, Ctrl+R) : fréquence d'échantillonnage libre, format de sortie, dossier de sortie, et un **nombre de taps commun** : valeur des nouveaux onglets, avec la case « Appliquer ce nombre de taps à tous les onglets » (une seule action, annulable). **Réglages par onglet** (premier onglet d'outils, « Impulsion », avec l'état de génération, les boutons de génération et le rapport) : gain, polarité, normalisation, **nombre de taps** (durée et résolution affichées ; le changer ne rend que cet onglet « à régénérer » ; repris du .rephase à l'import), **taille FFT** (automatique par défaut), **fenêtre** (10 fenêtres, Kaiser et Tukey réglables ; reprise du .rephase à l'import ; la changer ne rend que cet onglet « à régénérer »), nom du fichier (par défaut celui de l'onglet), centrage par expression : `middle`, `middle+270us`, `50%`, `1000`, `3ms`, `middle-12cm`. Modes « impulsion parfaite », « arrondi » ou « exact ». Inversion temporelle. Normalisation sur la crête ou sur le gain. Rapport : retard, niveau crête, gain max, fenêtre. |
| Exports | WAV mono ou stéréo en 16, 24 ou 32 bits entiers et 32 ou 64 bits flottants. Texte 32/64 bits, CSV, binaire brut 32/64 bits (BruteFIR, CamillaDSP), tableau C, réponse .frd. Captures du graphe (PNG, JPEG, SVG, PDF, EPS) et de la fenêtre. |
| Import rePhase | Ouverture des fichiers `.rephase` (Ctrl+I, menu Fichier ou glisser-déposer), au choix dans un nouvel onglet ou à la place de l'onglet actif (sa couleur est conservée, ainsi que sa mesure si le fichier n'en apporte pas). Si les réglages communs du fichier diffèrent de ceux du projet, l'application demande s'il faut les appliquer à tout le projet. Contenu repris : réglages d'impulsion, gain global, polarité, plages du graphe, linéarisation d'enceinte, de crossover et subsonique, filtres à phase minimale et linéaire, EQ de gain (dont les plateaux) et de phase, mesure incluse (sauf si son bypass est actif dans rePhase). Les sections pas encore reconnues sont signalées. Le nom de l'onglet et du fichier d'impulsion vient du « filename » du .rephase (sans dossier ni extension), aussi en remplacement d'onglet. Les EQ sans effet (0 dB, 0°) et les emplacements de filtres vides ne sont pas importés ; la pente des filtres est reprise exactement. |
| Optimisation itérative (option) | Onglet Impulsion : **Optimisation** (Aucune par défaut, Minimale, Modérée, Étendue, Maximale) et **Plancher d'optimisation** (−100 dB). Corrige l'amplitude de l'impulsion pour compenser troncature et fenêtre, la phase visée restant inchangée. Les onglets sont optimisés **un par un** : l'onglet en cours est affiché, son graphe se met à jour à chaque passe. **Arrêter l'optimisation (Échap)** : l'onglet en cours garde sa meilleure impulsion, les suivants sont générés sans optimisation ; les onglets interrompus restent « à régénérer ». Anti-artefacts : un pas qui fait monter l'énergie aux bords de l'impulsion est écarté ; si aucun pas n'améliore, l'impulsion simple est gardée (indiqué au rapport). Ignorée avec un brickwall. Repris depuis les fichiers .rephase. |
| Fenêtre Blackman-Nuttall | Disponible dans les fenêtres d'onglet, importée depuis rePhase (« blackman-nuttall »), identique aux impulsions rePhase. |
| Multi-fréquences (option) | Réglages communs, rubrique « Génération multi-fréquences », case **Générer à plusieurs fréquences d'échantillonnage** (décochée par défaut). Fréquences au choix : 44,1 / 48 / 88,2 / 96 / 176,4 / 192 / 352,8 / 384 kHz ; la fréquence des réglages communs est la référence (graphes, taps), toujours générée. Chaque onglet est généré à chaque fréquence avec la **même durée** (même latence) : taps mis à l'échelle (ex. 32 768 à 96 kHz → 16 384 à 48 kHz, 15 053 à 44,1 kHz), réponse recalculée exactement (filtres et EQ définis en Hz). Un sous-dossier par fréquence, modèle réglable (`Fs{fs}` par défaut ; `{code}` = code JRiver 441/48/96…, `{khz}`). Les éléments au-delà de fs/2 sont signalés dans le rapport. Option décochée : comportement d'origine (une fréquence, dossier de sortie direct). |
| Fichiers de configuration (option) | Réglages communs, rubrique séparée « Fichiers de configuration (JRiver / Convolver) », case **Écrire les fichiers de configuration (.cfg)** (décochée par défaut ; indépendante de la génération multi-fréquences) et **Dossier vu par le lecteur** (ex. `D:\Programmes\Convolution` : début des chemins écrits dans les .cfg quand le dossier de sortie est vu autrement, partage réseau ; vide : chemins réels). Case cochée : un onglet **« Configurations »** apparaît en tête de la barre, avant Overlay (le bouton « Configurations… » des réglages communs y mène). Éditeur en pleine fenêtre, modifications appliquées directement et annulables (Ctrl+Z) : liste des configurations (nouvelle, dupliquer, supprimer, **import de .cfg existants** avec liaison automatique des impulsions aux onglets par leur nom de fichier) ; nom, canaux (2.0, 5.1…), entrées, sorties, masque, retards ; **noms des canaux** (noms usuels proposés selon la disposition — G, D, C, LFE, ArG, ArD, SG, SD — et S0, S1… pour les sorties, modifiables, enregistrés dans le projet) ; table des chemins (onglet, canal du fichier, entrées `canal.poids`, sortie) avec une colonne **Description** en clair (noms des canaux, **poids traduits en dB** : .5 = −6,0 dB, **mixage** de plusieurs entrées et niveau maximal si elles sont en phase) ; récapitulatif des **sorties additionnées** (plusieurs chemins vers une même sortie) ; option **Saisir les poids en dB** (« 0:-6 1:-6 », « :inv » pour inverser la polarité ; le fichier reste au format `canal.poids`) ; aide (masquable), contrôles (onglet supprimé, canaux hors en-tête, fonctions non prises en charge par JRiver), aperçu, bouton « Écrire les .cfg maintenant ». À chaque génération : un fichier `<nom><canaux>_<code>.cfg` (règle JRiver, ex. `filtrage5.1_96.cfg` ; codes 441/48/882/96/176/192/352/384) par configuration et par fréquence générée, à la racine du dossier de sortie, fins de ligne Windows. Case décochée : l'onglet disparaît, les configurations restent dans le projet. |
| Journal des actions | Menu **Édition** : **Annuler** (Ctrl+Z) et **Rétablir** (Ctrl+Y ou Ctrl+Maj+Z), avec le nom de l'action ; **Historique…** (Ctrl+H) liste les actions, un clic ramène le projet à cet état. Tout ce qui modifie le projet est annulable : lignes et valeurs des tableaux (y compris l'édition sur le graphe et les outils de l'EQ), onglets (création, duplication, renommage, suppression, ordre, couleur), réglages de l'onglet et communs, mesure, import .rephase. Un glisser sur le graphe, un tour de molette ou plusieurs retouches rapprochées d'une même ligne comptent pour une seule action. Non annulables : l'affichage (zoom, plages, thème, langue, aides, case Phase, cases de l'Overlay) et les générations (fichiers déjà écrits ; l'état « à régénérer » est recalculé). 100 actions conservées ; journal vidé à l'ouverture ou à la création d'un projet, non enregistré dans le fichier, conservé au changement de langue. Revenir à l'état enregistré retire l'astérisque du titre. Pendant une saisie dans un champ, Ctrl+Z annule d'abord la frappe dans ce champ (le menu Édition annule toujours au niveau du projet). |
| Projet | Un nouveau projet démarre vierge : un onglet, sans aucune ligne de linéarisation, de filtrage ni d'EQ. Un seul fichier `.dspfir` (JSON lisible) pour tous les onglets. Version bêta : pas de compatibilité avec les projets des versions précédentes. 15 projets récents, copier-coller par le presse-papiers, confirmation avant de perdre des modifications, sauvegarde de secours en cas d'erreur. |

### Pas encore repris de rePhase

Filtres Horbach-Keele, filtres « overlapping » et
« reject », centrage sur l'énergie, fenêtres d'Albrecht, préréglages (Pano
Phase Shuffler, désaccentuation…).

Côté linéarisation, l'import `.rephase` reconnaît l'enceinte close avec Q, le bass-reflex
« std Q » (LR4) et « high Q » (B4), les crossovers LR et le subsonique Butterworth (tous vérifiés),
ainsi que les crossovers et subsoniques BW, LR et Bessel (non vérifiés).
Les autres alignements bass-reflex sont signalés à l'import.

### Cohérence avec rePhase

Les réglages de `tests/data` sont importés puis générés, et le résultat est
comparé échantillon par échantillon aux impulsions produites par rePhase
1.4.3 (écart maximal rapporté à la crête) :

| Réglage | Écart |
|---|---|
| Passe-haut LR 48 dB/oct phase linéaire, 1 kHz | −160 dB |
| Linéarisation crossover LR 24 dB/oct, 4 kHz | −189 dB |
| Linéarisation bass-reflex « std Q », 35 Hz | −162 dB |
| EQ Q constant (phase min.) | −149 dB |
| Linéarisation enceinte close Q 0,707, 35 Hz | −123 dB |
| Linéarisation subsonique Butterworth 18 dB/oct, 20 Hz | −96 dB |
| EQ de phase | −90 dB |
| Filtres phase min. (BW 24 dB/oct 100 Hz + 2e ordre 1 kHz) | −79 dB* |

\* Ce réglage active l'optimisation itérative de rePhase, que DspFirImpulse
n'a pas encore. L'écart se limite au grave : 0,45 dB au maximum à 20 Hz.

Ce test est relancé à chaque exécution de `tests/test_core.py`.

Conventions de rePhase reprises :

- le « milieu » est l'échantillon N/2 (arrondi à l'inférieur) et la fenêtre
  est centrée sur cet échantillon ;
- en accentuation, la cloche « Q constant » vaut
  (s² + s·G/Q + 1)/(s² + s/Q + 1) ; l'atténuation est l'inverse exact ;
- la cloche de phase suit la forme 2 / ((f/fc)^a + (fc/f)^a) avec a = 1,8·Q ;
- le bass-reflex « std Q » est un passe-haut Linkwitz-Riley du 4e ordre ;
- le subsonique « butt 18dB/oct » est un passe-haut Butterworth du 3e ordre ;
- la linéarisation d'un crossover utilise la phase de son passe-bas.

Le « Q proportionnel » n'a pas été comparé à rePhase ; il correspond
exactement au filtre PK de REW (largeur à mi-gain fc/Q).

Types non repris : cloche « forme constante » et cosinus surélevé. À l'import rePhase, ils sont signalés et ignorés, comme la « Rotation » des linéarisations et le mode « compensation » des filtres à phase minimale.

Import des filtres REW : les cloches PK sont converties en Q proportionnel,
les plateaux LS et HS en plateaux (Q 0,707 par défaut).

## Organisation du code

```
dspfirimpulse/
  core/                  calcul, sans interface (testable seul)
    filters.py           réponses des filtres analogiques
    eq.py                EQ de gain et de phase
    measurement.py       lecture et interpolation des mesures
    model.py             projet (onglets + réglages communs), état de génération, JSON
    generator.py         synthèse FIR (FFT inverse, centrage, fenêtres)
    exporters.py         formats de sortie
    rew.py               import des filtres REW
    rephase_import.py    import des fichiers .rephase
    history.py           journal des actions (annuler / rétablir)
    multirate.py         génération à plusieurs fréquences d'échantillonnage
    convcfg.py           fichiers de configuration de convolution (.cfg JRiver / Convolver)
  i18n.py                choix de la langue, tr() et TrDict
  i18n_en.py             traductions anglaises (texte français -> anglais)
  gui/                   interface PySide6
    main_window.py       fenêtre, menus, liaison graphe/onglets
    graph.py             graphe matplotlib interactif
    filter_table.py      tableaux de filtres
    eq_panel.py          faders et banques d'EQ
    overlay_panel.py     onglet Overlay (superposition, couleurs)
    config_editor.py     onglet « Configurations » (fichiers .cfg)
    panels.py            panneaux Mesure et Impulsion
tests/
  test_core.py           précision des filtres, génération, exports
  test_gui_logic.py      scénarios de l'interface avec un Qt simulé
```

### Ajouter une fonction

- **Nouveau type d'EQ** : ajoutez une entrée dans `GAIN_EQ_TYPES` et une
  branche dans `eq_point_response()` (`core/eq.py`). L'interface le propose
  automatiquement.
- **Nouvelle famille de filtres** : ajoutez-la dans `FAMILIES` et
  `_prototype()` (`core/filters.py`).
- **Nouveau format de sortie** : ajoutez une entrée dans `FORMATS` et une
  branche dans `export_impulse()` (`core/exporters.py`).
- **Nouveau texte d'interface** : écrivez-le en français dans `tr("…")` (champs
  `{0}`, `{1}` pour les valeurs) et ajoutez sa traduction dans `i18n_en.py`.
  Les libellés définis au niveau d'un module vont dans un `TrDict`.
- **Nouvel onglet** : créez le widget dans `gui/` et branchez son signal
  `changed` sur `MainWindow._modified`. La contribution à la correction
  s'ajoute dans `Project.correction_parts()` (`core/model.py`).

## Tests

```
python tests/test_core.py
python tests/test_gui_logic.py
```

Précision mesurée : avec 65 536 taps à 48 kHz, la réponse générée suit la
cible à 0,01 dB et 0,07° près entre 30 Hz et 20 kHz. Avec 16 384 taps, l'écart
reste inférieur à 0,2 dB et 1,1°.
