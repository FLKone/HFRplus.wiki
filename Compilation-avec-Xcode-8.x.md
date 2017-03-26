# Compilation avec Xcode 8.x

:grey_exclamation: il est impossible de compiler avec une autre version d'Xcode 

> Etapes
0. Quitter Xcode.
1. Télécharger Xcode 7.3.1 https://developer.apple.com/download/more/
2. Renommer le fichier `Xcode.app` téléchargé en `Xcode-7.3.1.app`
3. Aller dans `Xcode-7.3.1.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS.sdk/usr/lib/` (Menu contextuel > Afficher le contenu du paquet sur `Xcode-7.3.1.app`)
4. Copier les dossiers `crt1.3.1.o` dans `Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS.sdk/usr/lib/` (`Xcode.app` correspond à Xcode 8.x)
5. Relancer Xcode 8
6. Enjoy :sunglasses:
