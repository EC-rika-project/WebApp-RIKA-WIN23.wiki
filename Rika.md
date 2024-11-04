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




