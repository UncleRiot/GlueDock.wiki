# 🧪 Minimal Widget Example

This example shows the smallest practical implementation of `IGlueDockWidget`.

    using GlueDock;
    using System;
    using System.Windows;
    using System.Windows.Controls;

    public sealed class MyWidget : IGlueDockWidget
    {
        public string DisplayName => "My Widget";

        public bool HasSettings => false;
        public bool HasAlarm => false;
        public bool HasTimer => false;
        public bool HasStopwatch => false;
        public bool HasCalendar => false;

        public bool DisableDefaultHoverEffect => false;

        public bool HasCompanionView => false;

        public event EventHandler? CompanionViewChanged;

        public void Initialize(
            GlueDockWidgetContext context)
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

        public void OpenSettings(
            Window owner)
        {
        }

        public void OpenAlarm(
            Window owner)
        {
        }

        public void OpenTimer(
            Window owner)
        {
        }

        public void OpenStopwatch(
            Window owner)
        {
        }

        public void OpenCalendar(
            Window owner)
        {
        }

        public void Dispose()
        {
        }
    }

## Notes

This implementation relies on the default interface behavior for:

- `Description`
- `IsAlarmActive`
- `IsTimerActive`
- `IsStopwatchActive`
- `IsCalendarActive`
- `CloseCompanion()`
- `ApplyHostAppearance(...)`

The widget class must remain:

- public
- non-abstract
- parameterless constructible
- an implementation of `IGlueDockWidget`