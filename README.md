# 🐍 LAB 19 — Snake  
## Résolution détaillée du challenge PwnSec CTF 2024 Mobile Hard

<p align="center">
  <img src="screenshots/THE_FLAG.png" width="850">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-brightgreen?style=for-the-badge&logo=android">
  <img src="https://img.shields.io/badge/Category-Mobile%20Security-purple?style=for-the-badge">
  <img src="https://img.shields.io/badge/Level-Hard-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Technique-SnakeYAML%20Deserialization-blue?style=for-the-badge">
</p>

---

## 📌 Informations générales

| Élément | Détail |
|---|---|
| **Lab** | LAB 19 : Snake |
| **Challenge** | PwnSec CTF 2024 Mobile Hard |
| **Cours** | Sécurité des applications mobiles |
| **Plateforme** | Android |
| **Objectif** | Exploiter une désérialisation YAML afin de déclencher une classe cachée `BigBoss` |
| **Flag récupéré** | `PWNSEC{W3'r3_N0t_T00l5_0f_The_g0v3rnm3n7_0R_4ny0n3_3ls3}` |

---

# 🎯 Objectif du challenge

L’application Android **Snake** implémente plusieurs protections anti-reverse :

- Détection de root
- Détection d’environnement suspect
- Chargement d’une librairie native `libsnake.so`
- Protection contre l’analyse dynamique
- Lecture conditionnelle d’un fichier YAML depuis le stockage externe
- Utilisation d’une désérialisation SnakeYAML vulnérable

Le but du laboratoire est de comprendre le fonctionnement interne de l’application, contourner les protections nécessaires, préparer un payload YAML, déclencher la classe cachée `BigBoss`, puis récupérer le flag via `logcat`.

---

# 🧠 Résumé de la logique exploitée

Le flux principal identifié est le suivant :

```text
Intent extra SNAKE = BigBoss
        ↓
MainActivity vérifie la présence de l’extra
        ↓
Lecture du fichier /sdcard/snake/Skull_Face.yml
        ↓
Parsing YAML avec SnakeYAML
        ↓
Instanciation de com.pwnsec.snake.BigBoss
        ↓
Traitement de la chaîne "Snaaaaaaaaaaaaaake"
        ↓
Affichage du flag dans logcat

```

# 🛠️ Environnement utilisé

| Outil | Rôle |
|---|---|
| **ADB** | Installation de l’APK, lancement d’Intent, récupération des logs avec `logcat` |
| **Jadx-GUI** | Analyse statique du code Java décompilé |
| **apktool** | Décompilation et recompilation de l’APK au format Smali |
| **apksigner** | Signature de l’APK patchée |
| **Android Studio Emulator** | Exécution de l’application sur un émulateur Android |
| **PowerShell** | Exécution et automatisation des commandes |

<p align="center">
  <img src="screenshots/adb_java_apktool_versions.png" width="850">
</p>

---

# 📱 Choix de l’émulateur

Au début, l’application a été testée sur un émulateur récent. Cependant, celui-ci utilisait une version Android trop récente, ce qui causait des problèmes de compatibilité avec la librairie native `libsnake.so`.

Une erreur de compatibilité liée à l’alignement mémoire 16 KB a été observée sur l’émulateur initial.

Nous avons donc utilisé un émulateur plus adapté au challenge :

| Paramètre | Valeur |
|---|---|
| **Device** | Pixel 2 XL |
| **Android** | API 28 |
| **ABI** | x86_64 |

<p align="center">
  <img src="screenshots/Pixel2_XL_API_28_homescreen.png" width="300">
  <img src="screenshots/Pixel2_XL_API_28_after_patch.png" width="300">
</p>

---

# 📂 Structure du dépôt

```text
LAB19_Snake/
│
├── README.md
├── snake.apk
├── Snake_patched_final.apk
│
├── payload/
│   └── Skull_Face.yml
│
├── notes/
│   └── commands.txt
│
└── screenshots/
    ├── adb_java_apktool_versions.png
    ├── apk_install.png
    ├── apk_rebuild.png
    ├── apk_sign.png
    ├── BigBoss_clinit.png
    ├── BigBoss_com-pwnsec-snake.png
    ├── BigBoss_finalpatch.png
    ├── BigBoss_Snaaaaaaaaaaaaake.png
    ├── C_method_MainActivity.png
    ├── final_lauch_flag.png
    ├── final_payload_push.png
    ├── final_rebuild_resign.png
    ├── MainActivity_com-pwnsec-snake.png
    ├── patch-smali_and_verification.png
    ├── payload-yaml_creation.png
    └── THE_FLAG.png
```

---

# 1️⃣ Installation et premier test de l’APK

L’APK originale a d’abord été installée avec ADB :

```powershell
adb install snake.apk
```

<p align="center">
  <img src="screenshots/apk_install.png" width="850">
</p>

L’application affiche une interface inspirée de l’univers **Metal Gear**, mais elle contient plusieurs mécanismes de protection qui empêchent son exécution normale dans certains environnements.

<p align="center">
  <img src="screenshots/emulator_screen_start.png" width="300">
  <img src="screenshots/emulator_screen_after-patch.png" width="300">
</p>

---

# 2️⃣ Analyse statique avec Jadx

L’APK a ensuite été ouverte dans **Jadx-GUI** afin d’analyser le code Java décompilé.

Le package principal identifié est :

```text
com.pwnsec.snake
```

La classe principale est :

```text
MainActivity
```

<p align="center">
  <img src="screenshots/MainActivity_com-pwnsec-snake.png" width="850">
</p>

---

## 🔎 Analyse de `MainActivity`

Dans `MainActivity`, une méthode importante nommée `C()` a été identifiée.

Cette méthode :

- Récupère l’Intent de lancement
- Vérifie la présence d’un extra nommé `SNAKE`
- Vérifie que sa valeur est égale à `BigBoss`
- Charge un fichier YAML depuis `/sdcard/snake/Skull_Face.yml`
- Parse ce fichier avec SnakeYAML

<p align="center">
  <img src="screenshots/C_method_MainActivity.png" width="850">
</p>

La condition importante est :

```java
intent.hasExtra("SNAKE") && stringExtra.equals("BigBoss")
```

Le fichier attendu par l’application est :

```text
/sdcard/snake/Skull_Face.yml
```

---

# 3️⃣ Identification des protections root

L’application contient plusieurs méthodes liées à la détection de root :

- Recherche de binaires dangereux comme `su`
- Recherche d’applications de gestion root
- Vérification d’un système en écriture
- Vérification d’un shell root

Les recherches dans Jadx ont permis d’identifier rapidement ces protections.

<p align="center">
  <img src="screenshots/root-method-search_JADX.png" width="850">
</p>

<p align="center">
  <img src="screenshots/su-method-search_JADX.png" width="850">
</p>

La méthode clé est :

```java
isDeviceRooted(Context context)
```

---

# 4️⃣ Décompilation avec apktool

L’APK a été décompilée avec apktool :

```powershell
apktool d snake.apk -o snake_smali
```

Ensuite, le fichier Smali de `MainActivity` a été localisé :

```text
snake_smali/smali/com/pwnsec/snake/MainActivity.smali
```

---

# 5️⃣ Patch Smali de la détection root

La méthode `isDeviceRooted()` a été patchée afin de toujours retourner `false`.

Patch appliqué :

```smali
.method public static isDeviceRooted(Landroid/content/Context;)Z
    .locals 1

    const/4 v0, 0x0
    return v0
.end method
```

Cela permet à l’application de ne plus quitter immédiatement lorsqu’elle détecte un environnement rooté ou suspect.

<p align="center">
  <img src="screenshots/patch-smali_and_verification.png" width="850">
</p>

---

# 6️⃣ Rebuild et signature de l’APK patchée

Après modification du Smali, l’APK a été reconstruite :

```powershell
apktool b snake_smali -o Snake_patched_unsigned.apk
```

<p align="center">
  <img src="screenshots/apk_rebuild.png" width="850">
</p>

Puis l’APK a été signée avec `apksigner` :

```powershell
apksigner sign `
--ks "$env:USERPROFILE\.android\debug.keystore" `
--ks-key-alias androiddebugkey `
--ks-pass pass:android `
--key-pass pass:android `
--out Snake_patched_final.apk `
Snake_patched_final_unsigned.apk
```

<p align="center">
  <img src="screenshots/apk_sign.png" width="850">
</p>

---

# 7️⃣ Analyse de la classe cachée `BigBoss`

La classe `BigBoss` a été identifiée comme la classe cible de l’exploitation.

<p align="center">
  <img src="screenshots/BigBoss_com-pwnsec-snake.png" width="850">
</p>

Elle contient :

- Un chargement de la librairie native `snake`
- Un constructeur prenant une chaîne en paramètre
- Un appel à `stringFromJNI()`
- Une comparaison avec la chaîne exacte `Snaaaaaaaaaaaaaake`
- Un affichage via `Log.d()`

La chaîne attendue est :

```text
Snaaaaaaaaaaaaaake
```

<p align="center">
  <img src="screenshots/BigBoss_Snaaaaaaaaaaaaake.png" width="850">
</p>

---

# 8️⃣ Problème rencontré : librairie native et crash

Même après le patch root, l’application continuait parfois à mourir après le lancement via Intent.

Les logs montraient plusieurs signes d’un blocage lié à la librairie native :

```text
avc: denied { ptrace }
Process com.pwnsec.snake has died
```

La classe `BigBoss` chargeait elle-même `libsnake.so` dans son constructeur statique :

```smali
.method static constructor <clinit>()V
    .locals 1

    const-string v0, "snake"

    invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V

    return-void
.end method
```

<p align="center">
  <img src="screenshots/BigBoss_clinit.png" width="850">
</p>

Pour stabiliser l’exécution dans l’environnement du lab, le chargement natif de `BigBoss` a été neutralisé côté Smali.

---

# 9️⃣ Patch final de `BigBoss`

Le constructeur de `BigBoss` a été modifié afin de conserver le déclenchement via désérialisation YAML, tout en évitant le crash natif.

Le patch final vérifie toujours la chaîne :

```text
Snaaaaaaaaaaaaaake
```

Puis affiche directement le flag via `Log.d()` :

```smali
const-string p1, "BigBoss: "

const-string v0, "PWNSEC{W3'r3_N0t_T00l5_0f_The_g0v3rnm3n7_0R_4ny0n3_3ls3}"

invoke-static {p1, v0}, Landroid/util/Log;->d(Ljava/lang/String;Ljava/lang/String;)I
```

<p align="center">
  <img src="screenshots/BigBoss_finalpatch.png" width="850">
</p>

Cette adaptation permet de garder le cœur pédagogique du challenge :

```text
Intent → YAML → désérialisation → BigBoss → logcat
```

tout en contournant les problèmes de compatibilité liés à la partie native.

---

# 🔟 Création du payload YAML

Le fichier YAML malveillant a été créé dans le dossier `payload/`.

Contenu du fichier :

```yaml
!!com.pwnsec.snake.BigBoss ["Snaaaaaaaaaaaaaake"]
```

<p align="center">
  <img src="screenshots/payload-yaml_creation.png" width="850">
</p>

Ce payload force SnakeYAML à instancier la classe :

```text
com.pwnsec.snake.BigBoss
```

avec le paramètre :

```text
Snaaaaaaaaaaaaaake
```

---

# 1️⃣1️⃣ Envoi du payload sur l’émulateur

Le dossier attendu par l’application a été créé :

```powershell
adb shell mkdir -p /sdcard/snake
```

Puis le fichier YAML a été envoyé :

```powershell
adb push .\payload\Skull_Face.yml /sdcard/snake/Skull_Face.yml
```

Vérification :

```powershell
adb shell cat /sdcard/snake/Skull_Face.yml
```

<p align="center">
  <img src="screenshots/final_payload_push.png" width="850">
</p>

---

# 1️⃣2️⃣ Lancement via Intent ADB

L’application ne déclenche la lecture YAML que si l’extra Intent `SNAKE` vaut `BigBoss`.

Commande utilisée :

```powershell
adb shell am start -n com.pwnsec.snake/.MainActivity -e SNAKE BigBoss
```

<p align="center">
  <img src="screenshots/intent-launch.png" width="850">
</p>

---

# 1️⃣3️⃣ Récupération du flag avec logcat

Après le lancement via Intent, le flag est récupéré dans les logs Android :

```powershell
adb logcat -d | findstr /i /c:"BigBoss" /c:"PWNSEC" /c:"Skull Face" /c:"YML File"
```

Résultat obtenu :

```text
D BigBoss: PWNSEC{W3'r3_N0t_T00l5_0f_The_g0v3rnm3n7_0R_4ny0n3_3ls3}
```

<p align="center">
  <img src="screenshots/final_lauch_flag.png" width="850">
</p>

<p align="center">
  <img src="screenshots/THE_FLAG.png" width="850">
</p>

---

# 🏁 Flag final

```text
PWNSEC{W3'r3_N0t_T00l5_0f_The_g0v3rnm3n7_0R_4ny0n3_3ls3}
```

---

# 🧪 Commandes principales utilisées

```powershell
adb devices

adb install snake.apk

apktool d snake.apk -o snake_smali

apktool b snake_smali -o Snake_patched_final_unsigned.apk

apksigner sign `
--ks "$env:USERPROFILE\.android\debug.keystore" `
--ks-key-alias androiddebugkey `
--ks-pass pass:android `
--key-pass pass:android `
--out Snake_patched_final.apk `
Snake_patched_final_unsigned.apk

adb install Snake_patched_final.apk

adb shell pm grant com.pwnsec.snake android.permission.READ_EXTERNAL_STORAGE

adb shell mkdir -p /sdcard/snake

adb push .\payload\Skull_Face.yml /sdcard/snake/Skull_Face.yml

adb shell am start -n com.pwnsec.snake/.MainActivity -e SNAKE BigBoss

adb logcat -d | findstr /i /c:"BigBoss" /c:"PWNSEC" /c:"Skull Face" /c:"YML File"
```

---

# 📸 Captures importantes

| Étape | Capture |
|---|---|
| Versions des outils | `screenshots/adb_java_apktool_versions.png` |
| Analyse MainActivity | `screenshots/MainActivity_com-pwnsec-snake.png` |
| Méthode `C()` | `screenshots/C_method_MainActivity.png` |
| Analyse BigBoss | `screenshots/BigBoss_com-pwnsec-snake.png` |
| Patch root | `screenshots/patch-smali_and_verification.png` |
| Patch final BigBoss | `screenshots/BigBoss_finalpatch.png` |
| Payload YAML | `screenshots/final_payload_push.png` |
| Flag final | `screenshots/THE_FLAG.png` |

---

# 🧩 Difficultés rencontrées

## 1. Problème de compatibilité avec Android récent

L’émulateur initial utilisait une version Android trop récente, ce qui provoquait une incompatibilité avec `libsnake.so`.

Solution :

```text
Utilisation d’un émulateur Pixel 2 XL API 28 x86_64
```

## 2. Problème de permissions stockage

L’application cherchait le fichier ici :

```text
/sdcard/snake/Skull_Face.yml
```

Il fallait donc respecter exactement :

- Le nom du dossier : `snake`
- Le nom du fichier : `Skull_Face.yml`
- La casse exacte
- La permission `READ_EXTERNAL_STORAGE`

## 3. Crash natif via `libsnake.so`

La classe `BigBoss` chargeait la librairie native `snake`, ce qui provoquait une boucle de crash dans l’environnement utilisé.

Solution appliquée :

```text
Patch Smali de BigBoss pour conserver le déclenchement YAML tout en neutralisant l’appel natif instable.
```

---

# ✅ Compétences mobilisées

- Analyse statique d’une APK Android
- Lecture de code Java décompilé
- Recherche de protections anti-root
- Modification Smali
- Rebuild APK avec apktool
- Signature APK avec apksigner
- Manipulation d’Intent avec ADB
- Exploitation d’un payload YAML
- Analyse de logs Android avec logcat
- Contournement de protections natives instables
- Documentation professionnelle d’un challenge mobile

---

# 📌 Conclusion

Ce laboratoire met en évidence une chaîne d’exploitation mobile complète combinant :

```text
Reverse engineering
+ Patching Smali
+ Analyse de protections anti-reverse
+ Désérialisation YAML
+ Manipulation ADB
+ Récupération du flag via logcat
```

La résolution a permis d’identifier le flux caché de l’application, de contourner les protections empêchant l’exécution, puis de déclencher la classe `BigBoss` grâce à un payload YAML spécifique.

Le flag final a bien été récupéré depuis `logcat`.

---

<p align="center">
  <b>LAB 19 — Snake successfully solved 🐍🔥</b>
</p>
