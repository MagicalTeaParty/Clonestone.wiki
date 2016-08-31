# Tutorials für Konfigurationen

## Github im ITCC Netz

Problem: Github Desktop benötigt den Proxyeintrag des ITCC-Netzes

Quelle: [http://stackoverflow.com/questions/783811/getting-git-to-work-with-a-proxy-server](http://stackoverflow.com/questions/783811/getting-git-to-work-with-a-proxy-server)

Lösung

1. Lege den Proxy für HTTP und HTTPS folgend fest: git config --global http.proxy http://proxy.itcc.local:8080, bzw. git config --global https.proxy https://proxy.itcc.local:8080

2. Kontroliere diese Einstellung mittels: git config --global --get http.proxy, bzw. git config --global --get https.proxy

3. Nun kann das Projekt über Github Desktop geclont werden oder mittels: git clone https://github.com/REPO.git
