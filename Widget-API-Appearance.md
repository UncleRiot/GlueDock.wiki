# 🎨 Appearance & Themes

GlueDock can pass the current host appearance to a widget through:

    void ApplyHostAppearance(
        GlueDockWidgetAppearance appearance);

The default interface implementation does nothing.

Widgets only need to handle this method if they want to adapt their own UI to the current GlueDock appearance.

## GlueDockWidgetAppearance

Represents the active host appearance.

### ThemeName

    string ThemeName { get; init; }

Name of the currently active theme.

### DockBackgroundBrush

    Brush DockBackgroundBrush { get; init; }

Background brush of the dock.

### DockItemBackgroundBrush

    Brush DockItemBackgroundBrush { get; init; }

Background brush used for dock items.

### DockItemBorderBrush

    Brush DockItemBorderBrush { get; init; }

Border brush used for dock items.

### DockTextBrush

    Brush DockTextBrush { get; init; }

Text brush used by the dock.

### DockBorderEnabled

    bool DockBorderEnabled { get; init; }

Indicates whether the dock border is enabled.

### DockBorderColor

    Color DockBorderColor { get; init; }

Current dock border color.

### Opacity

    double Opacity { get; init; }

Current host opacity value.

### BlurRadius

    double BlurRadius { get; init; }

Current blur radius.

## Glass Appearance

### GlassSurfaceEnabled

    bool GlassSurfaceEnabled { get; init; }

Indicates whether the glass surface appearance is enabled.

### GlassTopColor

    Color GlassTopColor { get; init; }

Top color of the glass surface.

### GlassBottomColor

    Color GlassBottomColor { get; init; }

Bottom color of the glass surface.

### GlassHighlightColor

    Color GlassHighlightColor { get; init; }

Highlight color of the glass surface.

### GlassCornerRadius

    double GlassCornerRadius { get; init; }

Corner radius used by the glass surface.

### GlassGradientReferenceHeight

    double GlassGradientReferenceHeight { get; init; }

Reference height used for the glass gradient.

Default:

    88

## Available Themes

    IReadOnlyList<GlueDockWidgetThemeAppearance> AvailableThemes { get; init; }

Contains the theme appearances currently available from the host.

Default:

    Array.Empty<GlueDockWidgetThemeAppearance>()

---

# GlueDockWidgetThemeAppearance

Represents one available GlueDock theme.

## Properties

    string ThemeName { get; init; }

Internal theme name.

    string DisplayName { get; init; }

Display name of the theme.

    Brush DockBackgroundBrush { get; init; }

    Brush DockItemBackgroundBrush { get; init; }

    Brush DockItemBorderBrush { get; init; }

    Brush DockTextBrush { get; init; }

    double Opacity { get; init; }

    double BlurRadius { get; init; }

    bool GlassSurfaceEnabled { get; init; }

    Color GlassTopColor { get; init; }

    Color GlassBottomColor { get; init; }

    Color GlassHighlightColor { get; init; }

    double GlassCornerRadius { get; init; }

    double GlassGradientReferenceHeight { get; init; }

Default value for `GlassGradientReferenceHeight`:

    88