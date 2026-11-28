De sticky kop: titel links, dan in vaste volgorde (tandwiel), (i), weergave-wissel, taal en ◐.

- Zet de kop sticky bovenaan met hoogte `header-h`; de tabbalk (`Tabs`) plakt er direct onder, of staat onderaan het scherm.
- De kop is even breed als de app (640 px): balk en onderlijn over de volle breedte, inhoud met `padding-inline: max(16px, calc((100% - 640px)/2 + 16px))`, rechts 8 px minder. De titel begint op de linkeras van de tekst eronder.
- Geef de titel een belofte, geen tabnamen. Titel 16px semibold op één regel in beide talen; past dat niet naast vier knoppen, dan twee regels (15/18 px). Nooit afkappen met "…".
- Rechts staan maximaal vier knoppen van 36px breed en `tap-min` hoog, met lijn-iconen van 1.75px in `currentColor` (alleen het tandwiel is solide) en zonder rand of vulling, ook niet als ze actief zijn (`aria-expanded`): tandwiel (solide, opent instellingen), (i), weergave-wissel (`aria-pressed`, iets andere icoonkleur, noemt de stand waar je naartoe gaat), taal (korte code, toont de taal waarnaar je wisselt, "EN" in het Nederlands) en ◐.
- (i) en het tandwiel openen elk een gecentreerd modaal venster met gedimde achtergrond (zie README, Infoknop en infoscherm). Geen paneel onder de kop en geen onderschuif. De knop blijft transparant; het open venster toont de stand. Focus gaat bij openen naar ✕ en bij sluiten terug naar de knop.
- Bewaar thema en taal in `localStorage` (in try/catch); het thema stuurt `data-theme`.
