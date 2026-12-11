# Global Gaming Hub (GGH)

Votre mémoire vidéoludique personnelle : jeux, sessions, temps de jeu, succès et trophées, objectifs et statistiques,
toutes plateformes confondues (PC, consoles, émulation), réunis dans une seule application. Vos données restent
**sur votre appareil**, sans compte à créer.

GGH s'appelait auparavant *Universal Gaming Tracker (UGT)*. Seul le nom affiché a changé : les fichiers gardent le
préfixe `UGT`, et une version déjà installée se met à jour en conservant toutes ses données.

**[Télécharger la dernière version](https://github.com/Matsashi/UniversalGamingTracker/releases/latest)** ·
[Toutes les versions](https://github.com/Matsashi/UniversalGamingTracker/releases)

## Aperçu

![Accueil : dernière partie, statistiques personnelles, derniers succès, jeux presque à 100 %](docs/screenshots/accueil.jpg)

| Bibliothèque | Fiche d'un jeu |
|---|---|
| ![Bibliothèque : favoris et tous les jeux en jaquettes, avec temps de jeu et progression des succès](docs/screenshots/bibliotheque.jpg) | ![Fiche d'un jeu : bannière, temps de jeu, succès débloqués et prochains succès à viser](docs/screenshots/fiche-jeu.jpg) |

![Statistiques : records, succès par année, jeux les plus joués, temps par plateforme](docs/screenshots/statistiques.jpg)

## Fonctionnalités

- **Suivi automatique des parties** : GGH repère le jeu lancé, ouvre une session, compte le temps de jeu et la
  ferme à la fin, sans action de votre part. Fermer la fenêtre le laisse travailler depuis la zone de notification.
- **Bibliothèque unifiée** : un jeu possédé sur plusieurs plateformes forme une seule fiche avec ses éditions
  (rapprochement réversible), jaquettes et bannières, temps de jeu importé des plateformes, notes, statut et
  liste des prochains jeux.
- **Succès et trophées** : catalogue, déblocages et rareté de chaque plateforme, notification en direct pendant la
  partie, succès épinglables dans un encart affiché par-dessus le jeu (raccourci `Ctrl+Maj+U` par défaut).
- **Succès GGH** : des succès transversaux, à paliers, calculés à partir de tout votre historique (temps de jeu,
  jeux terminés, raretés, séries de jours…), désactivables.
- **Objectifs personnels** : vos propres défis pour n'importe quel jeu (terminer sans mourir, tout trouver, finir en
  moins de 5 heures…).
- **Statistiques et historique** : tableau de bord, statistiques réorganisables, historique des sessions, sessions
  notées à la main (temps de jeu hors PC), plateforme « Mobile ».
- **Partage** d'un succès sous forme d'image : Discord (publication directe dans les salons choisis), X, Bluesky,
  Facebook, Instagram, Threads, Reddit.
- **Sauvegardes et exports** : sauvegarde automatique de la base, restauration, export complet en JSON, sessions et
  succès en CSV.
- **Application mobile** (Android, et iOS à installer soi-même) synchronisée avec le PC, voir plus bas.
- **Plugins** : un connecteur supplémentaire (launcher, émulateur, service) s'ajoute en déposant sa DLL dans le
  dossier des plugins.
- **9 langues** : français, anglais, espagnol, allemand, italien, portugais (Brésil), russe, chinois simplifié et
  japonais (par défaut, celle du système). Thème sombre, clair ou celui du système.

## Plateformes prises en charge

| Source | Ce que GGH récupère | Configuration |
|---|---|---|
| **Steam** | Jeux installés et jeu en cours, bibliothèque, temps de jeu, succès et rareté | « Se connecter avec Steam » ; clé API Web Steam pour les succès, la rareté et les jeux possédés |
| **Xbox** (consoles et PC) | Bibliothèque, succès | Clé personnelle [OpenXBL](https://xbl.io) (service tiers, connexion Microsoft) |
| **PlayStation** (PS5, PS4, PS3, PS Vita) | Trophées ; temps de jeu PS4/PS5 si l'historique de jeux est visible | Votre seul pseudo PSN, trophées visibles par « Tout le monde ». Sony n'ayant pas d'API publique, ce service peut changer sans préavis |
| **RetroAchievements** | Succès des jeux rétro, déblocages en direct | Nom d'utilisateur + clé API Web |
| **Epic Games, GOG, Ubisoft Connect, application Xbox, Battle.net, Riot Games, Ankama Launcher, CurseForge** (modpacks Minecraft) | Jeux installés, sessions et temps de jeu | Aucune : détection automatique (Windows) |
| **Émulateurs** | Jeu en cours, sessions ; succès RetroAchievements identifiés automatiquement dans RetroArch, Dolphin, PCSX2, DuckStation et PPSSPP | Aucune (pour RetroArch sans RetroAchievements : activer les « Commandes réseau ») |
| **Jeux sans launcher** | Sessions et temps de jeu | Bibliothèque › « Ajouter un jeu », puis choisir l'exécutable |
| **IGDB** (base de jeux de Twitch) | Jaquettes et bannières manquantes | Facultatif : identifiants d'une application Twitch |

Émulateurs reconnus (30) : RetroArch, Dolphin, PCSX2, DuckStation, PPSSPP, RPCS3, Cemu, MAME, Ryujinx,
Yuzu (et dérivés : Suyu, Sudachi, Citron, Eden), Citra (Lime3DS, Azahar), melonDS, Xemu, Xenia, Vita3K, Flycast,
mGBA, VisualBoyAdvance-M, SameBoy, BGB, DeSmuME, pSX, Snes9x, bsnes, Mesen, FCEUX, Project64, simple64, ScummVM,
Redream.

Les comptes se lient dans **Paramètres › Comptes liés** ; l'import démarre aussitôt, puis une synchronisation
incrémentale a lieu à chaque lancement.

## Télécharger et installer

Tous les fichiers sont joints à chaque [release](https://github.com/Matsashi/UniversalGamingTracker/releases/latest) :

| Fichier | Pour qui |
|---|---|
| `UGT-Setup-<version>.exe` | **Windows** : installeur pour l'utilisateur courant, sans droits administrateur. |
| `UGT-<version>-portable.zip` | **Windows** : version portable, à décompresser puis lancer `UGT.exe`. |
| `UGT-<version>-linux-x64.tar.gz` | **Linux 64 bits** : décompresser, puis `sh install.sh` (commande `ugt` et entrée dans le menu des applications). |
| `UGT-<version>-android.apk` | **Android** : à installer sur le téléphone ou la tablette (autoriser l'installation d'applications de cette source). |
| `UGT-<version>-ios.ipa` | **iOS / iPadOS** : fichier **non signé**, à installer soi-même par sideload (AltStore, Sideloadly…). Pas encore testé sur iPhone. |

Les fichiers `.sig` accompagnant les quatre premiers servent à la mise à jour automatique (voir plus bas).

Tout ce dont GGH a besoin (.NET, interface, base de données) est inclus : rien d'autre à installer.
L'application n'étant pas signée, Windows peut afficher « Windows a protégé votre ordinateur » : cliquez sur
« Informations complémentaires », puis « Exécuter quand même ».

### Configuration requise

- **Windows** 64 bits (x64), conçu pour Windows 11.
- **Linux** 64 bits (x64) avec un bureau graphique (X11, ou Wayland via XWayland). Sous Linux, GGH suit Steam
  (classique ou Flatpak, Proton compris), Xbox, PlayStation, RetroAchievements, les émulateurs courants et les jeux
  ajoutés à la main ; les launchers propres à Windows ne sont pas détectés et la mise en pause après inactivité est
  réservée à Windows.
- **Android** 8.0 ou plus récent, téléphone ou tablette.
- **iOS / iPadOS** 15 ou plus récent (installation par sideload).

## Application mobile

L'application GGH pour Android et iOS emporte votre bibliothèque partout :

- consulter jeux, temps de jeu, succès (y compris ceux à débloquer), objectifs, statistiques et sessions récentes ;
- **démarrer une session** avec un chronomètre (notification en cours sur Android) ou **noter une session** jouée
  ailleurs ; ajouter des notes pendant une partie ;
- créer et modifier des objectifs, changer le statut d'un jeu, épingler des succès et un objectif ;
- usage sur tablette, en portrait comme en paysage.

**Appairage** : sur le PC, **Paramètres › Appareils mobiles › Associer un téléphone** affiche un QR code à scanner
dans l'application (ou un code à saisir), puis un code de vérification à 6 chiffres à comparer sur les deux appareils.
Jusqu'à 5 téléphones par PC, révocables à tout moment.

**Synchronisation** : le PC et le téléphone échangent par un relais en ligne qui ne voit que des données
**chiffrées** (AES-256) : la clé ne circule que par le QR code. Le PC envoie un résumé de la bibliothèque ; les
actions faites sur le téléphone sont appliquées par le PC à la synchronisation suivante. Aucune clé de compte ni
aucun identifiant n'est jamais envoyé au téléphone.

Sur iOS : pas de notification du chronomètre, et les nouvelles versions sont seulement signalées (lien vers la
release), sans installation automatique.

## Mises à jour automatiques

À chaque lancement, GGH compare sa version à la dernière release publiée ici. Une version plus récente est
téléchargée en arrière-plan, puis vérifiée par son empreinte SHA-256 **et sa signature** (fichier `.sig`) : une
archive non vérifiable est refusée. GGH propose ensuite de redémarrer pour l'installer, et affiche les nouveautés.
L'application Android fait de même avec l'APK ; l'application iOS signale seulement la nouvelle version.

## Confidentialité et données

- Pas de compte GGH : tout est stocké **localement**, dans `%LOCALAPPDATA%\UniversalGamingTracker` sous Windows,
  `~/.local/share/UniversalGamingTracker` sous Linux.
- Les clés et accès des comptes liés sont chiffrés sur le PC (DPAPI sous Windows ; AES-GCM avec une clé lisible par
  votre seul compte sous Linux) et ne sont envoyés qu'au service concerné.
- Les trophées PlayStation passent par un relais de GGH, connecté avec un compte PSN de service : aucun identifiant
  Sony ne vous est demandé.
- **Paramètres › Données** : sauvegardes, restauration, exports, et suppression complète des données de ce PC.
- À la désinstallation, vos données sont conservées sauf si vous choisissez de les supprimer
  (Linux : `sh uninstall.sh --purge`).

---

Ce dépôt ne contient que les versions publiées ; le code source est privé.
