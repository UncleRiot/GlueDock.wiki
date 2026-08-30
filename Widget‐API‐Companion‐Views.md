# 🧩 Companion Views

A companion view is an optional secondary UI shown next to the widget.

It is controlled through `IGlueDockWidget`.

## HasCompanionView

    bool HasCompanionView { get; }

Indicates whether the widget currently exposes a companion view.

The value should reflect the widget's current state.

## CreateCompanionView

    FrameworkElement? CreateCompanionView();

Creates the companion UI.

Return:

- a valid `FrameworkElement` when a companion is available
- `null` when no companion should be created

## CompanionViewChanged

    event EventHandler? CompanionViewChanged;

Raise this event whenever the companion state changes.

Example:

    CompanionViewChanged?.Invoke(
        this,
        EventArgs.Empty);

This tells GlueDock to refresh the companion view.

## CloseCompanion

    void CloseCompanion();

Called when the host explicitly closes the companion.

The interface provides an empty default implementation.

Override it if closing the companion changes widget state.

If the visible companion state changes, raise:

    CompanionViewChanged

after updating that state.

## Important

`HasCompanionView` should be the authoritative state exposed to GlueDock.

Avoid maintaining a separate host-visible state that can become inconsistent with it.