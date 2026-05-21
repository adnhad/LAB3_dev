# LAB3 - Application Android de formulaire et récapitulatif

## Vue d’ensemble

Ce projet est une application Android simple développée en Java. Elle contient deux activités :

- `MainActivity` : un formulaire dans lequel l’utilisateur saisit des informations personnelles.
- `Screen2Activity` : un second écran qui affiche un récapitulatif des données saisies.

L’application démontre :

- L’utilisation de plusieurs champs `EditText`
- La validation des champs obligatoires
- La navigation entre activités avec `Intent`
- Le passage de données avec les extras de `Intent`
- L’affichage des informations saisies dans un écran de récapitulatif

## Fonctionnalités

- Champs de saisie pour :
  - Nom
  - Email
  - Téléphone
  - Adresse
  - Ville
- Validation simple des champs obligatoires (`Nom` et `Email`)
- Transfert des données de la première activité vers la seconde
- Bouton de retour pour revenir à l’écran principal

## Structure du projet

```text
app/src/main/java/com/example/lab3/
|- MainActivity.java
|- Screen2Activity.java

app/src/main/res/layout/
|- activity_main.xml
|- activity_screen2.xml
```
![MainActivity Screenshot](main_activity.png)
![MainActivity Screenshot](activity_2.png)
