---
layout: post
title: "Mehrfachantworten im Moodle-Test mit Hinweisen und Feedback"
date: 2026-12-11T19:00:00
image: "/assets/images/2026-12-11_quiz-feedback-super.svg"
categories:
  - Moodle
---

**Mehrere Versuche pro Frage sind im Moodle-Test schnell eingestellt. Wirklich hilfreich werden sie aber erst, wenn Lernende nach jedem Versuch eine verständliche Rückmeldung erhalten – und am Ende den Lösungsweg sehen. Das ByCS-Tutorial beschreibt die technische Grundlage. Ich zeige, wie ich daraus einen Übungstest mit visueller Rückmeldung, Hinweisen und Lösungsanzeige baue – und wo das Verfahren an Grenzen stößt.**

### Die Grundlage: Mehrfachbeantwortung im Test

Das [ByCS-Tutorial](https://www.bycs.de/hilfe-und-tutorials/lernplattform/test-mehrfachversuche-mit-hinweisen-und-loesungsanzeige-einrichten/index.html) erklärt, wie man in der Aktivität **Test** über das **Frageverhalten** mehrere Bearbeitungsversuche zulässt. Die Anzahl der Versuche ergibt sich aus der Anzahl der Hinweise: **zwei Hinweise bedeuten drei Versuche**. Nach dem letzten falschen Versuch soll die richtige Lösung angezeigt werden.

### Erweiterung: Rückmeldung direkt an der Antwort

Das Tutorial arbeitet vor allem mit Hinweisen, die nach einem Fehlversuch eingeblendet werden. Ich ergänze diese Ebene um eine **Rückmeldung auf der Antwortebene**. Dieses Feld gibt es nicht nur bei **Kurzantwort**, sondern beispielsweise auch bei **Multiple Choice**, **Wahr/Falsch** und **Numerisch** – je nach Moodle-Version und Fragetyp. Für jede richtige Antwort bzw. jede richtige Option lässt sich ein eigenes Feedback hinterlegen. Statt nur „Richtig“ erscheint dann ein Bild, das die Lösung unmittelbar bestätigt:

<p style="display: flex; gap: 1rem; flex-wrap: wrap; align-items: flex-start; margin: 1.5rem 0;">
  <img src="/assets/images/2026-12-11_quiz-feedback-super.svg" alt="Smiley mit Daumen hoch und der Rückmeldung Super!" style="width: 180px; max-width: 100%;">
  <img src="/assets/images/2026-12-11_quiz-feedback-gut-gemacht.svg" alt="Smiley mit Daumen hoch und der Rückmeldung Gut gemacht!" style="width: 180px; max-width: 100%;">
  <img src="/assets/images/2026-12-11_quiz-feedback-weiter-so.svg" alt="Zwinkernder Smiley mit Daumen hoch und der Rückmeldung Weiter so!" style="width: 180px; max-width: 100%;">
</p>

Die drei Varianten sind bewusst unterschiedlich: **Super!**, **Gut gemacht!** und **Weiter so!**. So wirkt die Rückmeldung nicht bei jeder Frage identisch, bleibt aber formal einheitlich.

Wichtig ist die Unterscheidung der drei Rückmeldeebenen im Fragetyp:

| Feld                        | Wann erscheint es?          | Wofür nutze ich es?                               |
| --------------------------- | --------------------------- | ------------------------------------------------- |
| **Rückmeldung zur Antwort** | direkt nach dem Absenden    | Daumen-hoch-Grafik bei richtiger Antwort          |
| **Hinweis 1 / Hinweis 2**   | nach einem falschen Versuch | „Leider falsch!“ bzw. „Immer noch nicht richtig!“ |
| **Allgemeine Rückmeldung**  | am Ende des Versuchs        | Rechenweg, Lösung...                              |

In meinem Beispiel liegen die Hinweise als rote Kästen direkt im Feld **Hinweis 1** und **Hinweis 2**. Der vollständige Rechenweg steht in der **Allgemeinen Rückmeldung**. Dadurch bleibt die unmittelbare Rückmeldung kurz, während die eigentliche Erklärung erst am Ende erscheint – dann, wenn sie nicht mehr das Ausprobieren ersetzt.

### So gehe ich vor

1. **Test anlegen** und im Bereich **Frageverhalten** die Option **Mehrfachbeantwortung (mit Hinweisen)** wählen.
2. Optional **Jeder Versuch basiert auf dem vorigen** aktivieren, wenn die Schüler ihre Antworten behalten sollen.
3. Eine Frage anlegen, deren Fragetyp **Antwortfeedback** unterstützt – zum Beispiel **Kurzantwort**, **Multiple Choice**, **Wahr/Falsch** oder **Numerisch** – und zwei Hinweise eintragen. Damit sind drei Versuche möglich.
4. Bei jeder richtigen Antwort bzw. Option im Feld **Rückmeldung** die SVG-Grafik einfügen. Das geht im HTML-Modus des Editors über den Quelltext oder über eine eingebundene Bilddatei.
5. In der **Allgemeinen Rückmeldung** den Lösungsweg ergänzen.
6. Den Test im Vorschau- oder Testmodus selbst durchspielen und prüfen, ob Rückmeldung, Hinweis und Lösung in der richtigen Reihenfolge erscheinen.

### Mit KI einen eigenen Fragengenerator bauen

Wenn mehrere Fragen nach demselben Muster entstehen, lohnt sich ein kleiner Generator. Die KI bekommt die fachlichen Eingaben und die gewünschten Rückmeldungen. Daraus erzeugt sie die Moodle-XML-Datei – einheitlich und ohne manuelles Zusammenklicken.

Mein Eingabeschema pro Frage:

| Feld                   | Beispiel                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| Fragetext              | „Ein Smartphone kostet 400,00 €. Der Händler gibt 25 % Rabatt. Berechne den Rabattbetrag.“ |
| Richtige Antworten     | `100,00 €`, `100 €`                                                                        |
| Rückmeldung            | SVG „Super!“                                                                               |
| Hinweis 1              | „Leider falsch!“                                                                           |
| Hinweis 2              | „Immer noch nicht richtig!“                                                                |
| Allgemeine Rückmeldung | Rechenweg mit Dreisatz                                                                     |

Ein wiederverwendbarer Prompt kann so aussehen:

```text
Erzeuge eine Moodle-XML-Datei für einen Test mit dem Fragetyp, den ich angebe
(z. B. Kurzantwort, Multiple Choice, Wahr/Falsch oder Numerisch).
Nutze für jede Frage dieses Schema:
- Fragetext: ...
- richtige Antworten: ... (jede Variante als eigener <answer fraction="100">)
- Rückmeldung zur richtigen Antwort: SVG-Baustein "Super!" / "Gut gemacht!" / "Weiter so!"
- Hinweis 1: ...
- Hinweis 2: ...
- Allgemeine Rückmeldung: Rechenweg ...

Technische Vorgaben:
- UTF-8, HTML-Inhalte in CDATA
- zwei <hint>-Elemente pro Frage, damit es drei Versuche gibt
- <generalfeedback> für den Lösungsweg
- ausschließlich gültiges Moodle-XML ausgeben, keine Erklärungen außerhalb der XML
```

Noch komfortabler ist eine kleine HTML/JS-Seite als Generator: Formular ausfüllen, Feedback-Variante auswählen, XML-Datei herunterladen. Die KI hilft beim Bauen dieses Generators, die Fachinhalte und die SVGs bleiben aber feste Bausteine.

Eine sehr niedrigschwellige Variante ist eine fertige **Musterfrage** in der Fragensammlung, die dann einfach dupliziert wird.

### Die Grenzen: Nicht jeder Fragetyp kann das

Die Rückmeldung auf Antwortebene ist kein allgemeines Moodle-Feature, sondern hängt vom Fragetyp ab. Bei **Kurzantwort**, **Multiple Choice**, **Wahr/Falsch** und **Numerisch** gibt es in der Regel eigene Rückmeldefelder pro Antwort; je nach installiertem Plugin können weitere Fragetypen dazukommen. Bei anderen Typen sieht der Editor diese Felder nicht vor.

Besonders deutlich wird das beim **Lückentext (Cloze)**. Dort ist die Frage ein einziges Konstrukt mit mehreren Lücken. Moodle bietet im Editor keine getrennten Rückmeldefelder pro Lücke und keine Hinweislogik wie bei der Kurzantwort. Die Rückmeldung bezieht sich auf die gesamte Frage und kann daher nicht sagen, welche der Lücken falsch ist. Deshalb nutze ich dort nur die **Allgemeine Rückmeldung** – mit einem neutralen Hinweis, alle Ergebnisse zu prüfen:

<p style="font-size: 16pt; margin: 8px 0;">Prüfe, ob alle Ergebnisse richtig sind!</p>

<p style="margin: 1.5rem 0;">
  <img src="/assets/images/2026-12-11_quiz-feedback-bleib-dran.svg" alt="Neutraler blauer Smiley mit der Aufforderung Bleib dran" style="width: 250px; max-width: 100%;">
</p>

In der Cloze-Syntax lässt sich zwar hinter einzelnen Antworten ebenfalls Feedback notieren. Das ist aber kein Ersatz für die komfortable Versuchs- und Hinweislogik der anderen Fragetypen und im Alltag schnell unübersichtlich. Wer eine echte Rückmeldung pro Lücke braucht, ist mit einzelnen Kurzantwort- oder Multiple-Choice-Fragen besser bedient.

### Herunterladen

- <a href="/assets/images/2026-12-11_quiz-feedback-super.svg" download>SVG „Super!“</a>
- <a href="/assets/images/2026-12-11_quiz-feedback-gut-gemacht.svg" download>SVG „Gut gemacht!“</a>
- <a href="/assets/images/2026-12-11_quiz-feedback-weiter-so.svg" download>SVG „Weiter so!“</a>
- <a href="/assets/images/2026-12-11_quiz-feedback-bleib-dran.svg" download>SVG „Bleib dran“</a>

Alle vier SVGs stehen unter **CC0 1.0 Universal (Public Domain)**. Sie dürfen ohne Namensnennung kopiert, verändert und weitergegeben werden – auch kommerziell. Die Lizenz ist zusätzlich als Kommentar in den SVG-Dateien vermerkt.

Die SVGs können direkt mit dem Quelltext oder als Bild eingebunden werden. Für die Verwendung in Moodle empfiehlt sich eine Breite von etwa 180 bis 250 Pixeln; die Grafiken skalieren durch `max-width: 100%` auch auf kleinen Bildschirmen.

### Fazit

Mehrfachbeantwortung ist mehr als die Möglichkeit, eine Frage noch einmal zu bearbeiten. Richtig eingesetzt entsteht ein kleiner Lernzyklus: antworten, unmittelbare Rückmeldung erhalten, einen Hinweis nutzen, erneut versuchen und am Ende den Lösungsweg nachvollziehen. Die visuelle Rückmeldung mit den Smileys senkt die Hemmschwelle und macht den Fortschritt sichtbar. Gleichzeitig muss man die Grenzen des jeweiligen Fragetyps kennen – besonders beim Cloze-Lückentext, wo nur eine allgemeine Rückmeldung bleibt.
