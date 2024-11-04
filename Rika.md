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

### Exempel på Meddelandetyper
Här är exempel på olika typer av meddelanden som kan visas med toast:

- **Success (Framgång):** När en operation lyckas, t.ex. "Ändringarna har sparats!"
- **Error (Fel):** När ett fel inträffar, t.ex. "Ett fel uppstod. Försök igen senare."
- **Warning (Varning):** När något behöver uppmärksammas, t.ex. "Din session går ut snart."
- **Info (Information):** För att informera användaren, t.ex. "Nya uppdateringar är tillgängliga."



