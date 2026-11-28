Knoppen, slider en selectievakje: alle bediening in één vlakke vorm.

- Een knop is een `surface`-vak van 40px met `radius` (2px), zonder rand en met weinig zijwaartse padding. Een actieve tab, een gekozen item of een primaire knop is gevuld `accent` met `on-accent`; icoonknoppen in de kop krijgen nooit een vulling.
- Knoppen in een rij vullen samen de volle regel, elk even breed (`repeat(n, 1fr)`), `control` op één regel met korte labels.
- Selectie is vulling, nooit een rand.
- In een kaart: keuze-tabs, rekenregels, beeld, uitleg, dan de knoppen (Stap +1, Herstel), met `space-4` tussen uitleg en knoppen. Uitleg en rekenregels krijgen de hoogte van de langste variant, zodat de knoppen nooit verspringen. Geen nummers in knoplabels.
- Een slider heeft het label vet links en de waarde in `readout` rechts, een dunne baan van 2px in `muted` en een ronde greep van 20px in `accent`. Eronder een grijze regel (`small`, `muted`) die het waarom uitlegt.
- Een aan/uit-keuze is een selectievakje van 20px links van het label, leeg met een rand van `muted`, aangevinkt gevuld `accent` met een vinkje. De rij is minstens `tap-min` hoog.
- Begin elke groep controls op de linkeras (`space-4`) en laat de linkerrand van de tweede rij exact aansluiten op de eerste.
- Toon focus alleen bij toetsenbord, als solide ring `focus`.
