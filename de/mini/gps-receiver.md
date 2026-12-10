---
title: GPS-Empfang und der Informationsbildschirm GPS
product: Hectare Mini
language: de
firmware: 2.2.8
url: https://docs.agriwelt.com/de/mini/gps-receiver.html
---

# GPS-Empfang und der Informationsbildschirm GPS

Wie der Hectare Mini die Fahrgeschwindigkeit aus seinem eingebauten GPS-Empfänger nimmt, was die Farbe des Satellitensymbols bedeutet und wie Sie den Informationsbildschirm GPS lesen.

Im Panel ist ein GPS-Empfänger eingebaut. Er liefert die Fahrgeschwindigkeit dort, wo die Drillmaschine keinen Rad- oder Radarsensor hat, oder zusätzlich zu einem. Solange der Empfänger eine gültige Ortung hat, kommt die Geschwindigkeit vom GPS. Was beim Verlust der Ortung geschieht, hängt davon ab, ob ein Radsensor angeschlossen ist, und von der Firmware-Version — siehe [Radsensor und GPS zusammen](#wheel-sensor-and-gps-together).

Eingeschaltet wird der Empfänger über den Profilpunkt **GPS**: **UBX** für den eingebauten Empfänger (die normale Einstellung) oder **NMEA**; **„Nein“** schaltet ihn aus und blendet das Satellitensymbol aus.

> **WICHTIG**
>
> **GPS braucht einen Geschwindigkeitssensor im Profil.** Ohne ihn springt der Punkt **GPS** beim Speichern des Profils auf **„Nein“** zurück. An einer Drillmaschine ohne Antriebsrad genügt es, **„Geschw.“** auf **„Bedienpanel“** zu stellen, ohne dort einen Sensor anzuschließen — das belegt keinen Platz im Sensornetz. Geht dann das GPS-Signal verloren, zeigt das Panel keine Fahrgeschwindigkeit an, bis der Empfang zurückkehrt.

## Radsensor und GPS zusammen {#wheel-sensor-and-gps-together}

Zwei Punkte des [Profils](profile.md) bestimmen, woher die Fahrgeschwindigkeit kommt; sie werden getrennt eingestellt. **„Geschw.“** sagt, ob ein Radsensor angeschlossen ist und wo. **„GPS“** schaltet den eingebauten Empfänger ein. **„Bedienpanel“** unter **„Geschw.“** bedeutet den Geschwindigkeitseingang des Hectare Mini selbst.

| **Die Maschine hat** | **„Geschw.“** | **„GPS“** | **Die Geschwindigkeit kommt von** |
| --- | --- | --- | --- |
| Einen Radsensor, GPS nicht gewünscht | **„Bedienpanel“** | **„Nein“** | Dem Radsensor. |
| Keinen Radsensor | **„Bedienpanel“**, am Geschwindigkeitseingang nichts angeschlossen | **„UBX“** | Nur vom GPS. |
| Einen Radsensor und GPS | **„Bedienpanel“** | **„UBX“** | Vom GPS; der Radsensor ist die Reserve. |

Eine simulierte Geschwindigkeit — **„Simulation,km/h“** des [Geschwindigkeitssensors](speed-sensor.md#imitation) — hat Vorrang vor beiden.

### Wenn die Satelliten verloren gehen {#when-the-satellites-are-lost}

**Ab Firmware 2.2.10** wechselt das Panel von selbst auf den Radsensor:

| **Was geschieht** | **Die Geschwindigkeit kommt von** | **Was Sie sehen** |
| --- | --- | --- |
| Der Empfänger hat eine gültige Ortung. | GPS | Das Satellitensymbol mit der Zahl der Satelliten. |
| 2 Sekunden lang keine Ortung — Störsender, Wald, Halle — oder der Empfänger schweigt. | Radsensor | Das Satellitensymbol ist rot. Während der Aussaat erscheint der Alarm **„Arbeit ohne GPS-Signal!“**, einmal je Ausfall — [Alarme des Geschwindigkeitssensors](alarms-speed-sensor.md#working-without-gps-signal). |
| Die Ortung hält wieder 3 Sekunden lang. | Wieder GPS | Der Alarm verschwindet von selbst. |

Die zwei kurzen Wartezeiten verhindern, dass ein flackerndes Signal die Geschwindigkeit hin- und herschaltet. Weg und Fläche werden beim Wechsel nicht doppelt gezählt.

An einer Maschine **ohne Radsensor** gibt es nichts, worauf gewechselt werden kann: Das Panel zeigt keine Fahrgeschwindigkeit, bis die Satelliten zurück sind. Der Alarm erscheint nicht; das rote Satellitensymbol und die Reihenalarme zeigen den Ausfall.

**In Firmware bis 2.2.9** übernimmt der Radsensor nur, wenn der Empfänger ganz verstummt. Antwortet der Empfänger, hat aber keine Ortung, ist die Geschwindigkeit 0, obwohl sich das Rad dreht, und es erscheint keine Meldung — nur das rote Satellitensymbol.

> **TIPP**
>
> Wo der GPS-Empfang unzuverlässig ist — Störsender, Felder am Wald —, bauen Sie einen Radsensor an und schalten Sie beides ein. Das GPS misst, der Radsensor ist die Reserve, und die Aussaat bleibt nicht stehen.

## Das Satellitensymbol {#the-satellite-icon}

Das Symbol steht am rechten Rand des Startbildschirms, mit der Zahl der genutzten Satelliten in seiner unteren rechten Ecke.

![Das Satellitensymbol in seinen Zuständen: Empfänger stumm, keine Ortung, 3, 6 und 12 Satelliten.](figures/gps-satellite-icon)

| **Farbe** | **Bedeutung** |
| --- | --- |
| Rot | Der Empfänger antwortet nicht oder antwortet ohne gültige Ortung — normal in Räumen und gleich nach dem Einschalten. Solange der Empfänger schweigt, wird die Zahl nicht angezeigt. |
| Grau | Gültige Ortung, weniger als 5 Satelliten. |
| Gelb | Gültige Ortung, 5 bis 7 Satelliten. |
| Grau | Gültige Ortung, 8 Satelliten oder mehr. Die beiden grauen Zustände unterscheiden sich nur durch die Zahl. |

## Der Informationsbildschirm {#the-information-screen}

Zum Öffnen halten Sie auf dem Startbildschirm **„MENU“** gedrückt, wählen mit **„UP“** / **„DOWN“** das Satellitensymbol und drücken **„MENU“**.

::: {.anatomy fig="gps-information-screen"}
1. **„GPS-Signal:“** **„Ja“**, wenn der Empfänger antwortet, sonst **„Nein“**.
2. **Satelliten** — die Zahl der gesehenen und die Zahl der in der Ortung genutzten.
3. **Geschwindigkeit** — die Geschwindigkeit, wie die Aussaat sie verwendet. Unter 0,5 km/h zeigt sie 0 km/h, damit eine stehende Drillmaschine keine Fläche zählt.
4. **raw** — die ungefilterte Geschwindigkeit und ob die Ortung gültig ist.
5. **UTC** — Datum und Uhrzeit vom Empfänger; Nullen vor der ersten gültigen Ortung.
6. **Empfangszähler.** Bei **NMEA**: empfangene Bytes, gültige Sätze, Prüfsummenfehler und die gefundene Baudrate; bei **UBX**: Bytes, Rahmen und Fehler.
7. **ring drop** — im Empfangspuffer verlorene Bytes. Eine steigende Zahl heißt, dass die Verbindung zum Empfänger gestört ist.
8. **BACK** verlässt den Bildschirm.

Der Informationsbildschirm GPS mit auf NMEA gestelltem Empfänger, am Prüfstand.
:::

Der Bildschirm zeigt nur an; nichts darauf lässt sich ändern, und ein Zugangscode ist nicht nötig.
