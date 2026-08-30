# 📦 Widget Deployment

A GlueDock widget is deployed as a DLL inside its own folder under:

    GlueDock_Widgets

## Recommended Structure

    GlueDock\
    ├─ GlueDock.exe
    ├─ GlueDock.dll
    ├─ GlueDock.WidgetApi.dll
    └─ GlueDock_Widgets\
       └─ MyWidget\
          ├─ MyWidget.dll
          ├─ Resources\
          └─ Sounds\

## Important

`GlueDock.WidgetApi.dll` is the shared contract assembly.

It belongs in the main GlueDock application directory.

Do not place separate copies of `GlueDock.WidgetApi.dll` inside individual widget folders.

## Widget-Specific Files

A widget folder may contain files required only by that widget, for example:

- additional DLLs
- images
- sounds
- local resources

Use the path provided by:

    GlueDockWidgetContext.WidgetDirectory

to access files located beside the widget DLL.

## Instance Data

Instance-specific data should use:

    GlueDockWidgetContext.SettingsDirectory

GlueDock creates this directory before widget initialization.

Do not store instance-specific state directly beside the widget DLL when `SettingsDirectory` is appropriate.