# Trabant

**Tiny Wings** mit Planeten, im Druck-Look von Trabant: Ein Komet rutscht über eine endlose Kette aus Planeten. Jeder Hügel ist die Kuppe eines Planeten. Die Reise führt von der Sonne bis zum Rand des beobachtbaren Universums und danach ohne Ende weiter ins Unbekannte.

## Steuerung
- **Halten:** Der Komet wird schwer und saust den Planeten hinab.
- **Loslassen vor der Kuppe:** Er hebt ab und fliegt mit dem gesammelten Tempo zum nächsten Planeten.
- **Flach auf einem Abhang landen** = Perfekt, das gibt Tempo. Wer zu steil oder bergauf landet, wird gebremst („Holprig“).
- Drei perfekte Landungen in Folge = **Fieber**: 5 s doppelte Punkte und mehr Tempo.
- **Sternenstaub** über den Kuppen gibt Punkte, **Hoch hinaus** (weit über der Kuppe) gibt 30 Punkte.
- Das **Licht** läuft ab wie die Sonne bei Tiny Wings. Jedes erreichte Ziel bringt Licht für die nächste Strecke. Ist es aus, gleitet der Komet aus, und der Flug endet bei der nächsten Landung.

## Die Welt
Die Welt ist eine unendliche Kette aus Planeten-Hügeln, die beim Fliegen entsteht. Zwischen zwei Zielen liegen kleinere Hügel, zum Beispiel Kleinkörper, Sterne, Nebel oder Galaxien. Das Ziel selbst ist ein großer Planet mit Fahne und Namen und ragt etwas höher auf.

### Teil 1: echte Ziele, echte Entfernungen
| Ziel | Entfernung |
|---|---|
| Merkur … Neptun (Asteroidengürtel vor Jupiter) | 58 Mio. km … 4,52 Mrd. km |
| Pluto (Kuipergürtel, New Horizons 2015) | 5,9 Mrd. km |
| Heliopause (Voyager 1, 2012) | 18 Mrd. km |
| Proxima Centauri b | 4,2 Lichtjahre |
| TRAPPIST-1 | 41 Lichtjahre |
| Orionnebel | 1.344 Lichtjahre |
| Sagittarius A* | 27.000 Lichtjahre |
| Große Magellansche Wolke | 160.000 Lichtjahre |
| Andromeda | 2,5 Mio. Lichtjahre |
| JADES-GS-z14-0 (JWST 2024) | 13,4 Mrd. Lichtjahre Lichtweg |
| Kosmische Hintergrundstrahlung | 13,8 Mrd. Lichtjahre |

- **Größe:** Die Planeten sind so groß wie in echt, logarithmisch umgerechnet. Jupiter ist ein riesiger Hügel, Merkur und Pluto sind kleine.
- **Abstand:** Die Zahl der kleinen Hügel bis zum nächsten Ziel wächst mit den Zehnerpotenzen der echten Entfernung. Innerhalb des Sonnensystems ist es meist einer, vor Proxima Centauri und JADES sind es sechs.

### Teil 2: endlos ins Unbekannte
Hinter der Hintergrundstrahlung geht es in Gebieten zu je 4 Zielen weiter. Jedes Gebiet hat eigene Druckfarben, eigenes Gelände und eine eigene Schwerkraft:

| Gebiet | Gelände |
|---|---|
| Sternhaufen | kleine, schnelle Hügel |
| Nebelmeer | weite Hügel, schwache Schwerkraft (×0,8) |
| Schwarze Löcher | starke Schwerkraft (×1,25), tiefe Täler |
| Fremde Welten | Planeten aller Größen |
| Galaxienhaufen | riesige Hügel, lange Flüge |
| Planetensysteme | viele kleine Welten |

Die Reihenfolge der Gebiete beginnt bei jedem Flug an einer zufälligen Stelle. Diese Ziele sind erfunden (z. B. „Nebel 3 · Sektor 4“).

**Es wird langsam schwerer:** Die Täler werden tiefer und die Kuppen unregelmäßiger, der Rhythmus wird also schwerer zu treffen. Jeder Hügel bringt weniger Licht: anfangs 1,2 s, später nur noch 0,6 s.

## Technik
Eine Datei (`index.html`), läuft offline im Handy-Browser. Vollbild beim ersten Tipp, kein Zoom/Pull-to-Refresh, Pause beim App-Wechsel, Vibration, Bestwert bleibt auf dem Gerät.

Die Stellschrauben stehen oben im Skript:
- `G`, `G_HOLD`: Schwerkraft normal und beim Halten
- `START_V`, `MIN_V`, `MAX_V`: Tempo zu Beginn, Mindest- und Höchsttempo
- `PERFECT`, `FEVER_CHAIN`, `FEVER_T`: perfekte Landung und Fieber
- `LIGHT_START`: Licht zu Beginn
- `FILLET`: Rundung der Täler
- `SKY`: Höhe für „Hoch hinaus“
- Die Schwierigkeit steht in `diff` und `lightPerHill`, das Gelände der Gebiete in `THEMES`.
