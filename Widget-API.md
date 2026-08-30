# 🧩 GlueDock Widget API

The GlueDock Widget API defines the contract between GlueDock and external widgets.

Widgets communicate with the host through the `GlueDock` namespace and the central `GlueDock.WidgetApi.dll`.

## API Components

- [IGlueDockWidget](Widget-API-IGlueDockWidget) — Main widget interface
- [Widget Context](Widget-API-Widget-Context) — Instance paths and logging
- [Appearance & Themes](Widget-API-Appearance) — Host appearance information
- [Companion Views](Widget-API-Companion-Views) — Optional secondary widget view
- [Widget Discovery](Widget-API-Discovery) — Requirements for loading a widget

## Core Contract

Every widget must provide a public, non-abstract class that:

- implements `IGlueDockWidget`
- has a public parameterless constructor
- returns its main UI as a WPF `FrameworkElement`

GlueDock initializes the widget through:

    Initialize(GlueDockWidgetContext context)

The main view is created through:

    FrameworkElement CreateView()

## API Assembly

`GlueDock.WidgetApi.dll` is the shared contract assembly.

It belongs in the GlueDock application directory beside the main application files.

Widget directories contain the widget-specific DLLs and resources, not a separate copy of `GlueDock.WidgetApi.dll`.