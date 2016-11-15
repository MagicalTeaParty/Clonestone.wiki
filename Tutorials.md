# Tutorials für Konfigurationen

## Github im ITCCN Netz

Problem: Github Desktop benötigt den Proxyeintrag des ITCC-Netzes

Quelle: [http://stackoverflow.com/questions/783811/getting-git-to-work-with-a-proxy-server](http://stackoverflow.com/questions/783811/getting-git-to-work-with-a-proxy-server)

Lösung

1. Lege den Proxy für HTTP und HTTPS folgend fest: git config --global http.proxy http://10.0.254.240:8080, bzw. git config --global https.proxy https://10.0.254.240:8080

2. Kontroliere diese Einstellung mittels: git config --global --get http.proxy, bzw. git config --global --get https.proxy

3. Nun kann das Projekt über Github Desktop geclont werden oder mittels: git clone https://github.com/REPO.git

4. Sollte es zu problemen beim clonen kommen kann man mit dem Befehle:
"git config --global --unset http.proxy" und "git config --global --unset https.proxy" die Werte zurücksetzen.

## Unity für Github einrichten

 siehe [http://forum.unity3d.com/threads/unity-and-git.141420/](http://forum.unity3d.com/threads/unity-and-git.141420/) oder [http://stackoverflow.com/questions/21573405/how-to-prepare-a-unity-project-for-git](http://stackoverflow.com/questions/21573405/how-to-prepare-a-unity-project-for-git) oder [http://blog.hfarazm.com/git-for-unity-create-projects/](http://blog.hfarazm.com/git-for-unity-create-projects/)

## [TortoiseGit](https://tortoisegit.org/) für Windows

Um im Windows-Explorer bequem Konflikte lösen zu können:

1. Gehe zu der Datei mit dem Konflikt
2. RK->auf die Datei -> TortoiseGit -> Edit-Conflict
3. Springe von Konflikt zu Konflikt und bestimme die richtige Zeile
4. Speichere und markiere die Datei als konfliktfrei
5. Commite den Merge und Sync mit dem Server

Anmerkung - Einrichten beim 1. Mal von git.exe unter Windows 10 ist die unter C:\Users\<username>\AppData\Local\GitHub\PortableGit_<numbersandletters>\cmd\git.exe zu finden


## Brauchbare Youtubetutorials:

***
### Toms LINKS:
***

Tolles Blackjack in 14 Tutorials:

https://www.youtube.com/watch?v=FxH8FoddkVY

Trading Card Game:

https://www.youtube.com/watch?v=6Sf9o9px_Xk

Tolles Trading Card Game Tutorial mit Hintergrundwissen:

https://www.youtube.com/watch?v=SYBFCefCe1w&list=PLrcAVRJNEYcRG0cUQdzqOxBv6W2NitPVI&index=5

3d MENÜ mit Effekten, sehr gut verwendbar!!!:

https://www.youtube.com/watch?v=QxRAIjXdfFU

Drag and Drop Tutorial:

https://www.youtube.com/watch?v=bMuYUOIAdnc

***
### Pfeiffers LINKS:
***

* Registration and Login Tutorial:
http://forum.unity3d.com/threads/login-and-registration-system.120030/
* Ein Hearthstone Clone:
http://forum.ragezone.com/f857/unity-3d-hearthstone-clone-1034061/
* Hearthstone Clone in C#/Unity.. 
https://github.com/exmex/HS_Multilang
* Matchmaking Tutorial:
https://m.reddit.com/r/gamedev/comments/1vw21r/tutorial_multiplayer_matchmaking/
* MVC auf Unity-Projekte anwenden: https://www.toptal.com/unity-unity3d/unity-with-mvc-how-to-level-up-your-game-development

***
### KLOIBERS LINKS:
***

#### GIT

*	https://github.com/github/gitignore/blob/master/Unity.gitignore
*	http://forum.unity3d.com/threads/unity-and-git.141420/
*	http://docs.unity3d.com/Manual/ExternalVersionControlSystemSupport.html

#### Multiplayer Networking Tutorials

*       http://www.gamasutra.com/blogs/ChristianArellano/20150922/254218/UNET_Unity_5_Networking_Tutorial_Part_1_of_3__Introducing_the_HLAPI.php
*	https://unity3d.com/learn/tutorials/topics/multiplayer-networking

#### Multiple Resolutions

*	https://docs.unity3d.com/Manual/HOWTO-UIMultiResolution.html
*	https://docs.unity3d.com/Manual/script-CanvasScaler.html

#### Texturen Skalieren

*	http://wiki.unity3d.com/index.php/TextureScale
	
#### Visual Studio Debugging

* [debugging-unity-games-visual-studio](https://unity3d.com/learn/tutorials/topics/scripting/debugging-unity-games-visual-studio)
* [Visual Studio 2015 Tools for Unity](https://visualstudiogallery.msdn.microsoft.com/8d26236e-4a64-4d64-8486-7df95156aba9)

#### Auflösungsunabhängige GUI

*	http://answers.unity3d.com/questions/169056/bulletproof-way-to-do-resolution-independant-gui-s.html

#### Fertige Produkte

#### Multiplayer Photon

*	https://www.photonengine.com/en/PUN

#### OAuth

* [Fitbit, OAuth2, Unity and a Month of Cursing](http://technicalartistry.blogspot.co.at/2015/07/oauth2-unity-and-month-of-cursing.html?m=1)
* [Fitbit, Unity, OAuth 2 and NATIVE browser...and about a week of cursing.](http://technicalartistry.blogspot.co.at/2016/01/fitbit-unity-oauth-2-and-native.html)
* [Getting Access Key for OAuth 2.0 Authentication](http://forum.unity3d.com/threads/getting-access-key-for-oauth-2-0-authentication.293257/)

#### Trello BurndownChart

* https://github.com/sarah-j-smith/trelloburn


#### UDEMY Tutorial

* https://www.udemy.com/learn-to-code-trading-card-game-battle-system-with-unity-3d/

#### Website Deployment

* [Setup Error Pages für IIS uns MVC, Error 404, 500,...](http://benfoster.io/blog/aspnet-mvc-custom-error-pages)
* [Error Pages MVC mittels RouteConfig](http://stackoverflow.com/questions/310580/how-can-i-make-a-catch-all-route-to-handle-404-page-not-found-queries-for-asp)