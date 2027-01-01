<img src="logo.svg" width="96" alt="Logo Le Muret">

# Le Muret

**Français** · [English](README.en.md)

> **Avant, ça s'appelait Pit Wall.** L'application a changé de nom avec la version 1.3.0, tes sessions sont reprises automatiquement. [L'histoire du projet](HISTOIRE.md)

[![Télécharger](https://img.shields.io/github/v/release/Skypold/le-muret-releases?label=t%C3%A9l%C3%A9charger&style=flat-square&color=e10600)](https://github.com/Skypold/le-muret-releases/releases/latest) ![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square&logo=windows&logoColor=white) ![Jeux](https://img.shields.io/badge/jeux-AC%20EVO%20%C2%B7%20F1%2025%20%C2%B7%20FH6%20%C2%B7%20F1M24-555?style=flat-square)

Application de télémétrie simracing pour **Assetto Corsa EVO**, **F1 25** et **Forza Horizon 6**, et muret de course pour **F1 Manager 2024**. **Le Mans Ultimate** arrive en phase de test. Le Muret enregistre chaque tour, te dit où tu perds du temps, te parle pendant que tu roules et garde la trace de tes setups. En français ou en anglais. Gratuit, un seul fichier `LeMuret.exe`, rien à installer.

**[⬇ Télécharger la dernière version](https://github.com/Skypold/le-muret-releases/releases/latest)** · **[💬 Rejoindre le Discord](https://discord.gg/7C6tNtNkBY)**

Le Discord du Muret sert à signaler un bug, proposer une idée et voter pour les prochaines nouveautés.

![L'accueil : une photo et une couleur par jeu](captures/accueil.jpg)

![Le bilan d'une séance : meilleur tour, objectif et virages où tu perds du temps](captures/bilan.jpg)

## Ce que fait Le Muret

- **Bilan de séance** : ton meilleur tour, les deux virages où tu perds le plus et un seul objectif, adapté à ton niveau.
- **Objectifs de la semaine** : jours de piste, tours propres et virages réussis, d'après tes semaines précédentes.
- **Tour d'un ami** : envoie ton meilleur tour dans un fichier, sans compte. Chacun voit dans quels virages l'autre est plus rapide, et pourquoi.
- **Téléphone en second écran** : scanne un QR code, et l'écart à la référence, les temps, le carburant et les pneus s'affichent en direct par ton Wi-Fi.
- **Programme de progression** : un objectif par séance, cinq étapes, trois niveaux, et une courbe semaine après semaine.
- **Stratégie d'endurance** : plusieurs plans d'arrêts comparés, à partir de ta consommation et de tes temps.
- **Tours enregistrés automatiquement**, avant ou après le lancement du jeu, avec vitesse, freins, accélérateur, rapport, volant, pneus et carburant.
- **Analyse virage par virage** : où tu perds du temps par rapport à ton tour de référence, point de freinage, vitesse mini, sortie de virage.
- **Référence qui s'améliore virage par virage** : tes meilleurs passages, ligne droite suivante comprise, remplacent ceux du tour de référence pour l'overlay et le coach.
- **Coach vocal** : quelques secondes avant le freinage, au plus 3 ordres courts par tour sur les virages où tu perds le plus (« 3, freine plus tard »). Voix de Windows, ou huit voix naturelles à télécharger (quatre en français, quatre en anglais) qui marchent ensuite sans connexion.
- **Mode drift** (AC EVO et Forza Horizon 6) : un score en direct avec un multiplicateur, comme dans un jeu de skate, et le classement de tes meilleurs passages par circuit et par voiture.
- **Muret de course pour F1 Manager 2024** : classement en direct, pneus, plans d'arrêts, stratégies adverses et onglet Écurie.
- **Réglages de la voiture dans F1 Manager 2024** : tu notes l'avis du pilote, Le Muret propose l'essai suivant jusqu'au réglage idéal.
- **Overlay en jeu** : delta, secteurs, barre de freinage et bilan de chaque virage.
- **Conseils de setup selon ton style** : dis comment tu aimes ta voiture, Le Muret propose un réglage à essayer (valeurs exactes dans F1 25), puis compare tes temps et te dit de garder ou d'annuler.
- **Suivi du setup** : le setup enregistré est copié dans la session (AC EVO) ou lu directement dans le jeu (F1 25). Comparaison de deux setups.
- **Partage de setups entre amis** : un fichier à envoyer, comparé au tien à la réception, puis copié dans AC EVO en un clic. Pour F1 25, les valeurs sont à recopier au garage.
- **Échange de sessions** avec un autre pilote (export et import en zip).
- **Mises à jour intégrées** : un bandeau propose la nouvelle version, Le Muret se met à jour et redémarre.

![Le tour d'un ami comparé au tien, données d'exemple](captures/ami.jpg)

![Le téléphone en second écran, course inventée](captures/telephone.jpg)

![Le programme de progression, données d'exemple](captures/programme.jpg)

![Les objectifs de la semaine](captures/semaine.jpg)

![Le score de drift par-dessus le jeu, valeurs de démonstration](captures/drift.png)

![La recherche du réglage idéal dans F1 Manager 2024](captures/voiture.jpg)

## Installation

1. Télécharger `LeMuret.exe` depuis la [dernière version](https://github.com/Skypold/le-muret-releases/releases/latest) et le ranger dans un dossier à toi, par exemple `C:\Users\<nom>\Le Muret`.
2. Le lancer. Windows peut afficher « Windows a protégé votre ordinateur » (application non signée) : cliquer **Informations complémentaires**, puis **Exécuter quand même**.
3. Au premier lancement, un assistant demande ton nom de pilote, ton jeu (avec vérification en direct) et la voix.

Les sessions et réglages sont rangés dans `C:\Users\<nom>\Le Muret`, sur le disque local. Les mises à jour n'y touchent pas. Tes sessions ne sont jamais envoyées sur Internet : [ce que fait Le Muret pour ta sécurité](SECURITY.md).

## Réglages à faire dans le jeu

| Jeu | Où | Réglage |
|---|---|---|
| Assetto Corsa EVO | rien à régler | Le Muret lit la mémoire partagée du jeu |
| F1 25 | Réglages > Télémétrie | UDP activée, diffusion désactivée, IP `127.0.0.1`, port `20777`, 60 Hz, format UDP 2025 |
| Forza Horizon 6 | Paramètres > HUD et jouabilité | Data Out activé, IP `127.0.0.1`, port `5400` |
| Le Mans Ultimate (phase de test) | Settings > Gameplay | Enable Plugins sur ON, puis relancer le jeu |

Le bouton **?** dans Le Muret rappelle ces réglages.

**Téléphone en second écran :** Réglages > Téléphone en second écran, puis scanne le QR code. Le téléphone doit être sur le même Wi-Fi que le PC.

**F1 25 sur console, ou toutes tes sessions sur un autre appareil :** active « Accès depuis le réseau » dans Réglages, puis relance Le Muret. Sur la console, mets l'adresse IP de ton PC à la place de `127.0.0.1`. À réserver à ton réseau personnel.

## Limites connues

- **Le Mans Ultimate** est en phase de test : écrit d'après la description technique du jeu, pas encore confirmé en piste. Compare les chiffres à ceux du jeu et dis-nous sur le Discord ce qui est faux.
- **Programme de progression** : première version, les seuils seront réglés avec vos retours.
- **Forza Horizon 6** n'envoie ni le nom du circuit, ni le numéro de tour en contre-la-montre, ni le setup : Le Muret reconnaît le tracé par sa zone de départ et chronomètre les tours lui-même (à ±0,02 s environ du chrono du jeu). Les sprints A→B ne sont pas découpés en tours.
- **F1 25** : carburant en kg, pneus en température intérieure et de surface.
- Les numéros de virage sont ceux du Muret, pas toujours ceux du circuit officiel.
- **Drift** : première version, le barème évoluera avec vos retours. Les jeux ne donnent ni les bords de piste ni les zones peintes : Le Muret place ses propres zones d'après les virages connus du circuit. Pas de zones en balade libre.
- **Partage de setups vers AC EVO** : tout neuf, pas encore confirmé en jeu. Si un setup copié n'apparaît pas dans le jeu, dis-le sur le Discord.
- Windows uniquement.

## Versions

Le détail de chaque version est dans les [notes de version](https://github.com/Skypold/le-muret-releases/releases).

| Version | Date | En bref |
|---|---|---|
| 2.0.0 | 01/01/2027 | Refonte visuelle, tour d'un ami, téléphone en second écran, programme de progression, stratégie d'endurance, Le Mans Ultimate en phase de test |
| 1.6.0 | 30/12/2026 | Conseils de setup adaptés au style de pilotage, équilibre corrigé dans l'onglet Setup |
| 1.5.2 | 29/12/2026 | Référence améliorée virage par virage, temps au tour, rapport AC EVO et overlay corrigés |
| 1.5.1 | 24/12/2026 | Sécurité renforcée ([détails](SECURITY.md)) |
| 1.5.0 | 24/12/2026 | Mode drift, réglages de la voiture dans F1 Manager 2024 |
| 1.4.0 | 24/12/2026 | Bilan et objectifs, anglais, voix naturelles, partage de setups |
| 1.3.2 | 23/12/2026 | Overlay : message clair quand il manque un tour de référence |
| 1.3.1 | 23/12/2026 | Nouveau logo |
| 1.3.0 | 23/12/2026 | Pit Wall devient Le Muret |
| 1.2.0 | 22/12/2026 | Overlay en jeu |
| 1.1.x | 21/12/2026 | F1 Manager 2024 |
| 1.0.6 | 13/12/2026 | Contre-la-montre Forza Horizon 6 enregistrés (tours et chrono calculés par Pit Wall) |
| 1.0.5 | 13/12/2026 | Mise à jour possible depuis un dossier protégé, erreur lisible |
| 1.0.4 | 13/12/2026 | FH6 : un tracé = une session, rembobinage géré ; F1 25 : écuries F2, qualif et sprint séparées |
| 1.0.3 | 13/12/2026 | Mises à jour via Windows si le certificat n'est pas reconnu |
| 1.0.2 | 13/12/2026 | Choix du jeu, alertes de configuration, une seule instance |
| 1.0.1 | 13/12/2026 | Données sur le disque local au lieu de Documents (OneDrive) |
| 1.0.0 | 13/12/2026 | Première version publique : AC EVO, F1 25, Forza Horizon 6 |

## Auteur

Paul-Émile Ducatel, ingénieur génie industriel (EILCO). Le Muret n'est affilié à aucun éditeur de jeu. Le code source n'est pas public ; ce dépôt ne contient que les téléchargements.

## Voix naturelles

Elles ne sont pas dans `LeMuret.exe` : l'application les télécharge à ta demande chez leurs auteurs. Moteur [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (k2-fsa), avec Piper, Kokoro et eSpeak NG. Siwis (corpus SIWIS, CC BY 4.0), Jessica et Pierre (corpus UPMC, CC BY-SA 4.0), Northern English (OpenSLR 83, CC BY-SA 4.0), Jenny (Dioco), voix Kokoro (hexgrad, Apache 2.0).

<!-- portfolio -->
## Autres projets F1

- [Pit Wall Strategy](https://github.com/Skypold/pit-wall-strategy) · Simulateur de stratégie de course calé sur la saison 2026
- [Race Engineer](https://github.com/Skypold/f1-race-engineer) · Replay des séances 2026, arrêts aux stands, stratégie, analyste
- [Prédire la qualif et la course depuis les essais libres](https://github.com/Skypold/f1-prediction-essais-libres)
- [Braking Lab](https://github.com/Skypold/f1-braking-lab) · Freinage de deux pilotes comparé virage par virage
- [Twin Garage](https://github.com/Skypold/f1-twin-garage) · Garage 3D d'un jumeau numérique F1 2026
- [Ride Height vs Plank Wear](https://github.com/Skypold/f1-ride-height-plank) · Effet de sol, hauteur de caisse et usure du patin
- [PU Thermal Efficiency](https://github.com/Skypold/f1-pu-thermal-efficiency) · Ce que vaut un point de rendement thermique
