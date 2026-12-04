# Anhalteweg-Simulator

Eine kleine, responsive Lernsimulation zum Vergleich von Anhaltewegen für Pkw, Motorräder und Lkw.

## Starten

`index.html` im Browser öffnen. Es werden keine zusätzlichen Pakete oder ein Build-Schritt benötigt.

## Bedienung

- Geschwindigkeit per Schieberegler einstellen (20–130 km/h).
- Reaktionszeit verändern (0,5–2,5 Sekunden).
- Trockene, nasse oder glatte Straße auswählen.
- Anhalteweg, Reaktionsweg und Bremsweg in der Draufsicht und im Vergleich ablesen.

## Modell und Grenzen

Die Simulation berechnet den Reaktionsweg als `v × t` und den Bremsweg als `v² ÷ (2 × a)`. Für die unterschiedlichen Fahrzeugklassen werden vereinfachte Bremsverzögerungen angesetzt und abhängig von der Straßenoberfläche skaliert. Das sind Näherungswerte für den Unterricht und keine Vorhersage realer Bremsleistungen. Tatsächliche Werte hängen unter anderem von Reifen, Beladung, Zustand der Bremsen, Gefälle und Wetter ab.
