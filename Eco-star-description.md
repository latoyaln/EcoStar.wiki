Je bent gevraagd een programma te schrijven dat sterren aan steden toekent op basis van hoe milieuvriendelijk ze zijn.

Je beoordeelt een stad op de volgende milieucriteria:

dieselauto’s verboden: ja
afvalscheiding: ja
natuurgebied: meer dan 25%
De stad krijgt een ster per gehaald criterium.

De milieucriteria van een stad kunnen worden meegegeven als commandline argumenten.

Je kan aannemen dat deze argumenten alleen de volgende mogelijke waarden hebben:

dieselauto’s verboden: ja/nee
afvalscheiding: ja/nee
natuurgebied: 0-100%

---
Schrijf een script dat bepaalt hoeveel sterren de stad krijgt.
Als een stad 3 sterren heeft, log dan Het is een milieuvriendelijke stad . Als de stad 0 sterren heeft, log dan De stad moet omgevormd worden . Log in alle andere gevallen, De stad heeft nog {x} ster(ren) nodig om milieuvriendelijk te zijn , waar {x} het aantal sterren is dat de stad nog nodig heeft.