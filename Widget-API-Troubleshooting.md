# 🛠 Troubleshooting

## Widget does not appear

Check that:

- the DLL is inside its own direct subfolder of `GlueDock_Widgets`
- the widget class is public
- the widget class is not abstract
- the widget implements `IGlueDockWidget`
- the widget has a public parameterless constructor

Example:

    GlueDock_Widgets\
    └─ MyWidget\
       └─ MyWidget.dll

## Widget fails during loading

Keep the parameterless constructor lightweight.

Host-dependent initialization belongs in:

    Initialize(GlueDockWidgetContext context)

Do not rely on GlueDock paths or services before `Initialize(...)` is called.

## Main view cannot be created

`CreateView()` must return a valid WPF:

    FrameworkElement

Returning `null` is invalid.

## Companion view is not updated

When the companion state changes:

1. update `HasCompanionView`
2. raise `CompanionViewChanged`

Example:

    CompanionViewChanged?.Invoke(
        this,
        EventArgs.Empty);

## Widget data is stored in the wrong place

Use:

    GlueDockWidgetContext.SettingsDirectory

for instance-specific persistent data.

Use:

    GlueDockWidgetContext.WidgetDirectory

for files belonging to the widget installation.

## Logging

Use the optional host logger:

    context.Log?.Invoke(
        "MyWidget",
        "Message");

Always treat `Log` as nullable.

## API assembly conflicts

Do not deploy a separate copy of:

    GlueDock.WidgetApi.dll

inside each widget directory.

Use the shared API assembly from the GlueDock application directory.