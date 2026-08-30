# 📦 GlueDockWidgetContext

`GlueDockWidgetContext` provides instance-specific information to a widget.

It is passed to:

    void Initialize(
        GlueDockWidgetContext context);

## Properties

### InstanceId

    string InstanceId { get; init; }

Unique identifier of the widget instance currently being initialized.

Use it when data must be associated with a specific widget instance.

## WidgetDirectory

    string WidgetDirectory { get; init; }

Absolute path to the directory containing the loaded widget DLL.

Use it for widget-owned resources such as:

- images
- sounds
- local files
- additional widget resources

## SettingsDirectory

    string SettingsDirectory { get; init; }

Instance-specific directory for persistent widget data.

GlueDock creates this directory before initialization.

Use it for:

- settings
- state
- instance-specific files

## Log

    Action<string, string>? Log { get; init; }

Optional logging callback supplied by GlueDock.

Arguments:

1. category
2. message

Example:

    context.Log?.Invoke(
        "MyWidget",
        "Initialization completed.");

Always treat `Log` as optional and use a null check.