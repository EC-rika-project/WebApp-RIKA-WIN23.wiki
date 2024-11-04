## Validation


## Toaster
Nu har jag satt upp alla inställningar för att använda toast över hela web-appen. Denna funktion gör det möjligt att visa korta meddelanden till användaren, såsom bekräftelser, felmeddelanden och annan information, som en notifikation högst upp på sidan.

**Sätta ett meddelande i Controllern:**
   - I din Controller, använd `TempData` för att definiera meddelandet och meddelandetypen. Exempel:
     ```csharp
     TempData["Message"] = "Operation successful!";
     TempData["MessageType"] = "success"; // Välj mellan "success", "error", "warning", eller "info"
     ```
- Detta kommer att visas som en toast på samma sida.

     ```csharp
     TempData["Message"] = "Operation successful!";
     TempData["MessageType"] = "success"; // Välj mellan "success", "error", "warning", eller "info"
     return RedirectToAction("SignIn");
     ```
- Detta kommer att visas som en toast på sidan man omdirigeras till.

### Beskrivning av Toast-meddelanden
Toast-meddelanden är korta notifikationer som visas högst upp i mitten av sidan. Dessa meddelanden är tillfälliga och försvinner automatiskt efter några sekunder, men de kan också stängas manuellt med en knapp. Här är de olika typerna av meddelanden och hur de fungerar:

***Success***

- **Färg:** Grön
- **Beskrivning:** Används för att bekräfta att en operation har lyckats. Detta meddelande visar för användaren att allt gick som planerat, till exempel "Ändringarna har sparats!".
- **Exempel:** När en användare sparar ett formulär utan problem eller slutför en uppgift.

***Error***

- **Färg:** Röd
- **Beskrivning:** Används när ett fel har inträffat. Detta meddelande informerar användaren om att något gick fel, och det kan finnas ett problem som behöver åtgärdas, till exempel "Ett fel uppstod. Försök igen senare."
- **Exempel:** Om en användare inte kan spara ett formulär på grund av ett serverfel.

***Warning***

- **Färg:** Gul
- **Beskrivning:** Används för att varna användaren om en situation som kan kräva uppmärksamhet. Det är inte ett kritiskt fel, men användaren bör vara medveten om varningen, till exempel "Din session går ut snart."
- **Exempel:** När användarens inloggningssession är på väg att löpa ut och de kan behöva logga in igen.

***Info***

- **Färg:** Blå
- **Beskrivning:** Används för att ge användaren generell information som inte kräver åtgärd. Detta meddelande är av informativ karaktär, till exempel "Nya uppdateringar är tillgängliga."
- **Exempel:** När det finns nya funktioner eller uppdateringar som användaren bör känna till.

### Så här fungerar Toast-meddelandena

- **Position:** Meddelandena visas högst upp i mitten av sidan.
- **Varaktighet:** Varje meddelande visas i cirka 5 sekunder som standard innan det försvinner automatiskt. Tiden kan justeras vid behov.
- **Stäng-knapp:** Användaren kan manuellt stänga toast-meddelandet innan det försvinner automatiskt genom att klicka på en stäng-knapp.
- **Funktion:** Toast-meddelandena används för att ge snabb feedback till användaren utan att störa deras arbetsflöde. De försvinner automatiskt, vilket gör dem idealiska för tillfällig information.



