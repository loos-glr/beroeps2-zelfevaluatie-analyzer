# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primaire gebruiker: de BEROEPS2-docent van het Grafisch Lyceum Rotterdam (GLR), die na de inleverdeadline van periode 2 de Microsoft Forms-zelfevaluatie van de klas ophaalt en op zijn eigen laptop verwerkt — aan het bureau tijdens het iMac-checkmoment en op het digibord voor de klas. Gemaakt voor eigen gebruik; wordt met collega-BEROEPS2-docenten gedeeld zodra het in de praktijk werkt. Voorlopig zijn docenten de enige gebruikers; studenten zijn de databron, niet de doelgroep van de interface.

Kernopdracht van die gebruiker: per student en per projectgroep in één oogopslag zien wie afgetekend kan worden, wie zichzelf mogelijk overschat en welke werkafspraken te vaag zijn — daarna per student gerichte feedback vastleggen en die direct kunnen kopiëren naar Teams of een beoordelingstool. Daarnaast de open antwoorden AVG-veilig klaarzetten voor verdere analyse (LLM of statistiek).

## Product Purpose

De analyzer zet een Microsoft Forms-export (.xlsx/.xls/.csv) van de BEROEPS2-zelfevaluatie om in een gespreksklaar docentdashboard: een studentenlijst met signalen (werkafspraak te vaag, mogelijke overschatting, klaar om af te tekenen) en de reden erbij, een feedbackvak per student, validatie van Als-Dan-werkafspraken, klas- en groepsinzichten, en een geanonimiseerde export. Alle berekeningen gebeuren in de browser; het bestand verlaat de computer niet.

Succes betekent: de docent loopt met onderbouwde feedback en de juiste studenten de les in zonder eerst handmatig door ~28 formulieren te spitten, heeft de feedback per student bewaard en kopieerbaar, en kan reflectieteksten delen met een LLM of statistiektool zonder persoonsgegevens te lekken.

## Positioning

De combinatie die een Forms-resultatenoverzicht of een online enquêtetool niet levert:

- 100% lokale verwerking — geen upload, geen account, geen serveropslag van studentdata;
- pedagogische duiding in plaats van alleen frequenties — zelfscore tegenover commits en AI-gebruik met de reden zichtbaar, verboden vage termen in werkafspraken, kantelmoment per projectweek;
- feedback vastleggen waar de signalen staan: voorstellen per signaal, bewaard in de browser, kopieerbaar als tekst of tabel;
- een controleerbare PII-scrubber met handmatige correctiestap en een lokaal pseudoniem-sleutelbestand.

## Operating Context

- Vak BEROEPS2 met een eigen Forms-vragenlijst (V1–V34); in de praktijk rond 28 studenten in 8 projectgroepen, maar aantal studenten en groepen verschilt per cohort en periode.
- Data komt binnen als Microsoft Forms/Teams-export in .xlsx, .xls of .csv.
- Gebruiksmomenten: studenten die klaar zijn om af te tekenen direct aftekenen, het iMac-checkmoment (doorvragen bij mogelijke overschatting), werkafspraken op fysieke kaarten die aan het bureau herschreven worden, en klassikale terugkoppeling op het digibord.
- Op het digibord gaat "Namen verbergen" aan zodat namen (ook in vrije tekst) niet in beeld komen; exporteren van geanonimiseerde data gebeurt pas na (handmatige) controle van de open antwoorden.
- Werktaal van interface, copy en export is Nederlands.

## Capabilities and Constraints

Bevestigd:

- Harde eis: leerlingdata wordt uitsluitend in de browser verwerkt; geen netwerk-upload en geen serveropslag van studentdata (AVG-eis).
- Hosting met inloggen is op termijn toegestaan als distributievorm, zolang die AVG-eis overeind blijft. Nu is de analyzer één zelfstandig HTML-bestand dat zonder installatie lokaal draait.
- Kolommen worden herkend op vraagnummer en trefwoord, zodat een gewijzigde Forms-vragenlijst of klasgrootte opgevangen kan worden; niets mag stilzwijgend 28 studenten of 8 groepen aannemen.
- Functionaliteit: studentenlijst met signalen en filters, detailpaneel met zelfbeeld tegenover bewijs (zelfscores V4–V7, begrip V9–V13, commits, issues, AI-gebruik), feedback per student met voorstellen en "Afgetekend", feedback kopiëren (tekst per student, tabel voor de hele klas) en als CSV, werkafspraak-validator op verboden vage termen en minimumlengte, grafieken over hulpvragen/kantelmoment/knelpunten, groepsoverzicht, anonimiseren met handmatige controle, export als LLM-prompt/JSON/CSV (knop Exporteren) en een lokaal sleutelbestand.
- Feedback wordt bewaard in `localStorage` van deze browser (sleutel is een hash van e-mail of naam, geen naam in de opslag) en verlaat de computer niet. Wissen kan via Exporteren.
- Ontbrekende antwoorden blijven leeg ("—") en tellen niet mee in gemiddelden; er wordt geen standaardwaarde verzonnen.
- Drempelwaarden en regels (zoals minder dan 4 commits, minimaal 10 woorden, 7 commits voor "klaar om af te tekenen", de lijst verboden termen) zijn docentgekozen vuistregels, geen gevalideerde normen. Ze staan in één constante (`RULES`) en zichtbaar in de voettekst.

Open beslissingen:

- Of en wanneer de analyzer gehost wordt met inloggen, en met welke identiteitsvoorziening.
- Of de analyzer generiek moet worden voor andere GLR-vakken; nu expliciet BEROEPS2.
- Of drempelwaarden per cohort of periode instelbaar moeten worden.

## Brand Commitments

- Naam en herkomst: "BEROEPS2" en Grafisch Lyceum Rotterdam (GLR) staan expliciet in titel en header. Toon: gewone onderwijstaal, geen metaforen of thema (de eerdere "Drukproef"-identiteit is bewust vervallen).
- De claim "100% Lokaal & AVG-Proof" is een belofte die de implementatie moet blijven waarmaken; copy mag die niet verruimen of verzwakken zonder productbesluit.
- Geen vastgelegde visuele identiteit, kleuren of typografie vanuit de opdrachtgever.

## Evidence on Hand

- Ingebouwde demo-dataset van 28 studenten (functie `loadDemoData`) — realistische maar synthetische data, geen echte studentgegevens; mag niet als bewijs, benchmark of klantcase worden gepresenteerd.
- Eén werkende implementatie: `index.html`. Eerdere versies staan als back-up in `beroeps2_analyzer.drukproef-versie.html` en `beroeps2_avg_proof_forms_analyzer.vorige-versie.html`.
- Ontbreekt: echte ingevulde Forms-exports, klasresultaten, docenttestimonials en onderzoek dat de drempelwaarden onderbouwt. Toekomstig werk mag die niet verzinnen.

## Product Principles

1. Lokale verwerking is niet onderhandelbaar: elke functie moet werken zonder dat studentdata de browser verlaat.
2. De docent blijft de baas over anonimisering: automatische scrubbing krijgt altijd een controleerbare, handmatige correctiestap.
3. Inzicht boven optelling: elke grafiek of signaal moet een gesprek, feedback of een aftekenbeslissing opleveren, en toont zijn reden.
4. Vuistregels zijn zichtbaar als vuistregel, niet als objectief oordeel.
5. Deelbaarheid is een producteis: de kernanalyse werkt zonder installatie, account of server.

## Accessibility & Inclusion

Geen formeel toegankelijkheidsniveau vastgesteld (open beslissing). Wel praktijkelsen uit de context: leesbaar op een digibord/projector op afstand, en privacyveilig voordat namen in beeld komen.
