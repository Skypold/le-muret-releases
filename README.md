# Pit Wall Télémétrie

[![Télécharger](https://img.shields.io/github/v/release/Skypold/pitwall-releases?label=t%C3%A9l%C3%A9charger&style=flat-square&color=e10600)](https://github.com/Skypold/pitwall-releases/releases/latest) ![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=flat-square&logo=windows&logoColor=white) ![Jeux](https://img.shields.io/badge/jeux-AC%20EVO%20%C2%B7%20F1%2025%20%C2%B7%20FH6-555?style=flat-square)

Application de télémétrie simracing pour **Assetto Corsa EVO**, **F1 25** et **Forza Horizon 6**. Pit Wall enregistre chaque tour, analyse ton pilotage virage par virage, te parle pendant que tu roules et garde la trace de tes setups. Gratuit, un seul fichier `PitWall.exe`, rien à installer.

**[⬇ Télécharger la dernière version](https://github.com/Skypold/pitwall-releases/releases/latest)**

## Ce que fait Pit Wall

- **Tours enregistrés automatiquement**, avant ou après le lancement du jeu, avec vitesse, freins, accélérateur, rapport, volant, pneus et carburant.
- **Analyse virage par virage** : où tu perds du temps par rapport à ton tour de référence, point de freinage, vitesse mini, sortie de virage.
- **Coach vocal** : quelques secondes avant le freinage, au plus 3 ordres courts par tour sur les virages où tu perds le plus (« 3, freine plus tard »). La voix passe par Windows, même jeu en plein écran.
- **Suivi du setup** : le setup enregistré est copié dans la session (AC EVO) ou lu directement dans le jeu (F1 25). Comparaison de deux setups.
- **Échange de sessions** avec un autre pilote (export et import en zip).
- **Mises à jour intégrées** : un bandeau propose la nouvelle version, Pit Wall se met à jour et redémarre.

## Installation

1. Télécharger `PitWall.exe` depuis la [dernière version](https://github.com/Skypold/pitwall-releases/releases/latest) et le ranger dans un dossier à toi, par exemple `C:\Users\<nom>\Pit Wall`.
2. Le lancer. Windows peut afficher « Windows a protégé votre ordinateur » (application non signée) : cliquer **Informations complémentaires**, puis **Exécuter quand même**.
3. Au premier lancement, un assistant demande ton nom de pilote, ton jeu (avec vérification en direct) et la voix.

Les sessions et réglages sont rangés dans `C:\Users\<nom>\Pit Wall`, sur le disque local. Les mises à jour n'y touchent pas.

## Réglages à faire dans le jeu

| Jeu | Où | Réglage |
|---|---|---|
| Assetto Corsa EVO | rien à régler | Pit Wall lit la mémoire partagée du jeu |
| F1 25 | Réglages > Télémétrie | UDP activée, diffusion désactivée, IP `127.0.0.1`, port `20777`, 60 Hz, format UDP 2025 |
| Forza Horizon 6 | Paramètres > HUD et jouabilité | Data Out activé, IP `127.0.0.1`, port `5400` |

Le bouton **?** dans Pit Wall rappelle ces réglages.

## Limites connues

- **Forza Horizon 6** n'envoie ni le nom du circuit, ni le numéro de tour en contre-la-montre, ni le setup : Pit Wall reconnaît le tracé par sa zone de départ et chronomètre les tours lui-même (à ±0,02 s environ du chrono du jeu). Les sprints A→B ne sont pas découpés en tours.
- **F1 25** : carburant en kg, pneus en température intérieure et de surface.
- Windows uniquement.

## Versions

Le détail de chaque version est dans les [notes de version](https://github.com/Skypold/pitwall-releases/releases).

| Version | Date | En bref |
|---|---|---|
| 1.0.6 | 13/12/2026 | Contre-la-montre Forza Horizon 6 enregistrés (tours et chrono calculés par Pit Wall) |
| 1.0.5 | 13/12/2026 | Mise à jour possible depuis un dossier protégé, erreur lisible |
| 1.0.4 | 13/12/2026 | FH6 : un tracé = une session, rembobinage géré ; F1 25 : écuries F2, qualif et sprint séparées |
| 1.0.3 | 13/12/2026 | Mises à jour via Windows si le certificat n'est pas reconnu |
| 1.0.2 | 13/12/2026 | Choix du jeu, alertes de configuration, une seule instance |
| 1.0.1 | 13/12/2026 | Données sur le disque local au lieu de Documents (OneDrive) |
| 1.0.0 | 13/12/2026 | Première version publique : AC EVO, F1 25, Forza Horizon 6 |

## Auteur

Paul-Émile Ducatel, ingénieur génie industriel (EILCO). Pit Wall n'est affilié à aucun éditeur de jeu. Le code source n'est pas public ; ce dépôt ne contient que les téléchargements.

<!-- portfolio -->
## Autres projets F1

- [Pit Wall Strategy](https://github.com/Skypold/pit-wall-strategy) · Simulateur de stratégie de course calé sur la saison 2026
- [Race Engineer](https://github.com/Skypold/f1-race-engineer) · Replay des séances 2026, arrêts aux stands, stratégie, analyste
- [Prédire la qualif et la course depuis les essais libres](https://github.com/Skypold/f1-prediction-essais-libres)
- [Braking Lab](https://github.com/Skypold/f1-braking-lab) · Freinage de deux pilotes comparé virage par virage
- [Twin Garage](https://github.com/Skypold/f1-twin-garage) · Garage 3D d'un jumeau numérique F1 2026
- [Ride Height vs Plank Wear](https://github.com/Skypold/f1-ride-height-plank) · Effet de sol, hauteur de caisse et usure du patin
- [PU Thermal Efficiency](https://github.com/Skypold/f1-pu-thermal-efficiency) · Ce que vaut un point de rendement thermique
