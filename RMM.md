# RetroBat Marquee Manager - Wiki Documentation

Welcome to the documentation for **RetroBat Marquee Manager**. This tool dynamically displays marquees for your systems and games on a second screen or DMD hardware.

Bienvenue dans la documentation de **RetroBat Marquee Manager**. Cet outil affiche dynamiquement les marquees pour vos systèmes et jeux sur un second écran ou un matériel DMD.

---

## 📖 Navigation

- [Welcome / Bienvenue](#welcome--bienvenue)
- [Main Features / Fonctionnalités](#main-features--fonctionnalit%C3%A9s)
- [Configuration Menu / Menu Config](#configuration-menu--menu-de-configuration)
- [Overlay Designer / Designer d'Overlays](#overlay-designer--designer-doverlays)
- [In-Game Controls / Contrôles en jeu](#in-game-live-editor-controls--contr%C3%B4les-de-l%C3%A9diteur-en-jeu)
- [General Configuration ([Settings])](#general-configuration-settings)
- [Scrapers Configuration](#scrapers-scraperssource--screenscraper)
- [DMD Configuration](#dmd-configuration-dmd)
- [MPV Screen Configuration](#mpv-screen-configuration-screenmpv)
- [RetroAchievements Integration](#retroachievements-integration)
- [Pinball Support](#pinball-support-pinball)

---

## Welcome / Bienvenue

**EN:** Welcome to **RetroBat Marquee Manager**. This tool dynamically displays marquees for your systems and games on a second screen or DMD hardware.

**FR:** Bienvenue dans **RetroBat Marquee Manager**. Cet outil affiche dynamiquement les marquees pour vos systèmes et jeux sur un second écran ou un matériel DMD.

---

## Configuration Menu / Menu de Configuration

**EN:** You can access the configuration interface in two ways:
- **From System Tray:** Right-click the RetroBat Marquee Manager icon in the taskbar and select **Configuration**.
- **Via Command Line:** Launch the application with the `-menu` argument:
  ```bash
  RetroBatMarqueeManager.exe -menu
  ```
*Note: On the first run (if no config.ini exists), the menu will open automatically.*

**FR:** Vous pouvez accéder à l'interface de configuration de deux manières :
- **Depuis la Zone de Notification :** Clic-droit sur l'icône RetroBat Marquee Manager dans la barre des tâches et sélectionnez **Configuration**.
- **Via Ligne de Commande :** Lancez l'application avec l'argument `-menu` :
  ```bash
  RetroBatMarqueeManager.exe -menu
  ```
*Note : Au premier lancement (si config.ini n'existe pas), le menu s'ouvrira automatiquement.*

---

## Overlay Designer / Designer d'Overlays

**EN:** The visual editor allows you to customize the layout of RetroAchievements overlays without editing JSON files:
- Access it via the **RetroBat Marquee Manager Launcher**.
- **Features:** WYSIWYG editing, drag & drop positioning, color/font size customization, and **Live Preview**.
- **Compatibility:** Works for both MPV (Marquee screen) and DMD hardware.

**FR:** L'éditeur visuel vous permet de personnaliser la disposition des overlays RetroAchievements sans éditer de fichiers JSON :
- Accédez-y via le **RetroBat Marquee Manager Launcher**.
- **Fonctionnalités :** Édition WYSIWYG, positionnement par glisser-déposer, personnalisation des couleurs/tailles de police, et **Prévisualisation en Direct**.
- **Compatibilité :** Fonctionne aussi bien pour MPV (écran Marquee) que pour le matériel DMD.

---

## Main Features / Principales Fonctionnalités

### EN:
- **Dynamic Display**: Auto-detection of systems, collections, and games.
- **Smart Composition**: Automatic Logo + Fanart merging.
- **Overlay Designer**: Visual editor for RetroAchievements layouts.
- **Media Support**: PNG, JPG, SVG, and MP4 animations via MPV.
- **Live Real-Time Editor**: Adjust positions directly on screen while playing.
- **Smart Cache**: Periodic cleanup of generated temporary overlays.

### FR:
- **Affichage Dynamique** : Auto-détection des systèmes, collections et jeux.
- **Composition Intelligente** : Fusion automatique Logo + Fanart.
- **Designer d'Overlays** : Éditeur visuel pour les mises en page RetroAchievements.
- **Support Médias** : PNG, JPG, SVG et animations MP4 via MPV.
- **Éditeur Temps Réel** : Ajustez les positions directement à l'écran en jouant.
- **Cache Intelligent** : Nettoyage périodique des overlays temporaires générés.

---

## In-Game Live Editor Controls / Contrôles de l'Éditeur en Jeu

| Action (EN/FR) | Shortcut / Raccourci | Description (EN) | Description (FR) |
| :--- | :--- | :--- | :--- |
| Move Background / Déplacer Fond | `Ctrl + U/J/H/K` | Adjust Fanart or Video Crop position. | Ajuster la position du Fanart ou du recadrage Vidéo. |
| Move Foreground / Déplacer Logo | `Alt + U/J/H/K` | Adjust Game Logo position. | Ajuster la position du Logo du jeu. |
| Zoom Background / Zoom Fond | `Ctrl + N / B` | Zoom In / Out for background media. | Zoom Avant / Arrière pour le média de fond. |
| Scale Foreground / Taille Logo | `Alt + N / B` | Scale Logo Up / Down. | Agrandir / Réduire le Logo. |
| Adjustment Mode / Mode Ajustement | `Ctrl + V` | Enter Video/Logo Layout Adjustment mode (Static). | Entrer en mode ajustement Video/Logo (Statique). |
| Trimming Mode / Mode Découpe | `Ctrl + P` | Toggle Video Playback for trimming. | Activer la lecture Vidéo pour la découpe. |
| Set Trim Start / Début Découpe | `Ctrl + I` | Mark current time as video start. | Marquer le temps actuel comme début de vidéo. |
| Set Trim End / Fin Découpe | `Ctrl + O` | Mark current time as video end. | Marquer le temps actuel comme fin de vidéo. |

*Note: U/J/H/K = Up, Down, Left, Right. Press **Ctrl+V** first to enter adjustment mode.*

---

## General Configuration ([Settings])

- **MarqueeCompose**: Enable (true) or disable (false) the automatic merging of logo and fanart background.
- **ComposeMedia**: Preferred media type for background (`fanart` or `image`).
- **Topper Priority**: If `MarqueeAutoConvert=false` AND `MarqueeCompose=false`, the system prioritizes files ending in `-topper` (e.g. `game-topper.png`).
- **MarqueeVideoGeneration**: Automatically create marquee videos from existing game preview clips.
- **AutoStart**: `false` (off), `windows` (Scheduled Task), `retrobat` (plugin script).
- **Hardware Acceleration** (config.ini ONLY):
  - **HwDecoding**: MPV Playback (`auto`, `d3d11va`, `dxva2`, `no`).
  - **FfmpegHwEncoding**: Video Generation (`nvenc`, `h264_amf`, `h264_qsv`, `cpu`).

---

## Scrapers ([ScrapersSource] & [ScreenScraper])

- **MarqueeAutoScraping**: Enables automatic media scraping. Scraped media takes priority.
- **PrioritySource**: Order of usage for scrapers, comma-separated (e.g. `ScreenScraper, arcadeitalia`).
- **ScreenScraper Media Types**:
  - `screenmarquee`: High quality marquee (recommended for MPV).
  - `screenmarqueesmall`: Smaller marquee (recommended for DMD).
  - `wheel`: Clear logo.
  - `fanart`: Full background art.
  - `video`: Video snap (MP4).
  - `box-2D` / `box-3D`: Box art.

---

## DMD Configuration ([DMD])

- **DmdModel**: Hardware model (`virtualdmd`, `pin2dmd`, `zedmd`, `pixelcade`, etc.).
- **DmdWidth / DmdHeight**: Resolution of the DMD panel (standard: 128x32).

---

## MPV Screen Configuration ([ScreenMPV])

- **ScreenNumber**: Index of the secondary monitor (0=Primary, 1=Second, etc.). Set to `false` to disable.
- **MarqueeWidth / MarqueeHeight**: Target resolution for the marquee display area.

---

## RetroAchievements Integration

### Standard Overlays
| ID | Description (EN) | Description (FR) |
| :--- | :--- | :--- |
| `count` | Achievement progress (e.g. 5/35). | Progression des succès (ex: 5/35). |
| `score` | Cumulative player score for the current game. | Score cumulé du joueur pour le jeu actuel. |
| `badges` | The scrolling ribbon of achievement badges. | Le ruban défilant des badges de succès. |
| `challenge` | Real-time indicator for active Hardcore challenges. | Indicateur en temps réel pour les défis Hardcore actifs. |
| `items` | Dynamic Rich Presence statistics. | Statistiques Rich Presence dynamiques. |

### Dynamic Notifications
| ID | Description (EN) | Description (FR) |
| :--- | :--- | :--- |
| `unlock` | Animation triggered during a new achievement unlock. | Animation déclenchée lors d'un nouveau succès débloqué. |

### Layout Customization (rp_*)
| Item ID | Description (EN) | Description (FR) |
| :--- | :--- | :--- |
| `rp_score` | In-game score reported by Rich Presence. | Score en jeu rapporté par le Rich Presence. |
| `rp_lives` | Remaining lives or health indicator. | Indicateur de vies restantes ou de santé. |
| `rp_narration` | Scrolling status text or narrative messages. | Texte de statut ou messages narratifs. |
| `rp_stat` | Generic game statistics (e.g. Level, Stage). | Statistiques de jeu génériques. |
| `rp_weapon` | Currently equipped weapon or special item. | Arme ou objet spécial actuellement équipé. |

### RetroAchievements Configuration
- **API Key**: Found in your RetroAchievements account settings.
- **Display Target**: `mpv`, `dmd`, or `both`.
- **Overlay Types**: List of overlays to display (e.g. `score,badges`).
- **Customization**:
  - **Styling**: Use the **Overlay Designer**.
  - **Narration**: Supports automatic scrolling.
  - **Fonts**: Drop `.ttf` files in `medias/retroachievements/fonts/`.
- **Supported Emulators**: RetroArch (all cores), PCSX2, DuckStation, Dolphin, PPSSPP.

---

## Pinball Support ([Pinball])

Specific behavior for pinball systems (stopping internal DMD or MPV to let external apps manage the marquee).

Example command:
```bash
pinballfx3=dmdext.exe mirror --source=pinballfx3 -d {DmdModel} --quit-when-done
```

---
© 2026 RetroBat Team. Built for RetroBat community.
