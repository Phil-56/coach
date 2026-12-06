# Coach — programme hebdomadaire guidé

Application web d'une seule page (`index.html` : CSS, JavaScript, dessins et vidéo muette en ligne ;
aucune dépendance, aucune clé d'API, aucun compte). On l'ouvre sur l'iPhone et on la recopie en
AirPlay sur l'Apple TV. Elle guide la séance de bout en bout, à la voix, sans toucher le téléphone.

**URL finale (après publication) : `https://TON-UTILISATEUR.github.io/coach/`**
(remplace `TON-UTILISATEUR` par ton identifiant GitHub).

La page ne contient **aucune donnée de santé**. Les objectifs sont dans `programme.json`, l'historique
reste sur l'iPhone et s'exporte en CSV pour l'analyse mensuelle avec les données de l'Apple Watch.

---

## Ce que fait l'app

- **Accueil en pavés** : à l'ouverture, tu choisis ce que tu fais — *Entraînement du matin* (séance
  complète A/B/C ou express 10, 15, 20, 30, 40 min), *Home trainer*, *Marche* (30, 45, 60 min dehors ou
  30 min dedans), *Sortie VTT* (notée en rentrant : 1 h à 3 h), *Sauna*, *Séance du soir*, et *Intensité*
  si elle est débloquée.
- **Le coach** affiche son conseil du moment et encadre en vert le pavé conseillé, en tenant compte de ce
  qui a déjà été fait : 48 h entre deux séances de force, pas deux séances de force le même jour, journée
  facile après un gros effort (VTT ≥ 2 h, home trainer ≥ 1 h, tempo, fractionné), dimanche au repos,
  rattrapage si la force est en retard dans la semaine, et objectif de cardio (150 min par semaine). Le soir,
  il propose plutôt le home trainer ou la séance du soir. La carte « Demain » suit le même conseil.
- **Home trainer** : cibles en watts calculées à partir des **120 W** du test d'effort (`velo.pmax_w` dans
  `programme.json`) : récupération 55-60 W, endurance 65-80 W, tempo 85-90 W, effort 95-105 W
  (jamais au-delà de 88 %). Récup 20 min et endurance 30/45/60 min ; tempo 45 min et fractionné 40 min
  seulement quand `intensite` est à `true`. Cadence 80-90 tr/min, rappel pour boire toutes les 10 min,
  mollets excentriques à la fin (≈ 4 min). En mode ERG du home trainer, règle simplement la puissance cible.
- **Programme de la semaine** (défini dans `programme.json`) : force lundi / mercredi / vendredi
  (**rotation A / B / C**), marche mardi / jeudi, sortie longue VTT le samedi, repos le dimanche,
  **sauna infrarouge mardi et jeudi matin**, séance du soir tous les soirs.
- **Séance C — espalier Artimex** (câbles, poulies, pile de poids de 11 plaques de 2 kg par colonne) :
  les poulies restent **à hauteur de poitrine**, une poignée sur chaque câble : rien à monter, juste
  **30 s pour régler la broche** au début. Les configurations « poulies en haut » et « poulies en bas + barre »
  (4 min d'installation) restent disponibles via `poulies_c` dans programme.json, mais ne sont plus utilisées :
  - *Poulies à mi-hauteur (tirages)* : tirage à un bras, tirage deux mains, tirage haut, Pallof press, développé à un bras, flexion des poignets, mollets. **Règle : le câble sort à peu près droit du mur (± 30°), jamais croisé ni tiré de côté** (sinon il se tord dans la poulie).
  - *Poulies en haut* : tirage bras tendus, tirage à genoux, tirage visage, flexions moto, bird dog, mollets.
  La position de la broche conseillée (ex. « 3 plaques (6 kg) ») s'affiche pour chaque exercice ; ajuste-la
  pour faire 12 à 20 répétitions avec 2 à 3 en réserve.
- **Préparation moto (Himalaya, été 2027)**, intégrée à la séance C : anti-rotation (Pallof press),
  haut du dos et posture (écarté inversé, tirage visage), bas du dos (bird dog), position debout sur les
  cale-pieds (flexions moto), tenue du guidon (flexion des poignets), endurance (marche, VTT).
- **Dehors ou dedans, au choix** : au démarrage de la marche ou de l'intensité, l'app demande
  *Dehors* (marche, montées à VTT) ou *Dedans* (marche sur place, montées de step). Le vélo
  d'appartement apparaît dès que `"equipement": ["velo"]` est dans `programme.json` (marche → 30 min
  de vélo facile ; intensité → 5 × 2 min d'effort soutenu). L'Apple Watch à lancer est adaptée
  (Marche en extérieur / intérieur, Vélo en extérieur / intérieur).
- **Début de séance** : écran « Lance l'Apple Watch » (20 s, ou « Passer » dès que la montre est lancée).
- **Avant chaque nouvel exercice**, pendant le repos de 75 s : **description détaillée** à l'écran et à la voix
  (installation, mouvement, respiration) avec le dessin animé.
- **Séance guidée** : nom de l'exercice en très gros, **dessin animé du mouvement**, répétitions visées,
  « série 2 sur 3 », minuteur de série, repos de 60 à 90 s avec compte à rebours et bip, consignes
  de respiration à la voix. Bande permanente : « 12 à 20 répétitions · Expire à l'effort ·
  2-3 répétitions en réserve ».
- **Sauna** : pas de minuteur. Un bouton **« Sauna fait ✓ »** à toucher en sortant ; l'app note le
  sauna avec un début égal à « maintenant − durée prévue » (25 min par défaut).
- **Demain** : la veille, l'app affiche la séance du lendemain, sa durée, le matériel à préparer et
  les horaires à partir de **l'heure de lever** : **6 h 00 par défaut** (Réglages › Lever habituel), puis
  le temps entre le lever et le début (15 min). Ex. : séance A ≈ 33 min → *Lever 6 h · début 6 h 15 · fin 6 h 48*.
  **Chaque soir**, la carte « Demain » permet d'ajuster le lever du lendemain (− 15 min / + 15 min ou heure
  tapée) ; cet ajustement ne vaut que pour ce jour-là, ensuite on revient au lever habituel.
  Jour marche + sauna : 30 + 25 + 10 min de transition. Après 18 h, cette carte passe en premier.
- **Bilan** à partir des séances faites : semaine en cours jour par jour (prévu / fait), compteurs
  force / sauna / soirs / marche par rapport aux cibles, régularité de la force sur 4 semaines,
  tableau des 4 dernières semaines, calendrier. Bouton **Rattrapage** si une séance de force a été manquée.
- **Au lancement, haltères ou espalier** : « Séance complète… » et chaque durée express ouvrent un écran
  de choix. *Haltères (classique)* = séance A ou B (la suivante des deux) ; *Espalier (poulies)* = séance C.
  Le choix conseillé par l'ordre du programme porte une coche ✓.
- **Hors programme** : séance express de 10, 15, 20, 30 ou 40 min. *Haltères* : exercices de A et B
  seulement ; *espalier* : exercices aux poulies à hauteur de poitrine d'abord (30 s pour la broche), puis A / B
  si le temps le permet. Échauffement et mollets excentriques toujours inclus, sans toucher à l'alternance.
- **Météo Annecy** (Open-Meteo) : intérieur / extérieur, **meilleure fenêtre VTT de 2 h** sur 3 jours,
  rappel de protection solaire si UV ≥ 3, alerte boue si > 5 mm de pluie sur 24 h. Si la météo ne
  répond pas en 3 s : « Météo indisponible — séance en intérieur ».
- Fin de séance : récapitulatif et rappel **« Enregistre la séance sur l'Apple Watch : Renforcement
  musculaire fonctionnel »** (sans cela, rien n'arrive dans Apple Santé).

## Redéfinir les objectifs (après chaque analyse mensuelle)

Tout se règle dans `programme.json`, sans toucher à la page :

```json
{
  "version": "2026-11",
  "note": "Texte libre affiché dans le bilan.",
  "semaine": { "lundi": "force", "mardi": "marche", "mercredi": "force", "jeudi": "marche",
               "vendredi": "force", "samedi": "sortie_longue", "dimanche": "repos" },
  "sauna": { "jours": ["mardi", "jeudi"], "duree_min": 25 },
  "cibles": { "force": 3, "sauna": 2, "soir": 7, "marche": 2 },
  "intensite": false,
  "seance_c": true,
  "poulies_c": [1],
  "plaque_kg": 2,
  "equipement": ["velo"],
  "velo": { "pmax_w": 120 },
  "repos_series_s": 60,
  "repos_exercices_s": 75,
  "objectifs": ["…", "…"]
}
```

- Valeurs possibles pour chaque jour : `force`, `marche`, `sortie_longue`, `intensite`, `repos`.
- `intensite: true` ajoute la séance intensité (5 × 2 min de montées de step) : proposée en option,
  et utilisée le jour `sortie_longue` s'il n'y a pas de fenêtre VTT.
- `velo.pmax_w` : puissance maximale du dernier test d'effort, base de toutes les cibles en watts ; `cibles.endurance_min` : minutes de cardio visées par semaine.
- `seance_c: false` revient à l'alternance A / B seule ; `poulies_c` : configurations des poulies de la séance C
  (`[1]` = toujours à hauteur de poitrine ; `[1, 2, 3]` = rotation avec poulies en haut puis en bas + barre) ; `plaque_kg` = poids d'une plaque de l'espalier ;
  `equipement: ["velo"]` active le vélo d'appartement.
- Les repos sont toujours ramenés entre 60 et 90 s, même si le fichier indique autre chose.
- Les exercices, les séries et les fourchettes de répétitions (jamais sous 12) sont dans la page et
  ne se modifient pas par ce fichier.

Après modification : `git commit -am "programme 2026-12" && git push`. L'app relit le fichier à chaque
ouverture (copie en cache si hors ligne). Le numéro de `version` est inscrit dans chaque ligne du CSV,
ce qui permet de comparer les mois entre eux.

## Export CSV pour l'analyse mensuelle

Accueil › Réglages › **Exporter l'historique (CSV)** → feuille de partage iOS (Enregistrer dans
Fichiers, AirDrop, Mail…). Fichier `coach-historique-AAAA-MM-JJ.csv`, séparateur `;`, UTF-8,
**une ligne par élément de séance** :

| colonne | contenu |
|---|---|
| `date`, `jour` | date de la séance |
| `seance`, `code` | ex. « Séance A » / `A` ; codes : A, B, C (espalier), V (home trainer), T (sortie VTT), L (libre / express), I (intensité), M (marche), N (sauna), S (soir) |
| `statut` | `terminée` ou `interrompue` (arrêtée après plus d'1 min ; absente du bilan, présente dans l'export) |
| `heure_debut`, `heure_fin`, `duree_min` | horaires réels de la séance, à recaler sur les entraînements Apple Watch |
| `programme_du_jour` | ce qui était prévu ce jour-là (ex. « Marche 30 min + sauna ») |
| `element` | exercice ou bloc (Échauffement, Tirage horizontal, Sauna infrarouge…) |
| `prevu`, `fait` | séries prévues / séries faites (« Passer » compte comme fait) |
| `cible` | répétitions ou durée visées |
| `debut_element`, `fin_element` | horaires de l'exercice, pour isoler la fréquence cardiaque exercice par exercice |
| `version_programme` | version de `programme.json` en vigueur |
| `lieu` | `dehors`, `dedans` ou `velo` pour la marche et l'intensité |
| `config_espalier` | 1 (poulies à mi-hauteur) ou 2 (poulies en haut) pour la séance C |

Un exemple produit par les tests se trouve dans `captures/exemple-coach-historique-*.csv` (non publié).

L'historique est stocké dans l'iPhone (localStorage de l'app). Exporte-le au moins une fois par mois :
c'est ta sauvegarde.

---

## Publier sur GitHub Pages

`gh` n'est pas installé sur ce Mac, donc on passe par le site pour créer le dépôt.

1. Sur https://github.com/new : nom **`coach`**, **Public**, ne coche rien.
2. Dans le Terminal :

```bash
cd ~/PortfolioOS/coach
```

```bash
git init -b main
```

```bash
git add index.html sw.js manifest.webmanifest programme.json icon-180.png icon-192.png icon-512.png README.md .nojekyll .gitignore
```

```bash
git commit -m "Coach : programme hebdomadaire guidé"
```

```bash
git remote add origin https://github.com/TON-UTILISATEUR/coach.git
```

```bash
git push -u origin main
```

3. Sur GitHub : **Settings › Pages › Build and deployment › Source : Deploy from a branch ›
   Branch : `main` / `(root)` › Save**. Une à deux minutes plus tard : `https://TON-UTILISATEUR.github.io/coach/`.

Le dépôt est public : il contient le programme d'entraînement et les objectifs, mais aucune donnée de
santé. Ne mets jamais d'export Apple Santé ni de CSV d'historique dans ce dossier (`captures/` et les
`*.csv` sont exclus par `.gitignore`).

### Installer sur l'iPhone

Safari › ouvre l'URL › Partager › **Sur l'écran d'accueil** › « Coach ». L'app s'ouvre en plein écran
et fonctionne hors ligne après le premier chargement (sans météo, donc séance en intérieur).
Utilise toujours la même entrée (l'icône **ou** Safari) : sur iOS, elles ont chacune leur propre historique.

---

## Lancer l'AirPlay sur l'Apple TV

1. Allume l'Apple TV (même Wi-Fi que l'iPhone).
2. Active un mode de concentration (ex. **Sport**) pour que les notifications n'apparaissent pas à l'écran.
3. Ouvre **Coach**, déverrouille la rotation et tourne l'iPhone **en paysage** : la mise en page
   paysage est conçue pour la recopie (testée en 844 × 390 et 932 × 430).
4. Centre de contrôle › **Recopie de l'écran** › choisis l'Apple TV.
5. Appuie sur **Démarrer** : ce premier appui débloque aussi le son sur iOS. Voix et bips sortent sur le téléviseur.
   Si le son reste sur l'iPhone : Centre de contrôle › appui long sur la vignette de lecture › icône AirPlay › choisis l'Apple TV.
6. Pose le téléphone : la séance s'enchaîne seule. *Pause*, *Passer* et *Arrêter* restent disponibles.

Écran allumé : vidéo muette d'une seconde en boucle + Wake Lock. **Si l'écran s'éteint quand même :
Réglages › Luminosité et affichage › Verrouillage automatique › Jamais** (pense à le remettre ensuite).
Pas de son : vérifie le bouton « Son » de l'app, le volume de l'Apple TV et le commutateur silencieux.
Meilleure voix française : Réglages › Accessibilité › Contenu énoncé › Voix › Français.

## Automatisation Raccourcis (facultatif)

Rappel du soir pour préparer le lendemain : Raccourcis › **Automatisation** › **+** › **Heure de la
journée** › 21 h 00, tous les jours › **Exécuter immédiatement** › action **Ouvrir les URL** avec
`https://TON-UTILISATEUR.github.io/coach/`. La carte « Demain » s'affiche en premier après 18 h et
donne l'heure de lever. Tu peux ensuite régler ton réveil à la main ; la page ne peut pas le faire elle-même.

La recopie AirPlay ne se déclenche pas de façon fiable par un Raccourci : lance-la depuis le Centre de contrôle.

## Ce que l'app ne fait pas

- **Aucune intégration Apple Santé / HealthKit** : c'est impossible depuis une page web. Rien n'est
  lu ni écrit dans Santé. L'analyse santé se fait chaque mois à partir de l'export Apple Santé et du
  CSV de Coach, en dehors de l'app.
- Pas de minuteur de sauna, pas de notifications push, pas de compte, pas de serveur, pas de base de données.
- Aucun exercice hors programme, aucune série sous 12 répétitions, aucune suggestion de charge, aucun saut.

### Durées réelles

Avec 15 à 17 séries et des repos de 60 s (même exercice) / 75 s (changement d'exercice), la séance A
dure **≈ 33 min**, la B **≈ 40 min**, l'intensité ≈ 35 min, la séance du soir 9 min (écran Apple Watch et installation de 75 s compris).
Le minuteur de série compte ~3 s par répétition au bas de la fourchette (5 s pour les mollets
excentriques) + 10 s de mise en place ; « Passer » si tu finis plus tôt.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète |
| `programme.json` | Programme et objectifs, à redéfinir après chaque analyse |
| `manifest.webmanifest`, `icon-*.png` | Ajout à l'écran d'accueil, nom court « Coach » |
| `sw.js` | Fonctionnement hors ligne (un service worker doit être un fichier séparé) |
| `voix.m4a`, `voix.json` | Toutes les annonces vocales (voix Thomas) dans un seul fichier audio : il passe par AirPlay et joue plus fort que la synthèse vocale |
| `outils/generer_voix.py` | Outil de maintenance pour régénérer les voix (pas besoin de le publier) |
| `outils/test_coach.py` | Tests de bout en bout (Playwright), à lancer avant chaque publication (pas besoin de le publier) |
| `.nojekyll` | Sert les fichiers tels quels sur GitHub Pages |

## Tests effectués (Playwright, Chromium)

52 vérifications OK. Elles couvrent :
- chaque phrase prononcée présente dans `voix.m4a` (9 séances parcourues), lecture réelle dans WebKit ;
- les descriptions et dessins des 12 exercices visibles sans chevauchement en 844 × 390, 932 × 430 et 1280 × 720 ;
- les captures en 1280 × 720 et 390 × 844 ;
- la recopie paysage en 844 × 390 et 932 × 430, sans chevauchement avec la bande ;
- l'absence de tout terme de santé dans la page ;
- les dessins pendant les séries et les repos ;
- le programme du mardi (marche puis « Sauna fait ✓ ») et le dimanche de repos ;
- l'heure de lever (7 h 13 ; 6 h 43 avec une fin à 7 h 30 ; 6 h 40 le jeudi, marche + sauna) ;
- un `programme.json` modifié (intensité, jours de sauna, repos ramené à 60 s) ou absent ;
- la météo en échec, sans réponse (bascule à 3 s), sous la pluie et de nuit ; la fenêtre VTT, les UV et la boue ;
- l'alternance A/B/A après rechargement, la séance libre et le bilan 3/3 ;
- l'export CSV (une ligne par exercice, séries faites, séance interrompue) ;
- le chargement hors ligne.

Non testé sur un vrai iPhone ni sur l'Apple TV : voix iOS, recopie AirPlay, maintien de l'écran, feuille de partage.
