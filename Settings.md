***PARTIAL***

This section contains all functions relating to CP_Settings

# Table Of Contents
* [CP_Settings_Fill](#CP_Settings_Fill)
* [CP_Settings_NoFill](#CP_Settings_NoFill)
* [CP_Settings_Stroke](#CP_Settings_Stroke)
* [CP_Settings_NoStroke](#CP_Settings_NoStroke)
* [CP_Settings_StrokeWeight](#CP_Settings_StrokeWeight)
* [CP_Settings_Tint](#CP_Settings_Tint)
* [CP_Settings_NoTint](#CP_Settings_NoTint)
* [CP_Settings_AntiAlias](#CP_Settings_AntiAlias)
* [CP_Settings_LineCapMode](#CP_Settings_LineCapMode)
* [CP_Settings_LineJointMode](#CP_Settings_LineJointMode)
* [CP_Settings_RectMode](#CP_Settings_RectMode)
* [CP_Settings_EllipseMode](#CP_Settings_EllipseMode)
* [CP_Settings_ImageMode](#CP_Settings_ImageMode)
* [CP_Settings_BlendMode](#CP_Settings_BlendMode)
* [CP_Settings_ImageFilterMode](#CP_Settings_ImageFilterMode)
* [CP_Settings_ImageWrapMode](#CP_Settings_ImageWrapMode)
* [CP_Settings_TextSize](#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](#CP_Settings_TextAlignment)
* [CP_Settings_Scale](#CP_Settings_Scale)
* [CP_Settings_Rotate](#CP_Settings_Rotate)
* [CP_Settings_Translate](#CP_Settings_Translate)
* [CP_Settings_ApplyMatrix](#CP_Settings_ApplyMatrix)
* [CP_Settings_ResetMatrix](#CP_Settings_ResetMatrix)
* [CP_Settings_Save](#CP_Settings_Save)
* [CP_Settings_Restore](#CP_Settings_Restore)


# CP_Settings_Fill
# CP_Settings_NoFill
# CP_Settings_Stroke
# CP_Settings_NoStroke
# CP_Settings_StrokeWeight
# CP_Settings_Tint
# CP_Settings_NoTint
# CP_Settings_AntiAlias
# CP_Settings_LineCapMode
# CP_Settings_LineJointMode
# CP_Settings_RectMode
Lets you set the way rectangles will be drawn. Check [CP_POSITION_MODE](Types/#CP_POSITION_MODE) for options on which modes you can set. Defaults to CP_POSITION_CORNER.

## Function
```C
void CP_Settings_RectMode(CP_POSITION_MODE mode);
```

### Parameters
mode - This is one of the [CP_POSITION_MODE](Types/#CP_POSITION_MODE) values.

### Return
This function does not return anything.

## Example
```C
void update() 
{
    // set the background color to gray
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // set the rectangle drawing mode to CENTER
    CP_Settings_RectMode(CP_POSITION_CENTER);

    // draw a rectangle at the center of the screen, half the size of the screen
    CP_Graphics_DrawRect(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f,
                         CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
}
```

## Related
* [CP_POSITION_MODE](Types/#CP_POSITION_MODE)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Settings_EllipseMode
Lets you set the way ellipses and circles will be drawn. Check [CP_POSITION_MODE](Types/#CP_POSITION_MODE) for options on which modes you can set. Defaults to CP_POSITION_CENTER.

## Function
```C
void CP_Settings_EllipseMode(CP_POSITION_MODE mode);
```

### Parameters
mode - This is one of the [CP_POSITION_MODE](Types/#CP_POSITION_MODE) values.

### Return
This function does not return anything.

## Example
```C
void update() 
{
    // set the background color to gray
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // set the rectangle drawing mode to CENTER
    CP_Settings_EllipseMode(CP_POSITION_CENTER);

    // draw a rectangle at the center of the screen, half the size of the screen
    CP_Graphics_DrawRect(CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f,
                         CP_System_GetWindowWidth() / 2.0f, CP_System_GetWindowHeight() / 2.0f);
}
```

## Related
* [CP_POSITION_MODE](Types/#CP_POSITION_MODE)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_GetWindowWidth](System/#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Settings_ImageMode
# CP_Settings_BlendMode
# CP_Settings_ImageFilterMode
# CP_Settings_ImageWrapMode
# CP_Settings_TextSize
# CP_Settings_TextAlignment
# CP_Settings_Scale
# CP_Settings_Rotate
# CP_Settings_Translate
# CP_Settings_ApplyMatrix
# CP_Settings_ResetMatrix
# CP_Settings_Save
# CP_Settings_Restore



