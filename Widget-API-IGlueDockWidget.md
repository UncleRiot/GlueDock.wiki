# 🔌 IGlueDockWidget

`IGlueDockWidget` is the main contract every GlueDock widget implements.

Namespace:

`GlueDock`

Definition:

    public interface IGlueDockWidget : IDisposable

## Metadata

### DisplayName

Returns the name shown for the widget.

    string DisplayName { get; }

### Description

Returns an optional short description.

Default:

    string.Empty

## Feature Flags

The host can query whether a widget provides specific functions.

    bool HasSettings { get; }
    bool HasAlarm { get; }
    bool HasTimer { get; }
    bool HasStopwatch { get; }
    bool HasCalendar { get; }

## Active States

These properties report whether a related function is currently active.

    bool IsAlarmActive { get; }
    bool IsTimerActive { get; }
    bool IsStopwatchActive { get; }
    bool IsCalendarActive { get; }

All four have a default value of:

    false

## Hover Behavior

    bool DisableDefaultHoverEffect { get; }

Set this according to whether the widget wants GlueDock's default hover effect.

## Initialization

    void Initialize(
        GlueDockWidgetContext context);

Called by GlueDock before the widget view is created.

The supplied context contains instance-specific paths and logging access.

## Main View

    FrameworkElement CreateView();

Creates the widget's main WPF view.

The method must return a valid `FrameworkElement`.

## Companion View

    bool HasCompanionView { get; }

Reports whether the widget currently exposes a companion view.

    event EventHandler? CompanionViewChanged;

Notify GlueDock when the companion view state changes.

    FrameworkElement? CreateCompanionView();

Creates the current companion view.

    void CloseCompanion();

Default implementation:

    empty

Widgets that maintain their own companion state can override this behavior.

## Host Appearance

    void ApplyHostAppearance(
        GlueDockWidgetAppearance appearance);

Receives the current GlueDock appearance.

Default implementation:

    empty

## Widget Actions

    void OpenSettings(
        Window owner);

    void OpenAlarm(
        Window owner);

    void OpenTimer(
        Window owner);

    void OpenStopwatch(
        Window owner);

    void OpenCalendar(
        Window owner);

These methods are called by the host for the corresponding widget actions.

## Cleanup

Because `IGlueDockWidget` inherits from `IDisposable`, every implementation must provide:

    void Dispose();

Use it to release resources owned by the widget.