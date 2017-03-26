# Debug sur un appareil tournant sous iOS 6.x avec Xcode 8.x

> Compatibilité OSX

OSX 10.11.x El Capitan :thumbsup:

OSX 10.12 Sierra :pray:

***

> Etapes
0. Quitter Xcode.
1. Télécharger Xcode 7.3.1 https://developer.apple.com/download/more/
2. Renommer le fichier `Xcode.app` téléchargé en `Xcode-7.3.1.app`
3. Aller dans `Xcode-7.3.1.app/Contents/Developer/Platforms/iPhoneOS.platform/DeviceSupport/` (Menu contextuel > Afficher le contenu du paquet sur `Xcode-7.3.1.app`)
4. Copier les dossiers `6.0` et `6.1` dans `Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/DeviceSupport/` (`Xcode.app` correspond à Xcode 8.x)
5. Relancer Xcode 8
6. Enjoy :sunglasses: