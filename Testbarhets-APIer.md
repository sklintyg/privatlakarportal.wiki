Dessa testbarhets api:er aktiveras med profilen testability-api och används främst av Fitnesse.

|URL|Metod|Beskrivning
|---|---|---|
|/api/test/registration/{id}|GET|Hämtar en privatläkares registrering i json format|
|/api/test/registration/remove/{id}|DELETE|Tar bort en privatläkare|
|/api/test/registration/setname/{id}|POST|Ändrar namn för en privatläkare|
|/api/test/registration/setregistrationdate/{id}|POST|Ändrar registreringsdatumet för en privatläkare|
|/api/test/cleanup/trigger|POST|Kör rensning av privatläkare som är äldre än 12 månader. Denna körs normalt en gång per dag.|
|/api/test/webcert/validatePrivatePractitioner/{id}|POST|Kör validatePrivatePractitionerByPersonId och returnerar resultatet|

Det finns även testbarhets api kopplat till HSA-stubben som beskrivs under [[Stubbar|Stubbar]].