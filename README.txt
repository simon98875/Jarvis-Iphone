JARVIS – iPhone Web-App (erste Basisversion)

WICHTIG:
- Noch kein vollwertiges KI-Modell integriert. Die App hat ein lokales Befehls-/Notizsystem.
- Sprachausgabe nutzt die im iPhone-Browser verfügbare deutsche Systemstimme.
- Direkte Mikrofon-Erkennung ist in iOS-Safari nicht zuverlässig verfügbar. Nutze bei Bedarf die Diktierfunktion der iPhone-Tastatur.
- Erinnerungen liegen in localStorage dieses Safari-Profils. Website-Daten löschen kann sie entfernen.
- Die Web-App muss über eine HTTPS-Adresse veröffentlicht werden, bevor „Zum Home-Bildschirm“ zuverlässig als App funktioniert.

Installation auf dem iPhone:
1. Lade das ZIP in die Dateien-App.
2. Zum Veröffentlichen muss der Projektordner bei einem Hosting-Anbieter hochgeladen werden (z. B. GitHub Pages oder Netlify). Das geht über Safari, ist aber ein zusätzlicher Einrichtungsschritt.
3. Öffne anschließend die HTTPS-Adresse in Safari.
4. Tippe auf Teilen > Zum Home-Bildschirm > Hinzufügen.

Test:
- Schreibe: „Merk dir, mein Künstlername ist Novexx.“
- Frage: „Was weißt du über mich?“
- Unter LANGZEITGEDÄCHTNIS kannst du Einträge einzeln löschen.

Diese Version ist ein Startgerüst und wurde nicht auf einem iPhone-Buildsystem kompiliert; als Web-App ist sie für aktuelle mobile Browser ausgelegt.
