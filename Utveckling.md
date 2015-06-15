# Frontend

## Livereload
Om man installerar livereloadpluginen i Chrome kan man arbeta live med sidor. CSS uppdateras utan att man ens behöver ladda om sidan! Och htmländringar laddar om sidan automatiskt.
https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei?utm_source=gmail

## Projektstruktur

I detta projekt använder vi oss av angular-fullstack för att hjälpa till med generering av nya delar av frontend.  https://github.com/DaftMonk/generator-angular-fullstack

## Installera angular-fullstack
angular-fullstrack installeras via Node.

* Bygg projektet med Gradle så finns en node-mapp i C:\Users\<user>\.gradle\nodejs\node-v0.12.2-linux-x86.
* npm install -g yo
* npm install -g generator-angular-fullstack

## Skapa nya routes i applikationen
Med angular-fullstack kan man generera vyer och controllers med mera så att de mappar och filer skapas automatiskt och de läggs till i index.html.

yo angular-fullstrack:route <routeNamn>
https://github.com/DaftMonk/generator-angular-fullstack#route

## Starta utvecklingsserver
Kör grunt-servern för livereload (9091). Starta serve-task i grunt-fönstret i IDEA eller grunt serve på cmd.