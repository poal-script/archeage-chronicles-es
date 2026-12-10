<p align="center"><img src="icono.png" width="160" alt="poal-script"></p>

# ArcheAge Chronicles — Fan translations / Traducciones / Traductions

**🇪🇸 [Español](#español) · 🇫🇷 [Français](#français) · 🇬🇧 [English](#english)**

**[⬇ Download / Descargar / Télécharger](https://github.com/poal-script/archeage-chronicles-es/releases/latest)** → `AAC-Traducciones.exe`

One installer, one language selector with flags. Open it, pick your language and the whole installer switches to it.

| Language | Status |
|---|---|
| 🇪🇸 Español | ✅ Available (54,000+ texts) |
| 🇫🇷 Français | ✅ Available |

---

## English

Unofficial fan translations of **ArcheAge Chronicles**: interface, quests, dialogues, items, skills and descriptions. Voices are unchanged.

1. Download `AAC-Traducciones.exe` from the [latest release](https://github.com/poal-script/archeage-chronicles-es/releases/latest).
2. Close the game and its launcher.
3. Run the installer (it asks for administrator rights because it writes to the Steam game folder), **choose your language** and press **Install / Update**.
4. Start the game from Steam. If it is still in English: Steam → ArcheAge Chronicles → Properties → Launch options → `-culture=es-ES` (use `fr-FR` for French).

To go back to English press **Back to English**. Translation files stay installed so you can switch again at any time.

## Español

Traducción de fans de **ArcheAge Chronicles**: interfaz, misiones, diálogos, objetos, habilidades y descripciones. Las voces no cambian.

1. Descarga `AAC-Traducciones.exe` desde la [última release](https://github.com/poal-script/archeage-chronicles-es/releases/latest).
2. Cierra el juego y su lanzador.
3. Ejecuta el instalador (pide permisos de administrador porque escribe en la carpeta del juego de Steam), **elige tu idioma** y pulsa **Instalar / Actualizar**.
4. Abre el juego desde Steam. Si siguiera en inglés: Steam → ArcheAge Chronicles → Propiedades → Opciones de lanzamiento → `-culture=es-ES`.

Para volver al inglés pulsa **Volver al inglés**. Cuando el juego reciba un parche, abre el instalador y pulsa **Buscar actualización**.

## Français

Traductions de fans d'**ArcheAge Chronicles** : interface, quêtes, dialogues, objets, compétences et descriptions. Les voix ne changent pas.

1. Téléchargez `AAC-Traducciones.exe` depuis la [dernière release](https://github.com/poal-script/archeage-chronicles-es/releases/latest).
2. Fermez le jeu et son lanceur.
3. Lancez l'installateur (il demande les droits d'administrateur car il écrit dans le dossier Steam du jeu), **choisissez votre langue** et cliquez sur **Installer / Mettre à jour**.
4. Lancez le jeu depuis Steam. S'il reste en anglais : Steam → ArcheAge Chronicles → Propriétés → Options de lancement → `-culture=fr-FR`.

La traduction française est **disponible**. Pour revenir à l'anglais, cliquez sur **Revenir à l'anglais**.

## What the installer does / Qué hace / Ce que fait l'installateur

- Copies `String.locres` to `X5\Content\Localization\String\<culture>\` inside the game folder (`es-ES`, `fr-FR`).
- Sets `Culture=<culture>` in `%LOCALAPPDATA%\X5\Saved\Config\Windows\GameUserSettings.ini` (keeps a copy first: `GameUserSettings.ini.antes-de-traduccion`).
- **Does not modify** the `.pak` files or the game executable.
- Checks the integrity (SHA-256) of everything it installs or downloads.
- Checks this repository for newer translations (`languages.json` in the latest release).

Source: [`Instalador.cs`](Instalador.cs).

## Translation notes / Notas

- **Traits** and **Raid** stay in English on purpose (all languages).
- Found an error? Open an [issue](https://github.com/poal-script/archeage-chronicles-es/issues) with a screenshot and where it appears.

## Support / Apoya / Soutenez

Free, and always will be. If it helps you and you want to keep it up to date with every patch:

**[☕ Ko-fi: poalscript](https://ko-fi.com/poalscript)**

## Disclaimer

Fan project, unofficial. Not affiliated with XLGAMES or Kakao Games. ArcheAge Chronicles and its contents belong to their respective owners. Use at your own risk.

Contact: poal.script@proton.me
