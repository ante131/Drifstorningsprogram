# Drifstorningsprogram

Offline-verktyg för **anmälan om driftstörning** som följer den godkända Word-mallen
(`Anmälan om driftstörning mall.docx`, Uppvidinge kommun, Samhällsserviceförvaltningen) **exakt**.

## Användning

1. Ladda ner `driftstorning-anmalan.html` och öppna den i en webbläsare (dubbelklicka). Ingen internetanslutning behövs – allt (formulär, mall, logotyp och PDF-generator) är inbäddat i filen.
2. Fyll i formuläret. Utkastet sparas automatiskt i webbläsaren.
3. Klicka **Ladda ner PDF**. Filen döps automatiskt enligt mallens regel – anläggningens namn och datum – plus alltid ett unikt klockslag så att nedladdningar aldrig krockar i cache, t.ex. `aseda-skola_20260311_143022.pdf` (vid samma namn inom samma sekund läggs `-2`, `-3` … till).
4. Maila PDF:en till tekniska.avdelningen@uppvidinge.se och döp även mailet till anläggningens namn och datum (samma regel står i notisen i mallen).

## Vad PDF:en innehåller (samma som mallen)

- Sidhuvud med Uppvidinge kommuns logotyp och `Datum <dagens datum>` högerställt
- Titel: **Anmälan om driftstörning**
- Huvudtabell (2 kolumner): Verksamhetsutövare (förifylld: *Uppvidinge kommun, Samhällsserviceförvaltningen*), Anläggningens, Kontaktperson och uppgiftslämnare, Datum och klockslag för störningen/incidenten, e-post, Telefon
- Rubrik: **Beskrivning av driftstörningen** följt av tabell med raderna: (beskrivning), Orsak, Första insats för att begränsa skada eller olägenhet för människors hälsa och miljö, Eventuell skada orsakad av driftstörningen, Förslag på åtgärd förebyggande/korrigerande, När kommer åtgärd att vara genomförd, Ansvarig för åtgärden
- Notisen ”Glöm inte att gå in på Arkiv…” längst ner, ordagrant
- Grön sidfot med `uppvidinge.se / info@uppvidinge.se / 0474-470 00`

## Byta till en annan godkänd mall – direkt i sidan

Den enda inbyggda mallen är den godkända originalmallen. Nya godkända mallar sköts **direkt i sidan** – helt offline, ingen uppladdning till någon annan tjänst:

1. Klicka **Ladda upp Word/PDF-mall…** och välj en `.docx`- eller `.pdf`-fil. Sidan konverterar filen till mall-JSON automatiskt (docx packas upp direkt i webbläsaren; PDF läses med ett inbäddat pdf.js), sparar mallen i webbläsaren och aktiverar den. Den genererade JSON:en visas samtidigt i redigeraren så du kan granska/justera innan du använder den.
2. Alternativt hanterar du JSON direkt: **Hantera mallar direkt i sidan…** öppnar redigeraren förifylld med aktiv mall; **Kontrollera JSON** validerar, **Spara som ny mall** sparar i localStorage och aktiverar direkt, **Uppdatera vald importerad mall** ändrar en befintlig importerad mall.
3. *Importera mall från JSON-fil* och *Exportera mall som JSON* finns kvar som komplement.

Importerade mallar sparas lokalt i webbläsaren, syns i rullgardinen direkt och kan tas bort igen. Den godkända originalmallen kan inte ändras eller tas bort.

## Mallformat (JSON)

```json
{
  "id": "min-mall",
  "name": "Min godkända mall",
  "title": "Anmälan om driftstörning",
  "logo": "base64-jpeg (valfritt)",
  "headerDate": true,
  "footerBar": { "color": [0.412, 0.573, 0.345], "text": "sidfot" },
  "fileName": "{anlaggning}_{datum}_{tid}",
  "blocks": [
    { "type": "table", "columns": [0.58, 0.42], "rows": [
      [ { "label": "Anläggningens", "key": "anlaggning", "type": "text" } ]
    ]},
    { "type": "heading", "text": "Beskrivning av driftstörningen" },
    { "type": "table", "columns": [1], "rows": [
      [ { "key": "beskrivning", "type": "textarea", "minRows": 8 } ]
    ]},
    { "type": "note", "runs": [ { "text": "Glöm inte", "bold": true }, { "text": " …" } ] }
  ]
}
```

Fälttyper: `text`, `textarea`. `prefill` förifyller ett fält, `readonly` låser det, `minHeightPt` sätter minsta radhöjd i PDF:en. Filnamnsmönstret stöder `{anlaggning}`, `{datum}` (YYYYMMDD) och `{tid}` (HHMMSS, alltid unikt per skapande).
