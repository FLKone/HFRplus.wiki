:grey_exclamation: il est impossible de compiler avec une autre version d'Xcode 

## Compatibilité OSX

* 10.11.x **El Capitan** :thumbsup:
* 10.12 **Sierra** :pray:

***

## Etapes
* Quitter Xcode.
* Télécharger Xcode 7.3.1 https://developer.apple.com/download/more/
* Renommer le fichier `Xcode.app` téléchargé en `Xcode-7.3.1.app`
* Aller dans `Xcode-7.3.1.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS.sdk/usr/lib/` 
> Menu contextuel > Afficher le contenu du paquet sur `Xcode-7.3.1.app`
* Copier les dossiers `crt1.3.1.o` dans `Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS.sdk/usr/lib/`
> `Xcode.app` correspond à Xcode 8.x
* Relancer Xcode 8
* Enjoy :sunglasses:
