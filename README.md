# LAB Frida - Bypass Java (OWASP Uncrackable Level 2)

---

## 1. Objectif

Dans cette étape, on doit contourner la détection de root dans une application Android en utilisant Frida.

---

## 2. Observation initiale (App détecte le root)

Avant tout bypass, l'application détecte que l'appareil est rooté et bloque l'accès.

![root_detected](4.png)

---

## 3. Script de bypass Java

On utilise un script Frida (`bypass_root.js`) pour neutraliser plusieurs mécanismes :
- Build.TAGS
- RootBeer
- File.exists
- Runtime.exec

![script](7.png)

---

## 4. Lancement de Frida avec le script

Commande utilisée :

```
frida -U -f owasp.mstg.uncrackable2 -l bypass_root.js
```

Résultat :
- Script injecté 
- Hooks actifs 
- Bypass exécuté 

![execution](5.png)

---

## 5. Résultat après bypass

L'application ne détecte plus le root et reste fonctionnelle.

![app_ok](6.png)

---

## 6. Vérification de l'environnement

### Liste des appareils
```
adb devices
```
### Version Frida
```
frida --version
```

![adb](1.png)


---

### Liste des processus
```
frida-ps -Uai
```

![process](3.png)

---

## 7. Conclusion

- Le root check a été contourné avec succès
- Le script intercepte plusieurs méthodes critiques
- L'application fonctionne normalement après bypass

