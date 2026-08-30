# 🧩 GlueDock Widget API

Die GlueDock Widget API definiert den Vertrag zwischen GlueDock und externen C#-Widgets.

Ein Widget implementiert:

`IGlueDockWidget`

Namespace:

`GlueDock`

Die API besteht aktuell aus:

- `IGlueDockWidget`
- `GlueDockWidgetContext`
- `GlueDockWidgetAppearance`
- `GlueDockWidgetThemeAppearance`

---

## 🔌 IGlueDockWidget

Zentrale Schnittstelle für ein GlueDock-Widget.

Definition:

`public interface IGlueDockWidget : IDisposable`

Sie definiert:

- Widget-Metadaten
- unterstützte Funktionen
- aktive Zustände
- Hauptansicht
- Companion View
- Host-Darstellung
- Widget-Aktionen
- Initialisierung
- Lebenszyklus

---

## 📦 GlueDockWidgetContext

Wird über:

`Initialize(GlueDockWidgetContext context)`

an das Widget übergeben.

Enthalten sind:

- `InstanceId`
- `WidgetDirectory`
- `SettingsDirectory`
- `Log`

Der Context liefert damit die instanzbezogenen Pfade und die optionale Logging-Schnittstelle.

---

## 🎨 GlueDockWidgetAppearance

Wird über:

`ApplyHostAppearance(GlueDockWidgetAppearance appearance)`

an das Widget übergeben.

Enthält die aktuelle Darstellung des GlueDock-Hosts, unter anderem:

- Theme
- Hintergrund-Brushes
- Textfarbe
- Rahmen
- Opacity
- Blur
- Glass-Eigenschaften
- verfügbare Themes

---

## 🎨 GlueDockWidgetThemeAppearance

Beschreibt ein einzelnes verfügbares GlueDock-Theme.

Enthält unter anderem:

- `ThemeName`
- `DisplayName`
- Brushes
- Opacity
- Blur
- Glass-Farben
- Corner Radius

---

## 📚 API-Referenz

- [IGlueDockWidget](Widget-API-IGlueDockWidget)
- [Widget Context](Widget-API-Widget-Context)
- [Appearance](Widget-API-Appearance)