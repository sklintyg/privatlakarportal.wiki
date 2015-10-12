Dessa testbarhets api:er aktiveras med profilen testability-api och används främst av Fitnesse.

Samtliga url:er börjar på /api/test/

|URL|Metod|Beskrivning|
|---|---|---|
|registration/{id}|GET|Hämtar en privatläkares registrering i json format|
|registration/remove/{id}|DELETE|Tar bort en privatläkare|
|registration/setname/{id}|POST|Ändrar namn för en privatläkare|
|registration/setregistrationdate/{id}|POST|Ändrar registreringsdatumet för en privatläkare|
|cleanup/trigger|POST|Kör rensning av privatläkare som är äldre än 12 månader. Denna körs normalt en gång per dag.|
|webcert/validatePrivatePractitioner/{id}|POST|Kör validatePrivatePractitionerByPersonId och returnerar resultatet|

Det finns även testbarhets api kopplat till HSA-stubben som beskrivs under [[Stubbar|Stubbar]].