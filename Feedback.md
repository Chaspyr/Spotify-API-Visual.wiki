Voor het testen van mijn applicatie heb ik mijn broertje en een vriend van me gevraagd om te testen, hier kwamen de volgende feedback punten uit:

***

- _**Het kunnen aanpassen van de image naar een eigen keuze**_

In het begin was het alleen maar mogelijk om te kunnen kiezen tussen 3 afbeeldingen en ze wouden meer vrijheid in wat voor achtergrond ze kunnen toepassen bij hun eigen poster. Ik heb dit aangepakt en een optie tot het invullen van een eigen afbeelding ingebouwd.

<img style="width: 100%" alt="image" src="https://github.com/user-attachments/assets/3244599a-289f-4e3b-ba21-4be49390d778" />

***

- _**Er kunnen geen custom afbeeldingen gezien worden wanneer je de poster download**_

Bij standaard staat html2canvas dus niet toe dat er afbeeldingen van andere server mee genomen worden in het downloaden van de poster. Dit is een configuratie waar in useCORS aangezet moest worden.

<img height="400" alt="screenshot" src="https://github.com/user-attachments/assets/31bf6717-e373-4579-aaba-09c9030f4a8b" />

***

- _**Er zit een wit randje bij het downloaden van mijn poster**_

Bij het downloaden van een poster zit er rechts en onder een kleine wit randje die niet bij de poster hoort. De library geeft als standaard een witte achtergrond mee. Deze heb ik transparant gemaakt.

<img height="400" alt="image" src="https://github.com/user-attachments/assets/34970413-7b5e-475e-9e95-1c16ade57a47" />

***

- _**De applicatie is totaal niet responsive op mobiel**_
Ik was inderdaad bij het maken gelijk in de code gedoken en heb toen niet gedacht aan meerdere schermen, na een kleine overhaul door de CSS heen heb ik dit allemaal netjes om gezet en toont het nu netjes op mobiel.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/42db5ba6-edef-41e6-a6b1-765294e92da7" />

***

**Volgende pagina:** [Bronnen](https://github.com/casperdennijs/Spotify-API-Visual/wiki/Bronnen)