Créer un compte local
---
Settings -> Accounts -> Family and other accounts
1. Je ne dispose pas des informations de connexion de cette personne
2. Ajouter utilisateur sans compte microsoft
3. Créer utilisateur nommé `kiosk` (par example) sans mot de passe

Configuration du compte Kiosk
---
1. Installer Chrome
2. Installer [Kiosk Chrome Extension](https://chrome.google.com/webstore/detail/kiosk/afhcomalholahplbjhnmahkoekoijban)
3. Aller sur `chrome://apps` dans la bare de navigation de Chrome et configurer l'extension. Restart après quelques 
minutes, etc. `Ctrl+A` pour revenir dans les setting. A mémoriser les credentials.
4. Créer un raccourci du `Kiosk` et click droit pour avoir la commande terminal
5. Installer [Restart On Crash](C:\Users\kioskinfomesh\Desktop\RestartOnCrash.exe)
6. Configurer Restart on crash
* Monitor the application: CHEMIN DE GOOGLE CHROME
* Activer `If isn't running`
* Wait `5` seconds and double check
* Activer `Execute a command` mettre la commande de l'étape 4

Links
===
[Kiosk mode Windows 10](https://docs.microsoft.com/en-us/windows/configuration/kiosk-single-app)
[Kiosk mode Windows 10 FR](https://docs.microsoft.com/fr-fr/windows/configuration/kiosk-single-app)

https://go.microsoft.com/fwlink/?linkid=873065