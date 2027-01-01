# TinyLab – extension mBlock FR/EN

Fichier : **`TinyLab_Mblock_Extention_FR-EN.mext`** (extension mBlock TinyLab, identifiant `tinylab_v01`, version 0.0.4), avec traductions françaises et anglaises complètes.

## Correctif (v2) : erreur de compilation `b64.h` dans mBlock

Dans l'extension d'origine, la bibliothèque `HttpClient` est embarquée **sans** ses fichiers d'en-tête (`HttpClient.h`, `b64.h`). Au moment de téléverser un programme, mBlock compile toutes les bibliothèques de l'extension et s'arrête sur :

`HttpClient.cpp: fatal error: b64.h: No such file or directory`

Ce n'est pas lié à un bloc : aucun bloc TinyLab n'utilise `HttpClient`. La version v2 retire donc cette bibliothèque incomplète. Les 4 autres bibliothèques (LiquidTWI2, LedControl, RotaryEncoder, extEEPROM) sont conservées et compilent pour Arduino Leonardo.

**Si vous aviez déjà la version précédente** : remplacez le fichier `.mext` par celui-ci (même identifiant `tinylab_v01`).

## Ce qui a été modifié par rapport à l'extension d'origine

- **Français** : libellés FR ajoutés pour tous les blocs TinyLab (LCD, 7 segments, LED, RGB, relais, servo, EEPROM, Wi-Fi, capteurs, buzzer, boutons, etc.) et pour les menus.
- **Anglais** : 49 libellés TinyLab manquants ajoutés, avec la convention de l'original (minuscules, placeholders `[arg]`, « LCD », « 7-Segment »). Menus relais `Aç / Kapat` traduits en `on / off`.
- **3 blocs 7 segments (variante)** : déplacés dans la catégorie Display (ils étaient rattachés à une catégorie absente, donc invisibles). Libellés FR et EN « (variante) ».
- Le code Arduino généré par les blocs n'a pas été modifié (hormis le rattachement de catégorie des 3 blocs ci-dessus). La bibliothèque `HttpClient` incomplète et inutilisée a été retirée (voir Correctif).

## Installation

1. Utiliser **mBlock 5 sur PC** (la version web ne permet pas d'importer un fichier `.mext` local).
2. Si l'extension TinyLab officielle est déjà installée, la retirer d'abord : les deux fichiers ont le même identifiant `tinylab_v01`.
3. Glisser-déposer `TinyLab_Mblock_Extention_FR-EN.mext` dans mBlock (onglet extensions).
4. Choisir la langue de mBlock (Français ou English) pour afficher les libellés correspondants.

Vérification d'intégrité : voir `SHA256SUMS`.

## Origine et licence

- Extension d'origine : TinyLab mBlock extension, dépôt `Robotistan-Workspace/tinylab-mblock-extension-documentation` (fichier `release/TinyLab_Mblock_Extention.mext`). Ce dépôt ne contient pas de fichier de licence.
- Les modifications (traductions et rattachement de catégorie) sont publiées à titre de traduction. Les droits sur le code d'origine restent à leurs auteurs. Si un auteur demande le retrait, le dépôt sera retiré.

## Statut des tests

- Fichier vérifié : archive ZIP valide (93 entrées), fichiers JavaScript valides, placeholders des libellés conformes aux arguments des blocs.
- Blocs 7 segments : code Arduino généré compilé avec `arduino-cli` pour Arduino Leonardo (avec un stub de la macro `_delay` du runtime mBlock).
- **Non testé encore dans mBlock PC** : retours d'essai bienvenus en issue.

---

# TinyLab – mBlock extension FR/EN (English)

File: **`TinyLab_Mblock_Extention_FR-EN.mext`** (TinyLab mBlock extension, identifier `tinylab_v01`, version 0.0.4), with complete French and English labels.

## Fix (v2): `b64.h` compilation error in mBlock

In the original extension, the `HttpClient` library is bundled **without** its header files (`HttpClient.h`, `b64.h`). When uploading a program, mBlock compiles every bundled library and stops with:

`HttpClient.cpp: fatal error: b64.h: No such file or directory`

This is not tied to any block: no TinyLab block uses `HttpClient`. Version v2 therefore removes that incomplete library. The 4 other bundled libraries (LiquidTWI2, LedControl, RotaryEncoder, extEEPROM) are kept and compile for Arduino Leonardo.

**If you already have the previous version**: replace the `.mext` file with this one (same identifier `tinylab_v01`).

## Changes from the original extension

- **French**: FR labels added for all TinyLab blocks (LCD, 7-segment, LED, RGB, relay, servo, EEPROM, Wi-Fi, sensors, buzzer, buttons, etc.) and menus.
- **English**: 49 missing TinyLab EN labels added, following the original convention (lowercase imperative, `[arg]` placeholders, "LCD", "7-Segment"). Relay menus `Aç / Kapat` translated to `on / off`.
- **3 "(variant)" 7-segment blocks**: moved to the Display category (they were attached to a missing category and therefore hidden). FR and EN labels marked "(variant)".
- The generated Arduino code was not changed, apart from the category attachment of those 3 blocks. The incomplete, unused `HttpClient` library was removed (see Fix).

## Installation

1. Use **mBlock 5 on PC** (the web version cannot import a local `.mext` file).
2. If the official TinyLab extension is already installed, remove it first: both files share the identifier `tinylab_v01`.
3. Drag and drop `TinyLab_Mblock_Extention_FR-EN.mext` into mBlock (extensions tab).
4. Pick the mBlock language (Français or English) to see the matching labels.

Integrity check: see `SHA256SUMS`.

## Origin and licence

- Original extension: TinyLab mBlock extension, repository `Robotistan-Workspace/tinylab-mblock-extension-documentation` (file `release/TinyLab_Mblock_Extention.mext`). That repository has no licence file.
- The changes (translations and category attachment) are published as translations. Rights in the original code remain with its authors. If an author asks for removal, this repository will be taken down.

## Test status

- File checked: valid ZIP archive (93 entries), valid JavaScript files, label placeholders match block arguments.
- 7-segment blocks: generated Arduino code compiled with `arduino-cli` for Arduino Leonardo (with a stub for the mBlock runtime `_delay` macro).
- **Not yet tested in mBlock PC**: test feedback welcome as an issue.
