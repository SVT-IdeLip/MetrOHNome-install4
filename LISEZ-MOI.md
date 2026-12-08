# MétrOHNome : installer sur smartphone

Fichiers : index.html, style.css, manifest.webmanifest, sw.js, icônes (png).

## 1. Mettre en ligne (obligatoire, en https)
Dépose tous les fichiers dans le même dossier de ton site. Sans https, le micro est refusé (accordeur et écoute du tempo).

## 2. Installer tout de suite, sans APK ni IPA
- Android (Chrome) : menu ⋮ > « Installer l’application ».
- iPhone (Safari) : bouton Partager > « Sur l’écran d’accueil ».
L’icône apparaît, l’application s’ouvre en plein écran et fonctionne aussi hors ligne.

## 3. Fabriquer un vrai .apk (Android)
1. Va sur https://www.pwabuilder.com et saisis l’adresse de ton site.
2. Choisis « Package for stores » > Android > génère le paquet.
3. Le zip contient un .apk à installer directement (et un .aab pour le Play Store).

## 4. Fabriquer un .ipa (iPhone)
Impossible sans Mac ni compte Apple Developer (99 $/an).
1. Sur PWABuilder, choisis iOS : tu obtiens un projet Xcode.
2. Sur un Mac, ouvre-le dans Xcode, ajoute dans Info.plist la clé NSMicrophoneUsageDescription (« Accorder l’instrument et écouter le tempo »).
3. Signe avec ton compte Apple Developer, puis Product > Archive pour obtenir le .ipa (TestFlight ou App Store).

## Variante : Capacitor (Android Studio / Xcode)
npm init -y && npm i @capacitor/core @capacitor/cli @capacitor/android @capacitor/ios
npx cap init MétrOHNome fr.ohn.metrohnome --web-dir=.
npx cap add android && npx cap add ios
Android : ajoute <uses-permission android:name="android.permission.RECORD_AUDIO"/> dans AndroidManifest.xml.
Puis npx cap open android (Build > Build APK) ou npx cap open ios (Archive).
