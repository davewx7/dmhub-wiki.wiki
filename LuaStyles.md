Any Panel created in Lua has styles applied to it to influence its appearance.

## Colors

Colors are specified in html format, such as `"#ff0000"` or `"#ff0000ff"` for red. `"red"` also works as do some other named colors.

### bgcolor

This is the color used for the panel's "background", specified by `bgimage` in the panel's definition. Note that if you want the bgimage to be displayed as-is you should set bgcolor to white.

### borderColor

This is the color of the border around the panel.

### color

The color to use for text and other foreground elements.

### selectedColor

The color to use for text that is selected/highlighted

## Control settings

### selectors (list of strings or string)

A single class or list of classes. The style will only apply to panels that have all these classes.

Examples
```
selectors = {"hover"} --this style will only apply when this panel is hovered by the mouse
selectors = {"button","pressed"} -- this style will only apply to button panels and only when they are being pressed
selectors = {"~hidden"} --this style will only apply when this panel is not hidden 
```

There are some builtin classes applied by dmhub, but you can also use the SetClass() function to apply whether or not a class applies to a panel.

These are the builtin classes:

* hover: occurs when the mouse is over the panel
* press: occurs when the mouse is over the panel and the mouse button pressed (about to trigger a click)
* focus: occurs when the panel has input focus
* drag-target: occurs when a panel is being dragged and this panel is a potential target for the drag
* drag-target-hover: occurs when a panel is being dragged and is currently over this target panel
* dm: occurs on all panels if the user is the DM of the game.
* player: occurs on all panels if the user is a regular player and not the DM of the game.
* button: applied to all button panels
* dropdown: applied to all dropdown panels

These classes are recognized in the standard style sheets and control the visibility of panels.
* hidden: set this class on a panel to make it hidden. It will be inactive and won't be visible on screen. It will still take up space.
* collapsed: This is very similar to hidden, but the panel will not take up space in the layout.

In the below example, we make a panel which changes color when the mouse is hovered over it.

```
gui.Panel{
    bgimage = 'panels/square.png',
    styles = {
        {
            bgcolor = "red",
            width = 400, height = 400,
        },
        {
            selectors = "hover",
            bgcolpr = "green",
        },
    }
}
```

### inherit_selectors (boolean, default=false)

If true, the panel will use selectors that apply not only to it, but to all of its parents.

### priority (integer, default = 0)

Higher priority styles take priority over lower priority ones. This allows you to place a style in a panel at the very 'top' and apply a style which overrides all styles below.

In the following example, we could put this style in a dialog if all buttons in that dialog were to be turned red.

```
styles = {
    {
        selectors = {'button'},
        priority = 10,
        bgcolor = 'red',
    }
}
```

### transitionTime (number, default = 0)

When this style is applied or removed, how long it transitions in or out.

In the following example, we change the panel's color when it is hovered, but do so very slowly, the panel will change slowly from blue to red.

```
gui.Panel{
    bgimage = 'panels/square.png',
    styles = {
        {
            bgcolor = "blue",
            width = 400, height = 400,
        },
        {
            selectors = "hover",
            transitionTime = 5, --takes 5 seconds.
            bgcolpr = "red",
        },
    }
}
```

### easing (string)

The type of curve to use for transitionTime. See https://easings.net/ for a list of easings.

### hidden (number)

Whether the panel is hidden. If 0 it is not hidden, if 1 completely hidden. 0.5 means 50% hidden.

### collapsed (number)

Whether the panel is collapsed. If 0 it is not collapsed, if 1 is completely collapsed. A number between means it is proportionally scaled down, so it becomes smaller and smaller until it disappears completely.

## Text

### fontSize (number or percentage)

The size of the font to use for any text used by this panel.

Examples:

```
fontSize = 38, --point 38 font.
fontSize = "60%", --reduce font to 60% of the size it was going to be otherwise.
```

### textAlignment (string)

The alignment of any text within the panel. Common options are Left, Right, Top, Bottom, Center, TopLeft, BottomLeft, etc. See https://docs.unity3d.com/Packages/com.unity.textmeshpro@2.0/api/TMPro.TextAlignmentOptions.html for a complete list of possible options.

### textOverflow (string)

How to handle text that doesn't fit inside the panel's area (when not using auto-sizing or wrapping). Can be any of the following:

Ellipsis	
Linked	
Masking	
Overflow	
Page	
ScrollRect	
Truncate	

### textWrap (bool)

If true, text that exceeds the horizontal area of the panel will wrap to the next line. If false, text won't wrap and the textOverflow handling will be used instead.

## Layout

### halign (string)

Controls whether the panel is aligned to the left, right, or center

### valign (string)

Controls whether the panel is aligned to the top, bottom, or center

### flow (string)

Controls how the panel's children are arranged. May be `none`, `vertical`, or `horizontal`

### wrap (bool)

If true, when the children exceed the panel's area in the flow direction given, the panels will wrap to form new 'rows'.

### pad / hpad / vpad (number)

Sets a panel's padding, either horizontal, vertical, or both. 