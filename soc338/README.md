# SOC338 – Lumma Stealer – DLL Side-Loading via Click Fix Phishing (EventID 316)

Genomgång av ett simulerat larm i LetsDefend kring ett nätfiskemejl om gratis Windows 11 Pro (`update@windows-update.site` till `dylan@letsdefend.io`, avsändar-IP `132.232.40.201`) som kopplas till ClickFix och Lumma Stealer, och där undersökningen ledde vidare till värden `172.16.17.216` (`dylan`).

## Steg för steg i utredningen

1. **Larm och mejl:** Jag började med att läsa igenom larmet (`EventID 316`) och mejldetaljerna för att se vad användaren lockats med, vem avsändaren var och hur det hängde ihop med ClickFix och Lumma Stealer.
2. **Loggar och indikatorer:** Därefter sökte jag i loggarna och tittade närmare på kopplade spår som `windows-update.site`, `132.232.40.201` och `overcoatpassably.shop` för att se vad som rörde sig i trafiken.
3. **Värdanalys (`172.16.17.216` / `dylan`):** Jag gick igenom webbläsarhistorik, terminal/aktivitet och processer på värden för att se hur kedjan fortsatte efter själva mejlet.
4. **Isolering och artefakter:** När läget var tydligt isolerade jag `dylan` (containment), la till och rensade artefakter i playbooken och stängde larmet som True Positive (100 %).

## Reflektion

Det här var en bra praktisk övning i en labbmiljö där jag kunde följa en hel kedja från nätfiske till värdaktivitet, isolering och stängning utan att det påverkade någon skarp miljö. Med ClickFix och DLL side-loading är det användaren som drar igång steg eller nedladdningar, så man får leta spår i både kommandon, filändringar och nätverkstrafik, och det påverkar också vad man behöver ha koll på när man tänker kring detektering och vidare sökningar.

Jag har också försökt skriva ner vad som hände och vilka spår som hittades på ett sätt som gör det lätt att dela vidare med andra eller lämna över till kollegor, drift eller incidenthantering om man behöver samverka kring fallet.

## Skärmdumpar (01–09)

- `01`: Larmdetaljer (Alert details)
- `02`: Nätfiskemejl (Email details)
- `03`: Loggsökning (Log management)
- `04–06`: Endpoint-granskning (webbläsarhistorik, terminal/aktivitet, processer)
- `07`: Isolering av värden `dylan` (Contained)
- `08`: Tillagda och rensade artefakter i playbooken
- `09`: Stängt ärende som True Positive med 100 %
