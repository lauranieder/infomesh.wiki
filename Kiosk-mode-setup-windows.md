Créer un compte local
---
Settings -> Accounts -> Family and other accounts -> Add someone
1. Je ne dispose pas des informations de connexion de cette personne
2. Ajouter utilisateur sans compte microsoft
3. Créer utilisateur nommé `kiosk` (par example) sans mot de passe

Configuration du compte Kiosk (switch to kiosk account)
---
1. Installer Chrome
2. Installer [Kiosk Chrome Extension](https://chrome.google.com/webstore/detail/kiosk/afhcomalholahplbjhnmahkoekoijban)
3. Aller sur `chrome://apps` dans la bare de navigation de Chrome et configurer l'extension (configure manually). Restart après quelques 
minutes, etc. `Ctrl+A` pour revenir dans les setting. A mémoriser les credentials.
4. Aller sur `chrome://apps` --> Créer un raccourci du `Kiosk` et click droit pour avoir la commande terminal
5. Installer [Restart On Crash](C:\Users\kioskinfomesh\Desktop\RestartOnCrash.exe)
6. Configurer Restart on crash
* Monitor the application: CHEMIN DE GOOGLE CHROME
* Activer `If isn't running`
* Wait `5` seconds and double check
* Activer `Execute a command` mettre la commande de l'étape 4

Configure the account for Windows Kiosk Mode
---
* Switch to admin account
* Download and install [ADK](https://docs.microsoft.com/en-us/windows-hardware/get-started/adk-install)
* Once installed go under Windows Kits/ Concepteur de configuration
* Mettre en service des appareils kiosque 
1. Configurer un appareil -> Désactiver
2. Configurer un réseau -> Désactiver 
3. Gestion des comptes -> Désactiver
4. Ajouter des applications - rien à faire
5. Ajouter des certificats - rien à faire
6. Configurer le compte kiosque et l'application
* Créer un compte d'utilisateur en mode kiosk -> non
* Configurer l'application
* username NOM DU USER KIOSK donnée avant
* Type d'app -> Classique
* Chemin complet d'application: Chemin du "restart on crash". Il faut que ça commence avec C: et il doit se finir avec .exe
7. Configurer les paramètres communs de kiosque
* Rajouter settings pour enlever screen saver + energy saver
8. Terminer

Sauver le fichier de provisioning. 
Executer le fichier de provisioning. 

Should be all good. 

Notes
---
`Ctrl+Alt+Del` seul moyen de reprendre le contrôle en changent utilisateur etc. 
Si il n'y a pas des fenêtres actifs, il faut aller sur gestionaire de tâches -> Fichier, executer un program et faire `explorer`.

Good luck ❤️ 

Links
===
[Kiosk mode Windows 10](https://docs.microsoft.com/en-us/windows/configuration/kiosk-single-app)
[Kiosk mode Windows 10 FR](https://docs.microsoft.com/fr-fr/windows/configuration/kiosk-single-app)

https://go.microsoft.com/fwlink/?linkid=873065



Trying to solve 
===

https://www.drivereasy.com/knowledge/fix-system-thread-exception-not-handled-bsod-error/
https://social.technet.microsoft.com/Forums/ie/en-US/dfc465bc-7bbd-483e-b98b-2ba56fa98313/the-applicationspecific-permission-settings-do-not-grant-local-launch-permission-for-the-com-server?forum=configmgrgeneral
