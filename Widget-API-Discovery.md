# 🔎 Widget Discovery

GlueDock discovers widgets from the `GlueDock_Widgets` directory.

## Directory Layout

Each widget must be placed in its own direct subdirectory.

Example:

    GlueDock\
    └─ GlueDock_Widgets\
       └─ MyWidget\
          └─ MyWidget.dll

GlueDock scans:

- direct subdirectories of `GlueDock_Widgets`
- top-level `.dll` files inside each widget directory

A DLL placed directly inside `GlueDock_Widgets` is not discovered by this scan.

## Widget Class Requirements

A discovered DLL must contain a type that:

- is a class
- is public
- is not abstract
- implements `IGlueDockWidget`
- has a public parameterless constructor

Conceptually:

    public sealed class MyWidget : IGlueDockWidget
    {
        public MyWidget()
        {
        }
    }

## Metadata Discovery

During discovery, GlueDock creates an instance of the widget to read:

- `DisplayName`
- `Description`

The temporary instance is disposed afterwards.

For this reason, the parameterless constructor should remain lightweight.

Initialization that depends on GlueDock should be performed in:

    Initialize(GlueDockWidgetContext context)

## Runtime Initialization

When a widget is loaded, GlueDock creates a `GlueDockWidgetContext` and calls:

    Initialize(context)

before:

    CreateView()

The widget receives:

- its `InstanceId`
- its widget directory
- its instance-specific settings directory
- the optional GlueDock logging callback

## API Assembly

`GlueDock.WidgetApi.dll` is the shared API contract.

It belongs in the GlueDock application directory and should not be copied into each individual widget directory.