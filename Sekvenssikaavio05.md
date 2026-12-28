# SPA-sovelluksen avaaminen

Kaavio kuvaa, mitä tapahtuu, kun käyttäjä menee osoitteeseen https://studies.cs.helsinki.fi/exampleapp/spa.

```mermaid
sequenceDiagram
    participant selain
    participant palvelin

    selain->>palvelin: GET https://studies.cs.helsinki.fi/exampleapp/spa
    activate palvelin
    palvelin-->>selain: HTML-dokumentti
    deactivate palvelin

    selain->>palvelin: GET https://studies.cs.helsinki.fi/exampleapp/main.css
    activate palvelin
    palvelin-->>selain: CSS-tyylitiedosto
    deactivate palvelin

    selain->>palvelin: GET https://studies.cs.helsinki.fi/exampleapp/spa.js
    activate palvelin
    palvelin-->>selain: JavaScript-tiedosto
    deactivate palvelin

    Note right of selain: Selain suorittaa SPA:n JavaScript-koodin

    selain->>palvelin: GET https://studies.cs.helsinki.fi/exampleapp/data.json
    activate palvelin
    palvelin-->>selain: JSON-muotoiset muistiinpanot
    deactivate palvelin

    Note right of selain: JavaScript näyttää muistiinpanot sivulla
```

## Tapahtumien kulku

1. Selain pyytää palvelimelta SPA-sivun osoitteesta `/exampleapp/spa`.
2. Palvelin palauttaa HTML-dokumentin.
3. Selain hakee sivun tarvitsemat CSS- ja JavaScript-tiedostot.
4. Selain suorittaa SPA:n JavaScript-koodin, joka hakee muistiinpanot osoitteesta `/exampleapp/data.json`.
5. Palvelin palauttaa muistiinpanot JSON-muodossa.
6. JavaScript näyttää muistiinpanot sivulla ilman, että niitä haetaan HTML-dokumentin mukana.
