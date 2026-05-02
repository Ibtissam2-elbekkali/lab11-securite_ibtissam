#  Lab Frida — Root Bypass & Native Hooking

---

## 1. Installation et preuve

Vérification que la toolchain Frida est installée côté hôte Windows et qu'un émulateur est visible via ADB. Les versions CLI et Python doivent être **identiques** pour éviter les erreurs de protocole lors de l'injection.

```powershell
PS C:\Users\ibtis> frida --version
17.9.1
PS C:\Users\ibtis> python -c "import frida; print(frida.__version__)"
17.9.1
PS C:\Users\ibtis> adb devices
List of devices attached
emulator-5554    device
```

>  `frida` CLI et module Python alignés sur **17.9.1** — `emulator-5554` reconnu par ADB.

**Capture :**

<img width="645" height="138" alt="Capture d&#39;écran 2026-05-02 015048" src="https://github.com/user-attachments/assets/d604168e-0dec-408e-8789-a2f65a4f1eee" />

---

## 2. Déploiement et visibilité

Push de `frida-server` sur l'émulateur, passage en mode root d'adbd, lancement du serveur en écoute sur toutes les interfaces, puis enumération des apps installées.

### 2.1 Lancement de frida-server

```powershell
# Copie du binaire serveur
PS C:\Users\ibtis> adb push frida-server /data/local/tmp/
frida-server: 1 file pushed, 0 ski...5 MB/s (110787848 bytes in 1.973s)

# Permissions d'exécution
PS C:\Users\ibtis> adb shell chmod 755 /data/local/tmp/frida-server

# Redémarrage d'adbd en root
PS C:\Users\ibtis> adb root
restarting adbd as root

# Démarrage du serveur
PS C:\Users\ibtis> adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```

**Capture :**

<img width="657" height="140" alt="Capture d&#39;écran 2026-05-02 015136" src="https://github.com/user-attachments/assets/9541fac8-3f51-4973-8265-b46adb20ef2b" />

### 2.2 Enumération des apps — `frida-ps -Uai`

```powershell
PS C:\Users\ibtis> frida-ps -Uai
```

**Capture :**
<img width="657" height="482" alt="Capture d&#39;écran 2026-05-02 015159" src="https://github.com/user-attachments/assets/c93b63eb-882d-4ca6-9a45-5f90431e0dbc" />

---

## 3. Bypass Java 

Injection de `bypass_root.js` sur `owasp.mstg.uncrackable2` pour neutraliser les détections root implémentées en couche Java : falsification de `Build.TAGS`, hooks sur `Runtime.exec()` et `File.exists()` ciblant les chemins su/Superuser.

### Comportement avant le bypass

Sans script, l'app détecte le root au démarrage et affiche une popup bloquante **"Root detected! This is unacceptable. The app is now going to exit."** — impossible d'interagir.

| 🔴 AVANT — Root détecté | 🟢 APRÈS — Interface débloquée |
|:---:|:---:|
| <img width="238" height="489" alt="Avant" src="https://github.com/user-attachments/assets/22246a20-4a02-4850-b352-18fb3dbbcc52" /> | <img width="285" height="590" alt="Après" src="https://github.com/user-attachments/assets/ea84da13-446f-4367-a5af-6986227f3f00" /> |


### Commande d'injection

```powershell
PS C:\Users\ibtis> frida -U -f owasp.mstg.uncrackable2 -l bypass_root.js
```

### Logs produits

```
[Android Emulator 5554::owasp.mstg.uncrackable2 ]--> [+] Hook Build.TAGS -> release-keys
[*] RootBeer non présent : java.lang.ClassNotFoundException: Didn't find class
    "com.scottyab.rootbeer.RootBeer" on path: DexPathList[...]
[+] Hooks Runtime.exec installés
[+] Java layer bypass installed
[+] File.exists bypass for /system/bin/su
[+] File.exists bypass for /system/xbin/su
[+] File.exists bypass for /system/app/Superuser.apk
[+] File.exists bypass for /system/xbin/daemonsu
[+] File.exists bypass for /system/etc/init.d/99SuperSUDaemon
[+] File.exists bypass for /system/bin/.ext/.su
```

**Capture console Frida :**

<img width="677" height="635" alt="Capture d&#39;écran 2026-05-02 015253" src="https://github.com/user-attachments/assets/652e4321-7726-4eff-89ad-a360dca2f966" />

>  Tous les hooks Java actifs — `Build.TAGS`, `Runtime.exec`, `File.exists` neutralisés. L'app s'ouvre normalement sur le champ *"Enter the Secret String"*.

---

## 4. Natif/Trace

Identification des fonctions libc impliquées dans les root checks avec `frida-trace`, puis adaptation de `bypass_native.js` pour les intercepter au niveau natif.

### 4.1 Trace 1 — open, access, stat

```powershell
PS C:\Users\ibtis> frida-trace -U -i open -i access -i stat -f owasp.mstg.uncrackable2
```

**Capture :**

<img width="665" height="329" alt="Capture d&#39;écran 2026-05-02 015421" src="https://github.com/user-attachments/assets/ac9f3627-ebdb-4496-90f2-17eb01e8bb52" />

### 4.2 Trace 2 — fopen, readlink

```powershell
PS C:\Users\ibtis> frida-trace -U -i fopen -i readlink -f owasp.mstg.uncrackable2
```

**Capture :**
<img width="666" height="251" alt="Capture d&#39;écran 2026-05-02 020221" src="https://github.com/user-attachments/assets/70cbe380-0782-436a-b1a7-72b1b6447a88" />

---
### 4.3 Bypass natif combiné

Les deux appels clés identifiés — **`stat()`** et **`access()`** — sont ceux que l'app utilise pour vérifier l'existence des binaires su. `bypass_native.js` les intercepte et force un retour `-1` / `ENOENT`.

```powershell
PS C:\Users\ibtis> frida -U -f owasp.mstg.uncrackable2 -l bypass_root.js -l bypass_native.js
```

### Logs produits

```
[Android Emulator 5554::owasp.mstg.uncrackable2 ]--> [+] Hook Build.TAGS -> release-keys
[+] Hooks Runtime.exec installés
[+] Java layer bypass installed
[+] File.exists bypass for /system/bin/su
[+] File.exists bypass for /system/xbin/su
[+] File.exists bypass for /system/app/Superuser.apk
[+] File.exists bypass for /system/xbin/daemonsu
[+] File.exists bypass for /system/etc/init.d/99SuperSUDaemon
[+] File.exists bypass for /system/bin/.ext/.su
```

**Capture console Frida (bypass natif + Java) :**
<img width="667" height="635" alt="Capture d&#39;écran 2026-05-02 015512" src="https://github.com/user-attachments/assets/497c1de5-f777-4582-9f43-24885b85744a" />


*Lab réalisé par Ibtissam El Bekkali*
