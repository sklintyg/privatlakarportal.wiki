# Hämta projektfiler
Clona projektet från Git: https://github.com/sklintyg/privatlakarportal.git

# Ladda in projektet i IDEA
Privatläkarportalen använder Gradle som byggsystem.

## Förhandskrav
* Ladda ner senaste Gradle https://gradle.org/ (2.4 när detta skrivs) och packa upp i en mapp.
* Lägg till C:\**\gradle-2.4\bin i PATH för cmd-access.
* Se till att Gradle-pluginen är aktiverad i IDEA. Annars slå på den i File->Settings...->Plugins och starta om IDEA.

## Konfigurera projekt
* File->Import Module (eller project om du vill jobba med det ensamt).
* Leta upp build.gradle och fortsätt.
* Peka ut Gradles rotmapp som Gradle Home.

## Bygga projekt
* Kör gradle build i projektmappen.

## Konfigurera Jetty run configuration
* Ladda ner Jetty 9.2.9 (senaste kanske funkar). http://www.eclipse.org/jetty/downloads.php
* ändra port i start.ini till 9090
* Skapa en ny run configuration för Jetty.
* Skapa en application server med Jetty Home som rotmappen du laddade ner.
* Lägg till följande parametrar under **VM options** (ersätt `<privatlakarportal-path>` med din lokala sökväg till privatlakarportal-projektet)
```
-Dspring.profiles.active=dev
-Dprivatlakarportal.config.file=<privatlakarportal-path>/web/src/main/resources/dev.properties
-Dprivatlakarportal.config.file=<privatlakarportal-path>/web/src/main/resources/dev-credentials.properties
-Dprivatlakarportal.config.file=<privatlakarportal-path>/web/src/main/resources/dev.mailresource.properties

-Xms256m
-Xmx1024m
-XX:PermSize=256m
-XX:MaxPermSize=256m
```
* Se till att jmx.mod är kryssat. Använd den skapade servern.
* Fliken: Deployment. Checka i context-root och välj gradle-waren (exploded)
* Starta konfigurationen!