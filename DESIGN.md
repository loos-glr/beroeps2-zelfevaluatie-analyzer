# DESIGN — Zelfevaluatie BEROEPS2

<!-- impeccable:design-schema 1 -->
**Surface:** `index.html` — één zelfstandige pagina met drie weergaven (Studenten, Werkafspraken, Klas & groepen) en een aparte weergave Exporteren. Werkgereedschap, geen etalage.
**Principe:** to-the-point. Elke term is er een die een docent zelf zou gebruiken, elk signaal toont zijn reden, en elke weergave eindigt in een gesprek of in feedback. Geen metaforen, geen thema.

## Kleur

Neutraal vlak met drie statuskleuren. Een statuskleur betekent altijd hetzelfde en wordt niet voor decoratie gebruikt.

| Token | Waarde | Rol |
|---|---|---|
| `--bg` | `#F4F4F2` | pagina-achtergrond |
| `--surface` | `#FFFFFF` | kaarten, lijst, detailpaneel |
| `--ink` / `--ink2` / `--muted` | `#16181B` / `#3D434A` / `#5F666D` | tekst (muted ≥ 4,5:1 op beide vlakken) |
| `--line` / `--line2` | `#DEDFE1` / `#ECEDEE` | randen / rijscheiding |
| `--act` (+ `-bg`, `-line`) | `#B42318` | actie nodig: werkafspraak te vaag, commits onder de vuistregel |
| `--ask` (+ `-bg`, `-line`) | `#A15C07` | doorvragen: mogelijke overschatting |
| `--ok` (+ `-bg`, `-line`) | `#067647` | in orde: klaar om af te tekenen, afgetekend |
| `--focus` | `#1D4ED8` | focusring |

De AVG-controle van open antwoorden is geen statuskleur: die hoort bij Exporteren en blijft neutraal.

## Typografie

Eén familie: **Archivo**. Monospace (`ui-monospace`) alleen voor codes (`Student_04`, `[PERSOON_VERWIJDERD]`) en het exportvoorbeeld. Geen hoofdletterlabels: labels staan in zinsopbouw.

Schaal: 24 (startkop) · 20 (merk, studentnaam) · 18 (sectiekop) · 16 (kaartkop) · **15 body** · 14 tabel, formulieren, antwoorden · 13 hulptekst en kolomkoppen · **12 ondergrens** (badges, labels). Cijfers in kolommen: `font-variant-numeric: tabular-nums`. Op een digibord moeten namen en signalen op afstand leesbaar zijn; daarom 14–15 voor alles wat de docent aanspreekt.

## Componenten

- **Filterknoppen:** ronde knoppen boven de lijst met het aantal erbij (`Werkafspraak te vaag 4`). Ze zijn tegelijk legenda en filter. Actief = donkere vulling.
- **Badge:** 4px-hoek, gekleurd naar niveau (`act`, `ask`, `ok`, neutraal). Altijd een woordlabel, nooit alleen kleur.
- **Studentenlijst:** één rij per student, kolommen Student · Commits · Issues · Zelfscore CRUD · Signalen · Feedback. Commits onder de vuistregel zijn rood. Geselecteerde rij: lichte vulling plus 3px balk links. Rijen zijn bereikbaar met pijltjestoetsen en J/K.
- **Detailpaneel:** vast naast de lijst (sticky); onder 1100px een paneel dat van rechts inschuift (Esc sluit). Volgorde: Signalen met reden → Feedback → Werkafspraken → Zelfbeeld en bewijs → Open antwoorden. Wat je moet doen staat bovenaan, het bewijs eronder.
- **Feedbackvak:** voorstellen als gestippelde knoppen die tekst invoegen, een vrij tekstveld, "Kopieer feedback" en het vinkje "Afgetekend". Slaat bij elke toetsaanslag op (localStorage) en toont "Opgeslagen hh:mm".
- **Scoretabel:** per vraag het antwoord en vier streepjes (1–4). Geen antwoord is "—", nooit een verzonnen waarde. De rij waar een signaal op rust is oranje.
- **Werkafspraak:** kader met reden in de kop; de vage term is rood onderstreept in de zin.
- **Tabs:** drie weergaven met een teller; Exporteren is een knop in de kop en een aparte weergave met "← Terug".

## Toestanden

Leeg (startscherm met dropzone en demo), demo actief (gele balk, nooit stil), geen resultaten in selectie (uitleg met oplossing), bestandsfout (inline met oorzaak en herstel), opslag geblokkeerd (waarschuwing: kopieer je feedback), namen verbergen aan/uit. Elk bedieningselement heeft hover, focus-visible (2px blauw, 2px offset) en uitgeschakeld.

## Beweging

Alleen functioneel: 150–200ms voor hover, schakelaar, toast en het inschuiven van het detailpaneel; grafieken animeren 350ms. Alles vervalt onder `prefers-reduced-motion`.

## Toegankelijkheid

Tekst ≥ 4,5:1, focus nooit verwijderd, tabel semantisch met `scope="col"` en rijen via toetsenbord, tabs als `tablist` met pijltjestoetsen, voortgangsbalk met `role="progressbar"`, grafieken met `role="img"` en beschrijving. Open antwoorden zijn in "namen verbergen"-modus de gescrubde versie, zodat op het digibord geen namen in vrije tekst verschijnen.

## Nooit

Een metafoor of thema als organiserend idee, jargon dat uitleg nodig heeft, hoofdletterlabels, een statuskleur als decoratie, kleur als enige drager van betekenis, gradient-tekst, glas, emoji als pictogram, een tweede lettertype.
