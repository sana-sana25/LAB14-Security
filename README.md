# LAB14-Security - Bypass Root Detection Android avec Frida, Objection et Medusa

## 1. Objectif du TP

L’objectif de ce TP est de comprendre comment une application Android détecte un appareil rooté et comment contourner ces mécanismes à l’aide d’outils d’instrumentation dynamique.

Ce TP permet d’apprendre :

* l’utilisation de Frida ;
* l’injection dynamique de scripts dans une application Android ;
* les hooks Java ;
* le bypass des mécanismes de root detection ;
* l’utilisation d’Objection ;
* l’utilisation de Medusa.

Application utilisée :

* RootBeer Sample

Outils utilisés :

* Python
* pip
* ADB
* Frida
* Objection
* Medusa
* Android Emulator

---

# 2. Principe du fonctionnement

Les applications Android peuvent détecter le root à l’aide de plusieurs techniques :

* recherche du binaire `su` ;
* recherche de `busybox` ;
* vérification des propriétés système Android ;
* utilisation de bibliothèques comme RootBeer ;
* vérifications natives en C/C++.

Avec Frida, il est possible d’injecter un script JavaScript dans l’application afin de modifier son comportement pendant l’exécution.

Le principe est :

1. L’application appelle une fonction de détection.
2. Frida intercepte cette fonction.
3. Le script retourne une valeur modifiée.
4. L’application croit que le téléphone n’est pas rooté.

---

# 3. Préparation de l’environnement

## 3.1 Vérification de Python et pip

Commandes :

```bash
python --version
pip --version
```
<img width="1087" height="96" alt="Screenshot 2026-05-22 123332" src="https://github.com/user-attachments/assets/ef9db03c-f35d-40cb-956a-76410889fbbb" />


---

## 3.2 Installation de Frida

Commande :

```bash
pip install --upgrade frida frida-tools
```
<img width="1102" height="579" alt="Screenshot 2026-05-22 143122" src="https://github.com/user-attachments/assets/978cc8e5-b65d-46d9-989d-bdb2fc23938d" />

Vérification :

```bash
frida --version
python -c "import frida; print(frida.__version__)"
```
<img width="1099" height="96" alt="Screenshot 2026-05-22 143225" src="https://github.com/user-attachments/assets/29408c51-f6b6-4bf3-9265-daae21680594" />


---

## 3.3 Installation d’Objection

Commande :

```bash
pip install --upgrade objection
```
<img width="1100" height="581" alt="Screenshot 2026-05-22 161500" src="https://github.com/user-attachments/assets/223eb147-619d-47f8-a308-458d9d98adba" />

Vérification :

```bash
objection --version
```
<img width="1105" height="63" alt="Screenshot 2026-05-22 161640" src="https://github.com/user-attachments/assets/71bc0ae8-ab33-4910-9e23-383f4d7f4a73" />


---

## 3.4 Installation ADB

Télécharger Android Platform Tools.

Vérification :

```bash
adb version
adb devices
```
<img width="1104" height="102" alt="Screenshot 2026-05-22 162033" src="https://github.com/user-attachments/assets/b9922980-3628-4915-b8c8-71de7ef75cad" />

Résultat attendu :

```bash
List of devices attached
emulator-5554 device
```


---

# 4. Lancement de frida-server

## 4.1 Vérification de l’architecture Android

Commande :

```bash
adb shell getprop ro.product.cpu.abi
```

Exemple :

```bash
x86_64
```

---

## 4.2 Push de frida-server

Commande :

```bash
adb push frida-server /data/local/tmp/
```
<img width="1076" height="116" alt="Screenshot 2026-05-22 175443" src="https://github.com/user-attachments/assets/04ee6ee1-0dff-4da8-8c44-cb254e16eb64" />



---

## 4.3 Permissions

Commande :

```bash
adb shell chmod 755 /data/local/tmp/frida-server
```
<img width="1093" height="45" alt="Screenshot 2026-05-22 175513" src="https://github.com/user-attachments/assets/48de84de-480e-42e4-8006-d63cc63dfb41" />

---

## 4.4 Lancement du serveur Frida

Commande :

```bash
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
```
<img width="1097" height="180" alt="Screenshot 2026-05-22 175548" src="https://github.com/user-attachments/assets/27b41511-505b-4a99-b5fb-62c6fc789e35" />

---

## 4.5 Vérification

Commande :

```bash
frida-ps -Uai
```
<img width="1091" height="565" alt="Screenshot 2026-05-22 175637" src="https://github.com/user-attachments/assets/13536cf7-c3f4-4256-961a-ed1faa23eb4d" />

Résultat attendu :

Liste des applications Android.


---

# 5. Injection simple avec Frida

## 5.1 Création du script hello.js

Code :

```javascript
Java.perform(function () {
    console.log("[+] Script injecté avec succès");
});
```
<img width="1422" height="383" alt="Screenshot 2026-05-22 175839" src="https://github.com/user-attachments/assets/2e59fa45-3126-444c-8792-85ac6c7ac01d" />


---

## 5.2 Injection dans RootBeer Sample

Commande :

```bash
frida -U -f com.scottyab.rootbeer.sample -l hello.js
```
<img width="1094" height="424" alt="Screenshot 2026-05-22 175915" src="https://github.com/user-attachments/assets/5667d8c6-f48b-44cc-939b-1cefc91eb3b1" />

Résultat attendu :

```bash
[+] Script injecté avec succès
```

---

# 6. RootBeer avant bypass

L’application RootBeer détecte le root.
<img width="859" height="876" alt="Screenshot 2026-05-22 175944" src="https://github.com/user-attachments/assets/29259857-2970-478a-9a92-cd945bb0916f" />

Résultat observé :

* plusieurs checks rouges ;
* message ROOTED.

Capture à insérer :

* RootBeer avant bypass

---

# 7. Bypass Root avec Frida

## 7.1 Principe

Le script Frida intercepte plusieurs fonctions Android :

* Build.TAGS
* RootBeer
* File.exists
* Runtime.exec
* SystemProperties

Le script retourne des valeurs falsifiées afin de contourner la détection du root.

---

## 7.2 Script bypass_root_basic.js
<img width="1413" height="720" alt="Screenshot 2026-05-22 180044" src="https://github.com/user-attachments/assets/b6ea5e88-1842-46f6-b0d0-a7a6ba560910" />


Code utilisé :

```javascript
Java.perform(function () {

    console.log("[+] Root bypass démarré");

    try {

        var Build = Java.use("android.os.Build");

        Build.TAGS.value = "release-keys";

        console.log("[+] Build.TAGS bypass");

    } catch (e) {

        console.log("[-] Build.TAGS error:", e);

    }

    try {

        var RootBeer = Java.use("com.scottyab.rootbeer.RootBeer");

        RootBeer.isRooted.implementation = function () {

            return false;
        };

        RootBeer.detectRootManagementApps.implementation = function () {

            return false;
        };

        RootBeer.detectPotentiallyDangerousApps.implementation = function () {

            return false;
        };

        RootBeer.detectTestKeys.implementation = function () {

            return false;
        };

        RootBeer.checkForBusyBoxBinary.implementation = function () {

            return false;
        };

        RootBeer.checkForSuBinary.implementation = function () {

            return false;
        };

        RootBeer.checkSuExists.implementation = function () {

            return false;
        };

        RootBeer.checkForRWPaths.implementation = function () {

            return false;
        };

        RootBeer.checkForDangerousProps.implementation = function () {

            return false;
        };

        RootBeer.checkForRootNative.implementation = function () {

            return false;
        };

        RootBeer.detectRootCloakingApps.implementation = function () {

            return false;
        };

        RootBeer.isRootedWithoutBusyBoxCheck.implementation = function () {

            return false;
        };

    } catch (e) {

        console.log("[-] RootBeer hook error:", e);

    }

    try {

        var File = Java.use("java.io.File");

        File.exists.implementation = function () {

            var name = this.getAbsolutePath();

            if (
                name.indexOf("su") !== -1 ||
                name.indexOf("busybox") !== -1 ||
                name.indexOf("magisk") !== -1
            ) {

                return false;
            }

            return this.exists.call(this);
        };

    } catch (e) {

        console.log("[-] File.exists error:", e);

    }

    try {

        var Runtime = Java.use("java.lang.Runtime");

        Runtime.exec.overload("java.lang.String").implementation = function (cmd) {

            if (
                cmd.indexOf("su") !== -1 ||
                cmd.indexOf("busybox") !== -1 ||
                cmd.indexOf("getprop") !== -1
            ) {

                return this.exec("echo");
            }

            return this.exec(cmd);
        };

    } catch (e) {

        console.log("[-] Runtime.exec error:", e);

    }

    try {

        var SystemProperties = Java.use("android.os.SystemProperties");

        SystemProperties.get.overload(
            "java.lang.String"
        ).implementation = function (key) {

            if (key === "ro.debuggable") {

                return "0";
            }

            if (key === "ro.secure") {

                return "1";
            }

            return this.get.call(this, key);
        };

        SystemProperties.get.overload(
            "java.lang.String",
            "java.lang.String"
        ).implementation = function (key, def) {

            if (key === "ro.debuggable") {

                return "0";
            }

            if (key === "ro.secure") {

                return "1";
            }

            return this.get.call(this, key, def);
        };

    } catch (e) {

        console.log("[-] SystemProperties error:", e);

    }

    console.log("[+] Tous les hooks sont installés");

});
```

---

## 7.3 Exécution du bypass

Commande :

```bash
frida -U -f com.scottyab.rootbeer.sample -l bypass_root_basic.js
```
<img width="1107" height="603" alt="Screenshot 2026-05-22 180732" src="https://github.com/user-attachments/assets/e7c047f4-ba91-46ff-b3f8-a620d2892d17" />

Résultat attendu :

* logs Frida ;
* hooks installés ;
* bypass des checks RootBeer.




---

# 8. Résultat du bypass Frida
<img width="860" height="864" alt="Screenshot 2026-05-22 180752" src="https://github.com/user-attachments/assets/ef8e1182-e2bf-4091-9fa1-58a8e1bcc23c" />

Résultat obtenu :

* tous les checks deviennent verts ;
* l’application affiche NOT ROOTED.

Cela démontre que les mécanismes de détection ont été neutralisés avec succès.



---

# 9. Utilisation d’Objection

## 9.1 Principe

Objection est une interface simplifiée basée sur Frida.

Elle permet d’automatiser plusieurs attaques mobiles.

---

## 9.2 Lancement d’Objection

Commande :

```bash
objection -g com.scottyab.rootbeer.sample explore
```
<img width="1095" height="359" alt="Screenshot 2026-05-22 180939" src="https://github.com/user-attachments/assets/76a6c469-7f9e-4f5c-967a-5b20fd6aaa5c" />

---

## 9.3 Désactivation automatique du root detection

Commande dans le shell Objection :

```bash
android root disable
```
<img width="1099" height="402" alt="Screenshot 2026-05-22 181008" src="https://github.com/user-attachments/assets/58d362b9-9498-499b-8143-95c7a41b6bc3" />

Résultat attendu :
<img width="1105" height="608" alt="Screenshot 2026-05-22 181144" src="https://github.com/user-attachments/assets/d82b6f92-57c5-4cee-a7f3-667a8b798fba" />

<img width="847" height="859" alt="Screenshot 2026-05-22 181114" src="https://github.com/user-attachments/assets/284c3cc5-fd8d-45c2-998d-4312ba773091" />

* hooks automatiques ;
* bypass RootBeer ;
* affichage NOT ROOTED.


---

# 10. Utilisation de Medusa

## 10.1 Principe

Medusa est un framework modulaire basé sur Frida.

Il contient plusieurs modules prêts à l’emploi pour :

* bypass root ;
* SSL pinning bypass ;
* anti-debug ;
* analyse mémoire ;
* hooks Android.

---

## 10.2 Installation de Medusa

Commande :

```bash
git clone https://github.com/Ch0pin/medusa.git
cd medusa
pip install -r requirements.txt
```
<img width="1104" height="181" alt="Screenshot 2026-05-22 181409" src="https://github.com/user-attachments/assets/ac2588c6-edcb-4587-94f6-3f228dc22dcb" />
<img width="1093" height="538" alt="Screenshot 2026-05-22 181636" src="https://github.com/user-attachments/assets/9d6d7293-fdf6-47b2-94a0-1710fd630431" />



---

## 10.3 Lancement de Medusa

Commande :

```bash
python medusa.py -p com.scottyab.rootbeer.sample
```
<img width="1094" height="519" alt="Screenshot 2026-05-22 182240" src="https://github.com/user-attachments/assets/61d7e34d-c9ba-40d0-a447-1970aed9f8d4" />

---

## 10.4 Exploration des modules

Commandes utilisées :

```bash
dir modules
```
<img width="1089" height="873" alt="Screenshot 2026-05-22 182101" src="https://github.com/user-attachments/assets/f3c707f9-dac5-4380-9edc-86ca9bf18f96" />

Puis :

```bash
dir modules\root_detection
```
<img width="1103" height="326" alt="Screenshot 2026-05-22 182142" src="https://github.com/user-attachments/assets/e7ec72a1-6f97-462a-84d1-65e367f77289" />


Modules observés :

* anti_root.med
* anti_root_beer.med
* anti_root_beer_no_obfuscation.med
* anti_root_jailMonkey_rn.med

---

## 10.5 Conclusion Medusa

Medusa permet de centraliser plusieurs modules d’analyse mobile et d’automatiser certains bypass Android.

Même si certains modules nécessitent une configuration spécifique, l’outil démontre une architecture modulaire avancée basée sur Frida.



---

# 11. Difficultés rencontrées

Durant le TP, plusieurs problèmes ont été rencontrés :

* incompatibilités de versions Frida ;
* hooks incomplets ;
* Dangerous Props restant détecté ;
* différences de syntaxe entre versions Medusa ;
* commandes dépréciées dans Objection.

Ces problèmes ont été résolus en :

* modifiant les hooks ;
* utilisant plusieurs overloads Java ;
* ajoutant SystemProperties ;
* utilisant Objection et Medusa.

---

# 12. Conclusion

Ce TP a permis de comprendre le fonctionnement de l’instrumentation dynamique Android.

Les outils Frida, Objection et Medusa permettent d’intercepter et modifier le comportement des applications Android en temps réel.

Le bypass de RootBeer Sample a été réalisé avec succès grâce à :

* des hooks Java personnalisés ;
* l’automatisation offerte par Objection ;
* l’exploration modulaire de Medusa.

Ce TP démontre l’importance de la sécurité mobile et les limites des mécanismes classiques de root detection.

---

# 13. Références

* [https://frida.re/](https://frida.re/)
* [https://github.com/sensepost/objection](https://github.com/sensepost/objection)
* [https://github.com/Ch0pin/medusa](https://github.com/Ch0pin/medusa)
* [https://github.com/scottyab/rootbeer](https://github.com/scottyab/rootbeer)


# Auteur :
## ASSEKNOUR Sana - ENSA Marrakech/Cybersecurity
