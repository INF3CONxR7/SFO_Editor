<p align="center">
  <img src="https://zupimages.net/up/26/48/atwv.png" alt="Logo de SFO Editor" width="128">
</p>

<h1 align="center">SFO Editor</h1>

<p align="center">
  Éditez les fichiers <b>PARAM.SFO</b> de vos jeux, sauvegardes et applications PS3, PSP, PS Vita et PS4 :<br>
  titre, identifiants, versions, drapeaux… avec l’aperçu de l’icône et l’écoute du son de lancement.
</p>

<p align="center">
  <a href="https://github.com/INF3CONxR7/SFO_Editor/releases/latest"><img src="https://img.shields.io/github/v/release/INF3CONxR7/SFO_Editor?label=t%C3%A9l%C3%A9charger&color=F76570" alt="Télécharger"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows 10 et 11">
  <a href="https://discord.gg/TbFYvqsh5z"><img src="https://img.shields.io/badge/Discord-rejoindre-5865F2?logo=discord&logoColor=white" alt="Serveur Discord"></a>
</p>

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Menus et raccourcis](#menus-et-raccourcis)
- [Mises à jour et Discord](#mises-à-jour-et-discord)
- [En cas de problème](#en-cas-de-problème)
- [Désinstaller](#désinstaller)
- [Crédits et licences](#crédits-et-licences)
- [Support](#support)
- [English](#english)

## Fonctionnalités

- **Édition des PARAM.SFO** (format PSF) de la **PS3**, de la **PSP**, de la **PS Vita** et de la **PS4** : jeux,
  sauvegardes, applications… Le système et le type de contenu sont reconnus et affichés à côté du nom du fichier
  (« Jeu PS3 », « Sauvegarde PS3 », « Jeu PSP », « Application PS4 »…).
- **Onglets** : plusieurs PARAM.SFO ouverts à la fois, un point ambre sur ceux qui ont des modifications non
  enregistrées, fichiers récents, glisser-déposer sur la fenêtre. Un fichier déjà ouvert, même par un autre chemin
  (lien, jonction), revient à son onglet.
- **Tableau des paramètres** : clé, valeur, type (`utf8`, `utf8-S`, `int32`) et taille (octets utilisés / capacité) ;
  tri par nom, ordre du fichier, type ou taille ; **filtre instantané Ctrl+K** sur la clé, la valeur et la
  description.
- **Inspecteur** : description de chaque paramètre connu, **compteur d’octets** en direct (« 41 / 128 octets ») qui
  empêche de dépasser la capacité du champ, **valeur d’origine** toujours visible et rétablie d’un clic, saisie
  numérique contrôlée pour les `int32`.
- **Choix et drapeaux connus** : valeurs proposées pour `CATEGORY`, `BOOTABLE`, `PARENTAL_LEVEL`…, cases à cocher pour
  les drapeaux de `RESOLUTION` et `SOUND_FORMAT` (`ATTRIBUTE` et les autres champs de bits sont montrés en
  hexadécimal), et valeurs expliquées en clair (« HG · Jeu sur disque dur »).
- **Symboles spéciaux de la PS3** : sélecteur des 94 symboles que la console dessine elle-même dans un titre ou une
  description (touches de la manette, trophées, icônes du système, pictogrammes : cœurs, notes, météo…, certains
  animés), avec recherche, catégories et symboles récents ; 3 octets chacun. Les emoji ordinaires (😀, 🎮…), eux,
  n’existent pas dans ses polices : la console ne les afficherait pas.
- **Aperçu du jeu** : l’`ICON0.PNG` du dossier, le titre en cours de modification, l’identifiant et la version.
- **Lecteur audio** : écoute du `SND0.AT3` du dossier, en **ATRAC3** comme en **ATRAC3plus** (les sons officiels des
  jeux), avec sa forme d’onde.
- **Ajout et suppression de paramètres**, informations détaillées du fichier (tables, version PSF, système détecté),
  rechargement depuis le disque.
- **Enregistrement sûr** : le fichier est écrit d’un bloc (jamais à moitié) ; quand seules des valeurs changent, le
  reste du fichier est conservé octet pour octet ; un fichier modifié sur le disque depuis sa lecture n’est jamais
  écrasé sans votre accord ; la copie d’origine (`PARAM.SFO.bak`) est faite au premier enregistrement, puis jamais
  remplacée (option des préférences, active par défaut).
- **Thèmes sombre, clair ou système**, et **interface en 4 langues** : français, anglais, espagnol et italien.
- **Mises à jour signées** et **activité Discord** (voir [Mises à jour et Discord](#mises-à-jour-et-discord)).

## Installation

1. Ouvrez la [dernière version](https://github.com/INF3CONxR7/SFO_Editor/releases/latest) et téléchargez
   **`SFOEditor-win-x64.zip`**. Le fichier `.zip.sig` sert au programme de mise à jour, et
   `SFO_Editor.Atrac3Plus-source.zip` contient les sources du décodeur ATRAC3plus (licence LGPL) : inutile de les
   télécharger pour utiliser l’application.
2. Extrayez l’archive à l’endroit de votre choix, par exemple dans Documents ou sur le Bureau : vous obtenez le dossier
   **`SFOEditor-win-x64`**. Gardez-le tel quel, avec ses sous-dossiers : l’application en a besoin pour lire les sons
   et se mettre à jour.

   ```
   SFOEditor-win-x64\
   ├─ SFO Editor.exe                          l’application
   ├─ Audio\
   │  ├─ SFO Editor Decoder.exe               décodeur ATRAC3 (lecture du SND0.AT3)
   │  ├─ atrac3.acm                           codec ATRAC3 de Sony
   │  └─ SFO_Editor.Atrac3Plus.dll            décodeur ATRAC3plus
   ├─ Licenses\
   │  ├─ SFO_Editor.Atrac3Plus.LICENSE.txt    licence LGPL du décodeur ATRAC3plus
   │  ├─ Inter.LICENSE.txt                    licence de la police Inter
   │  └─ JetBrainsMono.LICENSE.txt            licence de la police JetBrains Mono
   └─ Updater\
      └─ SFO Editor Update.exe                programme de mise à jour
   ```
3. Lancez **`SFO Editor.exe`** depuis ce dossier. La langue se change dans **Affichage > Langue**, le thème dans
   **Affichage > Thème**.

Il faut un PC sous **Windows 10 ou 11 (64 bits)**. Rien d’autre à installer : le runtime .NET est inclus dans
l’exécutable.

> **Windows SmartScreen** : l’exécutable n’est pas signé Authenticode, Windows peut donc afficher « Windows a protégé
> votre ordinateur ». Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

## Utilisation

1. **Ouvrir** : **Fichier > Ouvrir un fichier…** (Ctrl+O), le bouton **+** à droite des onglets, ou glissez un
   `PARAM.SFO` sur la fenêtre. Vous pouvez aussi faire un clic droit sur un fichier `.SFO`, **Ouvrir avec**, puis
   **SFO Editor** (si aucun autre programme n’ouvre déjà les `.SFO`, un double-clic suffit).
2. **Choisir un paramètre** dans le tableau (clic, flèches, ou filtre **Ctrl+K**). L’inspecteur, à droite, en donne la
   description, la valeur, la place restante et la valeur d’origine.
3. **Modifier** la valeur dans le champ **Valeur** (Entrée ou double-clic pour y aller). Le bouton à droite du champ
   ouvre le sélecteur d’emoji ; les paramètres à choix ou à drapeaux affichent leurs options sous la valeur
   d’origine. Un point
   ambre marque chaque valeur modifiée ; le bouton de rétablissement, à côté de la valeur d’origine, l’annule.
4. **Enregistrer** : Ctrl+S, ou **Fichier > Enregistrer**. **Enregistrer sous…** (Ctrl+Maj+S) écrit une copie ailleurs,
   **Tout enregistrer** (Ctrl+Alt+S) enregistre tous les onglets.

L’aperçu montre l’`ICON0.PNG` et le lecteur lit le `SND0.AT3` **du même dossier** que le PARAM.SFO, comme sur la
console (par exemple `PS3_GAME/` d’un jeu sur disque, ou `/dev_hdd0/game/<identifiant>/` d’un jeu installé). Le bouton
**ⓘ** de la barre de titre (Ctrl+I) détaille le fichier : chemin, taille, version PSF, entrées, tables des clés et des
données, système détecté, date de modification.

Quand un fichier ouvert change sur le disque (modifié par un autre programme), SFO Editor le relit de lui-même s’il
n’a pas de modification en cours ; sinon il demande : **Garder mes modifications** ou **Recharger**. Un fichier
supprimé, déplacé ou dont le disque est débranché est signalé (voir [En cas de problème](#en-cas-de-problème)).

> Chaque champ d’un PARAM.SFO a une **capacité fixe**, en octets : l’éditeur refuse ce qui ne tient pas. Les lettres
> accentuées comptent pour 2 octets, les symboles spéciaux de la PS3 pour 3 (le sélecteur affiche le coût
> de chacun). Gardez une copie de vos fichiers d’origine : c’est le rôle de `PARAM.SFO.bak`, la copie du
> fichier tel qu’il était avant son premier enregistrement par SFO Editor, écrite à côté de lui (à côté du fichier
> visé pour un lien symbolique) et jamais remplacée ensuite : supprimez-la pour en refaire une. **Enregistrer sous…**
> vers un fichier existant en garde aussi une copie s’il n’en a pas. Option des préférences, active par défaut.

## Menus et raccourcis

| Menu | Contenu |
|---|---|
| **Fichier** | Ouvrir un fichier… · Fichiers récents · Enregistrer · Enregistrer sous… · Tout enregistrer · Fermer l’onglet · Fermer les autres onglets · Fermer tous les onglets · Quitter |
| **Affichage** | Aperçu du jeu · Lecteur audio · Trier par (nom, ordre du fichier, type, taille) · Rechercher · Thème (sombre, clair, système) · Langue · Préférences… |
| **Aide** | GitHub · Discord · Vérifier les mises à jour · Notes de version · À propos de SFO Editor |
| **⋯** (barre de titre, Ctrl+Maj+P) | Ajouter un paramètre… · Supprimer le paramètre · Rétablir toutes les valeurs · Afficher dans l’Explorateur · Copier le chemin · Recharger depuis le disque · Informations du fichier · Activité Discord |
| **ⓘ** (barre de titre, Ctrl+I) | Informations du fichier · Afficher dans l’Explorateur · Copier le chemin |

Un clic droit sur une ligne du tableau (ou la touche Menu, ou Maj+F10) propose : copier la clé, copier la valeur,
rétablir la valeur d’origine, ajouter un paramètre…, supprimer le paramètre. Un clic droit sur un onglet propose :
fermer l’onglet, fermer les autres onglets, afficher dans l’Explorateur, copier le chemin.

| Raccourci | Action |
|---|---|
| Ctrl+O | Ouvrir un fichier |
| Ctrl+S | Enregistrer |
| Ctrl+Maj+S | Enregistrer sous |
| Ctrl+Alt+S | Tout enregistrer |
| Ctrl+W ou Ctrl+F4, ou clic milieu sur un onglet | Fermer l’onglet |
| Ctrl+Tab / Ctrl+Maj+Tab | Onglet suivant / précédent |
| Ctrl+1 … Ctrl+8 / Ctrl+9 | Onglet de ce rang / dernier onglet |
| F5 | Recharger depuis le disque |
| Ctrl+K ou Ctrl+F | Filtrer les paramètres (Échap vide le filtre, puis rend la main au tableau) |
| ↑ ↓, Page préc. / Page suiv., Début / Fin | Se déplacer dans le tableau (une lettre saute à la clé qui commence par elle) |
| Entrée, F2 ou double-clic | Modifier la valeur du paramètre |
| Suppr | Supprimer le paramètre choisi |
| Touche Menu ou Maj+F10 | Menu de la ligne choisie |
| Ctrl+E (dans le champ Valeur) | Sélecteur d’emoji |
| Ctrl+Maj+P | Menu **⋯** de la barre de titre |
| Ctrl+I ou Alt+Entrée | Informations du fichier (**ⓘ**) |
| Alt ou F10 | Ouvrir le menu Fichier (← → passent d’un menu à l’autre, Échap les ferme) |
| Alt + initiale du menu | Ouvrir ce menu : Alt+F (Fichier), Alt+A (Affichage), Alt+I (Aide) ; les initiales suivent la langue affichée |
| Alt+F4 | Quitter |

## Mises à jour et Discord

- **Mises à jour** : au démarrage (si l’option est active dans **Affichage > Préférences…**), l’application vérifie
  sur GitHub si une nouvelle version est publiée. Si c’est le cas, une pastille ambre **« ↓ Mise à jour X.Y.Z »**
  apparaît dans la barre de titre (son info-bulle donne la nouvelle version et la version installée) : un clic,
  **Installer**, et l’application se ferme, installe la mise à jour, puis se relance. Vous pouvez aussi vérifier à
  tout moment avec **Aide > Vérifier les mises à jour** (l’info-bulle de cet élément donne la cause d’un échec), et
  lire l’historique des versions dans **Aide > Notes de version**. Chaque version est **signée** : une version dont la
  signature est absente ou invalide est refusée. Aucun droit d’administrateur n’est demandé, sauf si l’application
  est installée dans un dossier protégé comme `C:\Program Files`.
- **Activité Discord** : si Discord est ouvert sur le PC, votre profil indique que vous utilisez SFO Editor.
  L’interrupteur **Activité Discord** du menu **⋯** (ou des **Préférences**) l’affiche ou la masque. Elle n’existe que
  dans une version où l’application Discord de SFO Editor est renseignée : sinon, les **Préférences** indiquent
  « Non configurée dans cette version de SFO Editor » et l’interrupteur reste sans effet.
- **Aide > GitHub** et **Aide > Discord** ouvrent la page du projet et le serveur communautaire.

## En cas de problème

| Problème | Solution |
|---|---|
| Erreur à l’ouverture ou à l’enregistrement d’un fichier | Le message en donne la cause (fichier ouvert dans un autre programme, lecture seule, accès refusé, disque plein, fichier introuvable…), avec à part un **détail technique**. Un fichier tenu par RPCS3 ou un éditeur hexadécimal : fermez-le, puis réessayez. « Ce n’est pas un fichier SFO valide » : l’en-tête PSF manque ou les tables sont abîmées ; vérifiez qu’il s’agit bien du bon fichier, ou repartez d’une copie d’origine. |
| Carte **Fichier modifié sur le disque** en enregistrant | Le fichier a changé depuis sa lecture (un autre programme, ou le même fichier ouvert dans un autre onglet par un autre chemin). **Annuler** n’enregistre rien, **Recharger** relit le fichier (vos modifications sont abandonnées), **Écraser** enregistre vos valeurs à la place. **Tout enregistrer** et la fermeture de la fenêtre s’arrêtent sur cette carte : après **Écraser**, demandez de nouveau la fermeture. |
| Carte **Fichier supprimé ou déplacé** | Le fichier n’est plus sur le disque, ou son disque n’est plus accessible. **Garder l’onglet** : son contenu reste ouvert, Ctrl+S le recrée au même endroit et **Enregistrer sous…** le place ailleurs. **Fermer l’onglet** le ferme (avec la question habituelle s’il a des modifications). |
| Une saisie est refusée, ou le compteur passe à l’orange | La valeur dépasse la capacité du champ : raccourcissez-la (les symboles de la PS3 et les lettres accentuées comptent plusieurs octets). |
| L’icône ou le son n’apparaissent pas | `ICON0.PNG` et `SND0.AT3` doivent être dans le même dossier que le PARAM.SFO ; vérifiez aussi **Affichage > Aperçu du jeu** et **Lecteur audio**. |
| Le lecteur indique un fichier introuvable dans le dossier « Audio » | Vérifiez que les dossiers `Audio`, `Licenses` et `Updater` sont bien à côté de `SFO Editor.exe` ; sinon, retéléchargez la dernière version. |
| Le jeu ou la console refuse le fichier modifié | Remettez la copie d’origine (`PARAM.SFO.bak`, à renommer en `PARAM.SFO`) : elle a été faite au premier enregistrement par SFO Editor et n’est jamais remplacée ensuite (supprimez-la pour en refaire une). Certains contenus vérifient leurs fichiers : ne modifiez que ce que vous comprenez. |
| « Une erreur inattendue s’est produite » | L’application continue : enregistrez vos modifications, puis redémarrez-la si quelque chose ne fonctionne plus. Pour signaler le problème, joignez le **détail technique** affiché sous le message. |
| SFO Editor n’apparaît pas dans **Ouvrir avec** | Lancez l’application une fois (ou cliquez sur **Associer** dans **Affichage > Préférences…**), puis réessayez. |

Une question ? Rejoignez le [serveur Discord](https://discord.gg/TbFYvqsh5z).

## Désinstaller

Supprimez le dossier de l’application. Elle garde aussi, pour votre compte Windows :

| Emplacement | Contenu |
|---|---|
| `HKEY_CURRENT_USER\Software\SFOEditor` | Réglages : langue, thème, préférences, fichiers et symboles récents, onglets, fenêtre, activité Discord. |
| `HKEY_CURRENT_USER\Software\Classes\SFOEditor.Sfo` et `HKEY_CURRENT_USER\Software\Classes\.sfo` | Ouverture des fichiers `.sfo` par SFO Editor (**Ouvrir avec**, et double-clic si aucun autre programme ne les ouvrait). Dans `.sfo`, seule la valeur `SFOEditor.Sfo` de `OpenWithProgids` (et la valeur par défaut si elle vaut `SFOEditor.Sfo`) appartient à SFO Editor. |
| `%LocalAppData%\SFO Editor` | Journal des mises à jour (`Logs\updates.log`). |

Vous pouvez supprimer ces clés et ce dossier.

## Crédits et licences

- **SFO Editor** : Copyright © 2026 INF3C7ONxR7. Tous droits réservés.
- **Polices Inter** (© 2016 The Inter Project Authors) et **JetBrains Mono** (© 2020 The JetBrains Mono Project
  Authors) : sous licence [SIL Open Font License 1.1](https://openfontlicense.org/), embarquées dans l’application ;
  leurs licences sont livrées dans `Licenses\`.
- **Décodeur ATRAC3plus** (`Audio\SFO_Editor.Atrac3Plus.dll`) : portage du décodeur ATRAC3+ de
  [FFmpeg](https://ffmpeg.org/) (© 2010-2013 Maxim Poliakovski), sous licence GNU LGPL 2.1 ou ultérieure. La licence
  est livrée avec l’application (`Licenses\SFO_Editor.Atrac3Plus.LICENSE.txt`) et le code source de cette bibliothèque
  est joint à chaque version (`SFO_Editor.Atrac3Plus-source.zip`). Vous pouvez la remplacer par une version modifiée.
- **Codec ATRAC3** (`Audio\atrac3.acm`) : codec de Sony.
- **Format PSF (PARAM.SFO)** : d’après la documentation du [PS3 Developer wiki](https://www.psdevwiki.com/ps3/PARAM.SFO)
  (psdevwiki).

Projet non officiel, sans lien avec Sony. PlayStation, PS3, PSP, PS Vita, PS4 et ATRAC sont des marques de Sony
Interactive Entertainment et de Sony Group Corporation. Discord et GitHub sont des marques de leurs propriétaires.

## Support

- Discord : [discord.gg/TbFYvqsh5z](https://discord.gg/TbFYvqsh5z)
- GitHub : [INF3CONxR7/SFO_Editor](https://github.com/INF3CONxR7/SFO_Editor) (versions et signalement des
  problèmes)

Développé par **INF3C7ONxR7**. Copyright © 2026 INF3C7ONxR7.

---

## English

**SFO Editor** edits the **PARAM.SFO** files (PSF format) of **PS3**, **PSP**, **PS Vita** and **PS4** games, saves
and applications: title, IDs, versions, flags… with a preview of the game icon and its launch sound. The interface is
available in French, English, Spanish and Italian (**View > Language**), with dark, light or system theme.

**Requirements**: Windows 10 or 11 (64-bit) PC, nothing else to install (the .NET runtime is included).

**Features**: tabs for several files, with unsaved changes marked by an amber dot · parameter table with key, value,
type (`utf8`, `utf8-S`, `int32`) and size (used bytes / capacity), sorting and an instant **Ctrl+K** filter on key,
value and description · inspector with a description of every known parameter, a live **byte counter** that never
lets a value overflow its field, and the **original value**, restorable in one click · known choices and flags
(`CATEGORY`, `BOOTABLE`, `PARENTAL_LEVEL`, `RESOLUTION`, `SOUND_FORMAT`…) explained in plain words (`ATTRIBUTE` and
the other bit fields are shown in hexadecimal) ·
**PS3 special symbols** picker: the 94 controller buttons, trophies, system icons and pictograms that the console
draws itself (some animated); 3 bytes each (ordinary emoji are not in its fonts and would not show) · **game preview** (`ICON0.PNG`, title, ID
and version) and **audio player** for the `SND0.AT3` launch sound, ATRAC3 as well as
ATRAC3plus · add and remove parameters, detailed file information · safe saving (written in one go; when only values
change, the rest of the file is kept byte for byte; a file changed on disk since it was read is never overwritten
without asking) · signed automatic updates and Discord activity (when the release has it configured).

**Install**: download **`SFOEditor-win-x64.zip`** from the
[latest release](https://github.com/INF3CONxR7/SFO_Editor/releases/latest) (not the `.sig` file, used by the updater,
nor the ATRAC3plus decoder sources), extract it wherever you like to get the **`SFOEditor-win-x64`** folder, keep it
as is with its `Audio`, `Licenses` and `Updater` subfolders, and run **`SFO Editor.exe`**. The executable is not
Authenticode-signed, so Windows SmartScreen may show "Windows protected your PC": click **More info**, then
**Run anyway**.

**Usage**: open a `PARAM.SFO` (Ctrl+O, the **+** button, drag and drop, or right-click a `.sfo` file > **Open with** >
SFO Editor), pick a parameter, edit it in the value field of the right-hand panel, then save (Ctrl+S; Ctrl+Shift+S: save as;
Ctrl+Alt+S: save all). Ctrl+W or Ctrl+F4 closes the tab, Ctrl+Tab / Ctrl+Shift+Tab and Ctrl+1…9 switch tabs, F5
reloads from disk, Ctrl+K or Ctrl+F filters the table, Enter, F2 or double-click edits the selected value, Del deletes
the selected parameter, Ctrl+E (in the value field) opens the emoji picker, Ctrl+Shift+P opens the **⋯** menu and
Ctrl+I the file information (**ⓘ**). Right-click a table row or a tab for its menu. The icon and sound are read from
the same folder as the PARAM.SFO. Each field has a fixed capacity in bytes, which the editor never lets you exceed.
Keep a copy of your original files: by default, `PARAM.SFO.bak` keeps the file as it was before its first save by
SFO Editor, and is never replaced afterwards (delete it to make a new one). If the file changed on disk since it was
read, saving asks first (Cancel, Reload or Overwrite); if it was deleted or moved, Ctrl+S recreates it.

**Updates**: at startup (if enabled in the preferences), the app checks GitHub; when a new version is out, an amber
update pill (**↓ Update X.Y.Z**) appears in the title bar: click it, then install. You can also check at any time from
the **Help** menu, which also shows the release notes of every version. Every release is signed; unsigned or tampered
releases are refused. Discord activity can be turned on or off in the **⋯** menu of the title bar or in the
preferences; in a release without a Discord application ID, the preferences show it as not configured.

**Uninstall**: delete the app folder. Settings are in `HKEY_CURRENT_USER\Software\SFOEditor`, the `.sfo` file
association in `HKEY_CURRENT_USER\Software\Classes\SFOEditor.Sfo` and `…\.sfo` (`OpenWithProgids`), the update log in
`%LocalAppData%\SFO Editor`.

**Credits and licenses**: Inter and JetBrains Mono fonts under the SIL Open Font License 1.1 · the ATRAC3plus decoder
(`SFO_Editor.Atrac3Plus.dll`) is ported from FFmpeg’s decoder and licensed under the GNU LGPL 2.1 or later; its source
code is attached to every release · ATRAC3 codec by Sony · PSF format documentation from the
[PS3 Developer wiki](https://www.psdevwiki.com/ps3/PARAM.SFO). Unofficial project, not affiliated with Sony.

**Support**: [Discord](https://discord.gg/TbFYvqsh5z) · [GitHub](https://github.com/INF3CONxR7/SFO_Editor) ·
Copyright © 2026 **INF3C7ONxR7**.
