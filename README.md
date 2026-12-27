# Konzeptstudie: Fehlererkennung beim Wafer-Greifen im Track-Tool

Was passiert, wenn der Greifer in einem Wafer-Track-Tool nicht richtig positioniert ist, und wie lässt sich das erkennen, bevor ein Wafer Schaden nimmt?

**[Zur vollständigen Studie (PDF)](Konzeptstudie.pdf)**

![3D-Prinzipskizze der Positionsmessung am Greifer mit drei Triangulationssensoren](abbildungen/abb5-messprinzip.png)

## Hintergrund

Anlass war ein [Video von Branch Education](https://www.youtube.com/watch?v=B2482h_TNwg) über die EUV-Fertigung, in dem Error Handling nicht vorkommt. Aus Interesse habe ich den Ablauf selbst modelliert und mir Gedanken über mögliche Fehlerfälle gemacht.

## Inhalt

- **Ablauf:** Zustandsübergangsdiagramme für [Wafer](abbildungen/abb1-wafer.png) und [Greifer](abbildungen/abb4-greifer.png), einschließlich der Fehlerfälle
- **Ursachenanalyse:** Steuerung, Temperatur, Waferform und Verschleiß, bewertet nach Bedeutung, Auftretens- und Entdeckungswahrscheinlichkeit
- **Auswertung:** Datenmatrix, die Messwerte möglichen Ursachen und Reaktionen zuordnet
- **Messkonzept:** Drei senkrecht zueinander stehende Triangulationssensoren erfassen die Position des Greifers und vergleichen sie mit gespeicherten Sollwerten

## Grenzen

Das Konzept beruht in vielen Punkten auf Annahmen und auf dem genannten Video. Wie die Abläufe in realen Anlagen umgesetzt sind, ist mir nicht bekannt. Das Messkonzept erfasst außerdem keine Verkippung oder Drehung des Greifers.

## Dateien

- `Konzeptstudie.pdf`: die fertige Studie
- `Konzeptstudie.odt`: bearbeitbare Fassung (LibreOffice)
- `abbildungen/`: ausgewählte Abbildungen
