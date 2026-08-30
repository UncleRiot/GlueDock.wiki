# 🔌 IGlueDockWidget

IGlueDockWidget ist der zentrale Vertrag zwischen GlueDock und einem Widget.

Namespace:

GlueDock

---

## Metadaten

DisplayName

Klartextname des Widgets.

Beispiel:

public string DisplayName => "Clock";

Description

Kurze Beschreibung des Widgets.

Beispiel:

public string Description =>
    "Clock with alarm, timer, stopwatch and calendar.";

---

## Unterstützte Funktionen

HasSettings

true, wenn das Widget eigene Einstellungen anbietet.

HasAlarm

true, wenn das Widget eine Alarm-Funktion anbietet.

HasTimer

true, wenn das Widget eine Timer-Funktion anbietet.

HasStopwatch

true, wenn das Widget eine Stopwatch-Funktion anbietet.

HasCalendar

true, wenn das Widget eine Kalender-Funktion anbietet.

---

## Hauptansicht

CreateView()

Erstellt die eigentliche Widget-Oberfläche für das Dock.

Rückgabe:

FrameworkElement

Beispiel:

public FrameworkElement CreateView()
{
    return new Grid();
}

---

## Initialisierung

Initialize(GlueDockWidgetContext context)

Wird von GlueDock vor der Verwendung des Widgets aufgerufen.

Typische Aufgaben:

- Context speichern
- Einstellungen laden
- Zustand laden
- Ressourcen vorbereiten

---

## Companion View

HasCompanionView

Gibt an, ob aktuell eine Companion View angezeigt werden soll.

CreateCompanionView()

Erstellt die Companion View.

Rückgabe:

FrameworkElement?

CompanionViewChanged

Muss ausgelöst werden, wenn sich der Companion-Zustand ändert.

Beispiel:

CompanionViewChanged?.Invoke(
    this,
    EventArgs.Empty);

CloseCompanion()

Wird aufgerufen, wenn GlueDock den Companion explizit schließt.

Laufende Funktionen wie Timer oder Alarm sollten dadurch nur beendet werden, wenn das Widget das ausdrücklich so definiert.

---

## Widget-Aktionen

OpenSettings(Window owner)

Öffnet die Widget-Einstellungen.

OpenAlarm(Window owner)

Öffnet die Alarm-Funktion.

OpenTimer(Window owner)

Öffnet die Timer-Funktion.

OpenStopwatch(Window owner)

Öffnet die Stopwatch-Funktion.

OpenCalendar(Window owner)

Öffnet die Kalender-Funktion.

---

## Host-Darstellung

ApplyHostAppearance(GlueDockWidgetAppearance appearance)

Erhält die aktuelle GlueDock-Darstellung.

Damit kann das Widget eigene Fenster und Companion Views an das Host-Theme anpassen.

---

## Ressourcen freigeben


Dispose()

Wird verwendet, um Ressourcen sauber freizugeben.

Typische Aufgaben:

- Timer stoppen
- Events abmelden
- Fenster schließen
- Datei-Handles freigeben

---

## Nächste Seite

[Widget Context](Widget-API-Widget-Context)