## Validation
Valideringssystemet i web-appen är implementerat för att säkerställa att användaren fyller i alla fält korrekt innan formuläret skickas. Valideringen ger användaren omedelbar feedback och förhindrar inskickning av formuläret om något fält inte uppfyller kraven.

### Feedback
- **Grön kantlinje:** Indikerar att fältet är korrekt ifyllt.
- **Röd kantlinje och felmeddelande:** Indikerar att fältet innehåller ett fel.
- **Tomma fält:** Om ett obligatoriskt fält lämnas tomt, visas ett felmeddelande för att informera användaren om att fältet är obligatoriskt.

### Valideringsregler per fält
Valideringssystemet identifierar och tillämpar specifika regler baserat på name-attributet för varje fält. Genom att kontrollera om name innehåller ett visst ord (t.ex. "Email", "Password" eller "PhoneNumber") kan valideringen aktivera rätt funktion för fältet. Detta sker med hjälp av JavaScript-funktionen .includes(), som säkerställer att alla fält vars namn innehåller en relevant term valideras enligt rätt regler.

**Exempel**
För fält som har name-attribut som innehåller "Email", aktiveras e-postvalidering automatiskt. Detta kan omfatta fält med namn som:
```csharp
public string Email { get; set; } = null!;
public string UserEmail { get; set; } = null!;
public string ContactEmail { get; set; } = null!;
```
Så länge dessa innehåller Email så valideras alla på samma sätt.

***E-postadress***
- **Krav:** Fältet måste innehålla en giltig e-postadress i formatet a@a.se

***Lösenord***
- **Krav:** Minst åtta tecken, inklusive minst en stor bokstav, en liten bokstav, en siffra och ett specialtecken.

***Telefonnummer***
- **Krav:** Exakt 10 siffror.

***Postnummer***
- **Krav:** Exakt 5 siffror.
- **Formatering:** Fylls i automatiskt i formatet XXX XX för enklare läsning.

***Kortnummer***
- **Krav:** Exakt 16 siffror.
- **Formatering:** Fylls automatiskt i formatet XXXX XXXX XXXX XXXX för enklare läsning.

***Utgångsdatum***
- **Krav:** Måste anges i formatet MM/YY.
- **Formatering:** Fylls automatiskt i formatet MM/YY.

***CVV***
- **Krav:** Exakt 3 siffror.

***Checkboxar***
- **Krav:** Måste vara ikryssad för att gå vidare.

### Placering av Valideringskoden
För att valideringen ska fungera korrekt, se till att inkludera följande kod längst ner på sidan, precis före slutet av body-taggen:
```razor
<script defer src="~/js/validation.js"></script>
```

### SCSS för Meddelandevisning
Valideringssystemet har redan anpassad SCSS-styling för att visa feedback direkt till användaren vid fel eller korrekt ifyllda fält. Här är en sammanfattning av de stilar som används:

```scss
.input-validation-error {
    border-bottom-color: #dc3545 !important;
}

.input-validation-success {
    border-bottom-color: #28a745 !important;
}

.field-validation-error {
    color: #dc3545;
    font-size: 12px;
    position: absolute;
    bottom: -18px;
    left: 0;
    width: 100%;
}

.checkbox-group {
    .field-validation-error {
        position: static;
        margin: 0;
        font-size: 12px;
        color: #dc3545;
        display: block;
    }
}
```

### Checkboxar och Validering
För att säkerställa att valideringsmeddelanden visas korrekt för checkboxar, behöver varje checkbox omges av en div med klassnamnet checkbox-group. Detta hjälper till att positionera felmeddelanden korrekt under checkboxen och göra layouten tydligare.
```razor
<div class="checkbox-group">
    <div class="input-group">
        <input asp-for="Form.TermsAndConditions" />
        <label asp-for="Form.TermsAndConditions">
            Jag godkänner <a asp-controller="About" asp-action="Terms">villkoren</a> och <a asp-controller="About" asp-action="Conditions">bestämmelserna</a>.
        </label>
    </div>
    <span asp-validation-for="Form.TermsAndConditions"></span>
</div>
```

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



