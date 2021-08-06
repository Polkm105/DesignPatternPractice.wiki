This section contains all functions relating to CP_Color

# Table Of Contents
* [CP_Color_Create](#CP_Color_Create)
* [CP_Color_CreateHex](#CP_Color_CreateHex)
* [CP_Color_Lerp](#CP_Color_Lerp)
* [CP_Color_FromColorHSL](#CP_Color_FromColorHSL)
* [CP_ColorHSL_Create](#CP_ColorHSL_Create)
* [CP_ColorHSL_Lerp](#CP_ColorHSL_Lerp)
* [CP_ColorHSL_FromColor](#CP_ColorHSL_FromColor)

# CP_Color_Create
Create a [CP_Color](Types/#CP_Color) from given red, green, blue, and alpha values. The input values must be in the range of 0 to 255.  **CP_Color_Create()*** can be used to create a variable or used to pass a [CP_Color](Types/#CP_Color) directly as a function parameter.

## Function
```C
CP_Color CP_Color_Create(int r, int g, int b, int a);
```

### Parameters
* r - (int) the red value of the color
* g - (int) the green value of the color
* b - (int) the blue value of the color
* a - (int) the alpha value of the color

### Return
This function returns a [CP_Color](Types/#CP_Color) type.

## Example
```C
void init() 
{
    // Use the CP_Color_Create function to create a variable
    CP_Color color1 = CP_Color_Create(255, 40, 100, 255);
    
    // Set the background with color1 (berry red)
    CP_Settings_Background(color1);
    
    // Create a color and pass it directly as a function parameter
    CP_Settings_Fill(CP_Color_Create(0, 200, 255, 255));
    
    // Draw a rectangle at the top left of the screen (blue)
    float rectWidth = CP_System_GetCanvasWidth() * 0.5f;
    float rectHeight = CP_System_GetCanvasHeight() * 0.5f;
    CP_Graphics_DrawRect(0, 0, rectWidth, rectHeight);
}
```

## Related
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_System_GetCanvasWidth](System/#CP_System_GetCanvasWidth)
* [CP_System_GetCanvasHeight](System/#CP_System_GetCanvasHeight)


# CP_Color_CreateHex
# CP_Color_Lerp
Linearly interpolate (lerp) between two given [CP_Color](Types/#CP_Color) inputs using an interpolation factor from 0.0 to 1.0. Returns the newly computed color.

The calculation applied to each component of the color:

```C
new_color = (1.0f - lerp_factor) * a + lerp_factor * b;
```

## Function
```C
CP_Color CP_Color_Lerp(CP_Color a, CP_Color b, float t);
```

### Parameters
* a - ([CP_Color](Types/#CP_Color)) the base color to lerp from. The return value is ''a'' when ''lerp_factor'' = 0.0
* b - ([CP_Color](Types/#CP_Color)) the end color to lerp to. The return values is ''b'' when ''lerp_factor'' = 1.0
* lerp_factor - (float) the value between 0.0 and 1.0 used to linearly interpolate from ''a'' to ''b''

### Return
This function returns a [CP_Color](Types/#CP_Color) type.

## Example
```C
void update()
{
    // Create colors for the four corners of the screen
    CP_Color red = CP_Color_Create(255, 0, 0, 255);
    CP_Color green = CP_Color_Create(0, 255, 0, 255);
    CP_Color blue = CP_Color_Create(0, 0, 255, 255);
    CP_Color white = CP_Color_Create(255, 255, 255, 255);
    
    // Get the mouse position relative to the canvas
    float mx = (float)CP_Input_GetMouseWorldX() / (float)CP_System_GetCanvasWidth();
    float my = (float)CP_Input_GetMouseWorldY() / (float)CP_System_GetCanvasHeight();
    
    // Clamp the values
    mx = CP_Math_ClampFloat(mx, 0.0f, 1.0f);
    my = CP_Math_ClampFloat(my, 0.0f, 1.0f);
    
    // Lerp the colors based on position along the x-axis
    CP_Color lerpx1 = CP_Color_Lerp(red, blue, mx);
    CP_Color lerpx2 = CP_Color_Lerp(green, white, mx);
    
    // Lerp the two previous colors based on y-axis position
    CP_Color lerp = CP_Color_Lerp(lerpx1, lerpx2, my);
    
    // Set the background based on the lerp
    CP_Settings_Background(lerp);
}
```

## Related
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Input_GetMouseWorldX](Input/#CP_Input_GetMouseWorldX)
* [CP_Input_GetMouseWorldY](Input/#CP_Input_GetMouseWorldY)
* [CP_System_GetCanvasWidth](System/#CP_System_GetCanvasWidth)
* [CP_System_GetCanvasHeight](System/#CP_System_GetCanvasHeight)
* [CP_Math_ClampFloat](Math/#CP_Math_ClampFloat)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)

# CP_Color_FromColorHSL
# CP_ColorHSL_Create
# CP_ColorHSL_Lerp
# CP_ColorHSL_FromColor