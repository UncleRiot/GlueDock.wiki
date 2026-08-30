# 🧩 Widget API


GlueDock unterstützt externe C#-Widgets über eine gemeinsame Widget API.

Ein Widget implementiert:

IGlueDockWidget

Die zentrale API liegt in:

GlueDock.WidgetApi.dll

---

## Voraussetzungen

- C#
- WPF
- .NET für Windows
- Referenz auf GlueDock.WidgetApi

---

## Grundstruktur

Ein Widget ist eine öffentliche Klasse, die IGlueDockWidget implementiert.

Beispiel:

using GlueDock;
using System;
using System.Windows;
using System.Windows.Controls;

public sealed class MyWidget : IGlueDockWidget
{
    public string DisplayName => "My Widget";

    public string Description => "Simple GlueDock widget.";

    public bool HasSettings => false;
    public bool HasAlarm => false;
    public bool HasTimer => false;
    public bool HasStopwatch => false;
    public bool HasCalendar => false;
    public bool DisableDefaultHoverEffect => false;
    public bool HasCompanionView => false;

    public event EventHandler? CompanionViewChanged;

    public void Initialize(GlueDockWidgetContext context)
    {
    }

    public FrameworkElement CreateView()
    {
        return new TextBlock
        {
            Text = "Hello GlueDock"
        };
    }

    public FrameworkElement? CreateCompanionView()
    {
        return null;
    }

    public void OpenSettings(Window owner)
    {
    }

    public void OpenAlarm(Window owner)
    {
    }

    public void OpenTimer(Window owner)
    {
    }

    public void OpenStopwatch(Window owner)
    {
    }

    public void OpenCalendar(Window owner)
    {
    }

    public void Dispose()
    {
    }
}

---

## Ablage

Widgets liegen in einem eigenen Unterordner unter:

GlueDock_Widgets

Beispiel:

GlueDock\
├─ GlueDock.exe
├─ GlueDock.WidgetApi.dll
└─ GlueDock_Widgets\
   └─ MyWidget\
      └─ MyWidget.dll

GlueDock.WidgetApi.dll gehört ins GlueDock-Hauptverzeichnis und nicht in den Widget-Ordner.

---

## Weiterführende Seiten

- [IGlueDockWidget](Widget-API-IGlueDockWidget)
- [Widget Context](Widget-API-Widget-Context)
- [Companion Views](Widget-API-Companion-Views)
- [Appearance](Widget-API-Appearance)
- [Deployment](Widget-API-Deployment)