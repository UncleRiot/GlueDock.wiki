# 🚀 Getting Started

This page shows the basic steps required to create a GlueDock widget.

## 1. Create a WPF Class Library

Create a C# class library targeting Windows/WPF.

The widget UI is based on:

    System.Windows.FrameworkElement

## 2. Reference the Widget API

Reference:

    GlueDock.WidgetApi.dll

The API assembly provides:

    IGlueDockWidget
    GlueDockWidgetContext
    GlueDockWidgetAppearance
    GlueDockWidgetThemeAppearance

Do not copy `GlueDock.WidgetApi.dll` into the widget deployment folder.

## 3. Create the Widget Class

The widget class must:

- be public
- not be abstract
- implement `IGlueDockWidget`
- have a public parameterless constructor

Example class declaration:

    public sealed class MyWidget : IGlueDockWidget

## 4. Implement the API Contract

At minimum, implement all required members of:

    IGlueDockWidget

The main UI is returned by:

    FrameworkElement CreateView();

Host initialization is received through:

    void Initialize(
        GlueDockWidgetContext context);

## 5. Build the Widget

Build the project as a DLL.

Example:

    MyWidget.dll

## 6. Deploy the Widget

Create a direct subfolder under:

    GlueDock_Widgets

Example:

    GlueDock_Widgets\
    └─ MyWidget\
       └─ MyWidget.dll

GlueDock scans the top-level DLL files inside these widget folders.

## Next

[Minimal Widget Example](Widget-API-Minimal-Example)