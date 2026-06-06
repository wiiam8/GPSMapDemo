# GPSMapDemo - GPS et Map avec OpenStreetMap

## Description

Ce projet est une application Android développée en Java dans le cadre du module **Programmation Mobile : Android avec Java**.

L’objectif initial du laboratoire était de créer une application Android utilisant une carte avec localisation GPS, ajout de marker et zoom sur la position actuelle.

Comme l’utilisation de Google Maps nécessite une clé API Google Cloud et une configuration de facturation, ce projet utilise une alternative gratuite basée sur **OpenStreetMap** avec la bibliothèque **osmdroid**.

L’application conserve le même objectif pédagogique :

* afficher une carte dans l’application ;
* demander la permission de localisation ;
* vérifier si le GPS est activé ;
* écouter les changements de position ;
* afficher un marker sur la position actuelle ;
* zoomer automatiquement sur la position détectée.

## Objectifs du projet

L’application permet de :

* afficher une carte interactive ;
* demander la permission de localisation à l’utilisateur ;
* récupérer la position actuelle du téléphone ou de l’émulateur ;
* ajouter un marker sur la carte ;
* déplacer le marker lorsque la position change ;
* centrer et zoomer la carte sur la position actuelle ;
* afficher une boîte de dialogue si le GPS est désactivé.

## Technologies utilisées

* Java
* Android Studio
* XML Layouts
* OpenStreetMap
* osmdroid
* LocationManager
* LocationListener
* Runtime Permissions
* AlertDialog

## Pourquoi OpenStreetMap au lieu de Google Maps ?

Google Maps nécessite une clé API Google Cloud.
Dans ce projet, une solution gratuite a été utilisée afin de respecter les contraintes du laboratoire sans nécessiter de paiement.

La bibliothèque utilisée est :

```text
osmdroid
```

Elle permet d’afficher une carte OpenStreetMap directement dans l’application Android.

## Structure du projet

```text
GPSMapDemo/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/
│           │       └── example/
│           │           └── gpsmapdemo/
│           │               └── MapsActivity.java
│           │
│           ├── res/
│           │   ├── layout/
│           │   │   └── activity_maps.xml
│           │   │
│           │   └── values/
│           │       ├── strings.xml
│           │       └── themes.xml
│           │
│           └── AndroidManifest.xml
│
├── README.md
└── .gitignore
```

## Fonctionnalités

### 1. Affichage de la carte

La carte est affichée dans le fichier `activity_maps.xml` à travers un composant `MapView` fourni par osmdroid.

```xml
<org.osmdroid.views.MapView
    android:id="@+id/map"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

### 2. Permission de localisation

L’application demande la permission suivante :

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

Elle utilise également :

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
```

La permission est demandée à l’exécution afin d’être compatible avec Android 6 et les versions supérieures.

### 3. Vérification du GPS

Si le GPS est désactivé, l’application affiche une boîte de dialogue demandant à l’utilisateur de l’activer.

Le bouton **Yes** ouvre directement les paramètres de localisation du téléphone.

### 4. Récupération de la position

La classe `LocationManager` est utilisée pour écouter les changements de position à partir de deux providers :

```text
GPS_PROVIDER
NETWORK_PROVIDER
```

Le provider GPS donne une position plus précise, tandis que le provider réseau permet souvent d’obtenir une position plus rapidement.

### 5. Affichage du marker

Lorsqu’une position est détectée, l’application crée un marker sur la carte.

Si le marker existe déjà, il est simplement déplacé vers la nouvelle position.
Cela évite d’ajouter plusieurs markers inutilement.

### 6. Zoom sur la position

Après chaque nouvelle position, la carte est centrée et zoomée sur la position actuelle.

```java
map.getController().animateTo(position);
map.getController().setZoom(15.0);
```

## Dépendances

La dépendance principale du projet est osmdroid.

Avec Gradle Kotlin DSL :

```kotlin
implementation("org.osmdroid:osmdroid-android:6.1.20")
```

Avec Gradle classique :

```gradle
implementation 'org.osmdroid:osmdroid-android:6.1.20'
```

Les autres dépendances utilisées sont :

```kotlin
implementation("androidx.appcompat:appcompat:1.6.1")
implementation("androidx.constraintlayout:constraintlayout:2.1.4")
```

## Permissions Android

Dans `AndroidManifest.xml`, les permissions utilisées sont :

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
```

## Fichiers principaux

### MapsActivity.java

Ce fichier contient toute la logique principale :

* initialisation de la carte ;
* demande de permission ;
* vérification du GPS ;
* écoute des changements de position ;
* création ou déplacement du marker ;
* zoom sur la position actuelle.

### activity_maps.xml

Ce fichier contient le composant `MapView` qui affiche la carte.

### AndroidManifest.xml

Ce fichier déclare :

* les permissions nécessaires ;
* l’activité principale `MapsActivity`.

### themes.xml

Ce fichier définit le thème utilisé par l’application.

## Exécution du projet

Pour exécuter le projet :

1. Ouvrir le projet avec Android Studio.
2. Synchroniser Gradle.
3. Lancer l’application sur un émulateur ou un téléphone Android.
4. Accepter la permission de localisation.
5. Activer le GPS si nécessaire.
6. Observer l’affichage de la carte et du marker.

## Test sur émulateur

Sur un émulateur Android, la position réelle n’est pas utilisée.
Il faut simuler une position manuellement.

Étapes :

1. Ouvrir l’émulateur.
2. Cliquer sur les trois points.
3. Aller dans **Location**.
4. Entrer une latitude et une longitude.
5. Cliquer sur **Set Location**.

Exemple de coordonnées pour Marrakech :

```text
Latitude: 31.6295
Longitude: -7.9811
```

## Test sur téléphone réel

Sur un téléphone réel :

1. Activer la localisation GPS.
2. Autoriser la permission de localisation.
3. Se placer dans un endroit où le signal GPS est disponible.
4. Attendre quelques secondes pour que la position soit détectée.

## Résultat attendu

L’application doit :

* afficher une carte OpenStreetMap ;
* demander la permission de localisation ;
* afficher une boîte de dialogue si le GPS est désactivé ;
* détecter une position ;
* afficher un marker sur cette position ;
* zoomer automatiquement sur la position.

## Remarque importante

Ce projet ne nécessite pas de clé Google Maps API.
Il utilise OpenStreetMap avec osmdroid comme alternative gratuite.

Le nom du projet reste :

```text
GPSMapDemo
```

## Vidéo démonstrative

La vidéo démonstrative du projet est disponible ici :

[Voir la vidéo de démonstration](https://drive.google.com/file/d/1GfXIc4i8TIC8J3brJijkUau9ZYsUf8Ae/view?usp=drive_link)

## Bilan pédagogique

Ce laboratoire permet de comprendre les notions suivantes :

* affichage d’une carte dans une application Android ;
* gestion des permissions de localisation ;
* utilisation de `LocationManager` ;
* utilisation de `LocationListener` ;
* détection du GPS désactivé ;
* affichage d’un marker ;
* centrage et zoom sur une position ;
* utilisation d’une alternative gratuite à Google Maps.


