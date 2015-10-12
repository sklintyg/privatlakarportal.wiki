Privatläkarportalen innehåller en rad stubbar som simulerar externa tjänster som Privatläkarportalen nyttjar. Följande stubbar finns:

|Stubbe|Aktiveras med|
|---|---|---|
|HSA|hsa-stub|
|Personuppgiftstjänsten|pu-stub|
|Webcert|wc-stub|

##HSA
Privatläkarportalen använder getHospPerson, getHospLastUpdate och handleCertifier i HSA. Dessa implementeras i stubben. 

Följande testbarhetsapier hanteras av HSA stubben när profilen testability-api är aktiverad.



|URL|Metod|Beskrivning|
|---|---|---|
|/hosp/add|POST|Lägger till hospuppgifter|
|/hosp/remove/{id}|DELETE|Tar bort hospuppfiter för personnummeret som anges som id|
|/hosp/update|POST|Kör hospuppdateringsrutinen direkt, denna körs annars normalt var 6e timme|

Hospuppgifterna har detta format:
``
    {
        "personalIdentityNumber": "191212121212",
        "personalPrescriptionCode": "1234567",
        "educationCodes":["educationCode1","educationCode2"],
        "restrictions":["restriction1","restriction2"],
        "restrictionCodes":["restrictionCode1","restrictionCode2"],
        "specialityCodes":["32","74"],
        "specialityNames":["Klinisk fysiologi","Nukleärmedicin"],
        "titleCodes":["LK"],
        "hsaTitles":["Läkare"]
    }

##Personuppgiftstjänsten
Privatläkarportalen använder lookupResidentForFullProfile

Här kan man se vilka person som finns inlagda i stubben. [https://github.com/sklintyg/privatlakarportal/tree/develop/integration/pu-integration/src/main/resources/bootstrap-personer](https://github.com/sklintyg/privatlakarportal/tree/develop/integration/pu-integration/src/main/resources/bootstrap-personer)

##Webcert
GetPrivatePractitionerTerms används för att hämta Webcerts användarvillkor med text,version och datum. Dessa är enbart läsbara, det går inte att godkänna Webcerts avtal i privatläkarportalen.