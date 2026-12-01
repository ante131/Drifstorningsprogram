# Drifstorningsprogram

Offline-verktyg för **anmälan om driftstörning** (Uppvidinge kommun, Samhällsserviceförvaltningen).

## Användning

1. Ladda ner `driftstorning-anmalan.html` och öppna den i en webbläsare (dubbelklicka). Ingen internetanslutning behövs – allt (formulär, mallar och PDF-generator) är inbäddat i filen.
2. Välj mall i rullgardinsmenyn (originalmallen från Word eller den generella mallen).
3. Fyll i formuläret. Utkastet sparas automatiskt i webbläsaren.
4. Klicka **Ladda ner PDF**. Filen döps automatiskt enligt mallens regel: anläggningens namn + datum, t.ex. `anmalan-om-driftstorning_aseda-skola-pannrum_20260311.pdf`.
5. Maila PDF:en till tekniska.avdelningen@uppvidinge.se och döp även mailet till anläggningens namn och datum.

## Byta eller lägga till mall

- **Byt mall:** välj i rullgardinsmenyn högst upp.
- **Egen mall:** klicka *Exportera mall som JSON* för att se formatet, redigera, och importera sedan via *Importera mall (JSON)…*. Egna mallar sparas lokalt i webbläsaren och kan tas bort igen.

## Mallformat (JSON)

```json
{
  "id": "min-mall",
  "name": "Min mall",
  "title": "Anmälan om driftstörning",
  "info": "Valfri informationstext över formuläret",
  "footer": "Text i sidfoten på varje PDF-sida",
  "fileName": "anmalan_{anlaggning}_{datum}",
  "blocks": [
    { "type": "table", "columns": [0.55, 0.45], "rows": [
      [ { "label": "Anläggningens namn", "key": "anlaggning", "type": "text", "required": true } ]
    ]},
    { "type": "heading", "text": "Beskrivning av driftstörningen" },
    { "type": "table", "columns": [1], "rows": [
      [ { "key": "beskrivning", "type": "textarea", "minRows": 6 } ]
    ]}
  ]
}
```

Fälttyper: `text`, `textarea`, `email`, `tel`, `date`, `datetime-local`. `prefill` förifyller ett fält, `readonly` gör det låst (t.ex. förifylld verksamhetsutövare).
