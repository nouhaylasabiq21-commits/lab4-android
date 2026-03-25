"# lab4-android" 
# 📱 Android Lab 4 - Navigation entre Fragments

## 📌 Description

Ce projet Android démontre la navigation entre deux fragments à l’aide d’un `FrameLayout` et de transactions de fragments.

L’utilisateur peut basculer entre deux fragments via des boutons, avec gestion de la pile de retour (BackStack).

---

## 🧠 Fonctionnalités

- Affichage dynamique de fragments
- Navigation entre **Fragment 1** et **Fragment 2**
- Utilisation de `FragmentManager` et `FragmentTransaction`
- Gestion du bouton **Back**

---
## DEMONSTRATION VIDEO



https://github.com/user-attachments/assets/58ca8771-f134-4f65-aa21-d9e5213dba17



## 🏗️ Structure du projet


com.example.lab4
│
├── MainActivity.java
├── FragmentOne.java
├── FragmentTwo.java
│
res/layout/
├── activity_main.xml
├── fragment_one.xml
└── fragment_two.xml


---

## ⚙️ Fonctionnement

L’activité contient un `FrameLayout` vide utilisé comme conteneur.

Lors d’un clic sur un bouton :

1. Une transaction de fragment est créée
2. Le fragment actuel est remplacé
3. La transaction est ajoutée au BackStack (optionnel)
4. La transaction est validée avec `commit()`

---

## 🔁 Exemple de navigation

- Au démarrage → **Fragment 1** est affiché  
- Clic sur **Bouton 2** →  
  👉 **Fragment 2 remplace Fragment 1**

- Appui sur **Back** →  
  👉 Retour à **Fragment 1**

---


👩‍💻 Auteur
NOUHAYLA SABIQ

