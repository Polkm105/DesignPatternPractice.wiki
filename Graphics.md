This section contains all functions relating to CP_Graphics

# Table Of Contents
* [CP_Graphics_ClearBackground](#CP_Graphics_ClearBackground)
* [CP_Graphics_DrawPoint](#CP_Graphics_DrawPoint)
* [CP_Graphics_DrawLine](#CP_Graphics_DrawLine)
* [CP_Graphics_DrawLineAdvanced](#CP_Graphics_DrawLineAdvanced)
* [CP_Graphics_DrawRect](#CP_Graphics_DrawRect)
* [CP_Graphics_DrawRectAdvanced](#CP_Graphics_DrawRectAdvanced)
* [CP_Graphics_DrawCircle](#CP_Graphics_DrawCircle)
* [CP_Graphics_DrawEllipse](#CP_Graphics_DrawEllipse)
* [CP_Graphics_DrawEllipseAdvanced](#CP_Graphics_DrawEllipseAdvanced)
* [CP_Graphics_DrawTriangle](#CP_Graphics_DrawTriangle)
* [CP_Graphics_DrawTriangleAdvanced](#CP_Graphics_DrawTriangleAdvanced)
* [CP_Graphics_DrawQuad](#CP_Graphics_DrawQuad)
* [CP_Graphics_DrawQuadAdvanced](#CP_Graphics_DrawQuadAdvanced)
* [CP_Graphics_BeginShape](#CP_Graphics_BeginShape)
* [CP_Graphics_AddVertex](#CP_Graphics_AddVertex)
* [CP_Graphics_EndShape](#CP_Graphics_EndShape)

# CP_Graphics_ClearBackground
# CP_Graphics_DrawPoint
This function draws a point at a given position. The color of the point is specified with the function [CP_Settings_Fill](Settings/#CP_Settings_Fill). There is no stroke option for a point.

## Function
```C
void CP_Graphics_DrawPoint(float x, float y);
```

### Parameters
* x - (float) The horizontal position of the point
* y - (float) The vertical position of the point

### Return
This function does not return anything.

## Example
```C
void init()
{
    // fill the background black to see the white points
    CP_Graphics_ClearBackground(CP_Color_Create(0, 0, 0, 255));
}

void update()
{
    // Hide the cursor on this window
    CP_System_ShowCursor(false);

    // fill the pixel white
    CP_Settings_Fill(CP_Color_Create(0, 0, 0, 255));

    // draw a single pixel at the mouse position
    CP_Graphics_DrawPoint(CP_Input_GetMouseX(), CP_Input_GetMouseY());
}
```

## Related
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_System_ShowCursor](System/#CP_System_ShowCursor)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)
* [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)
# CP_Graphics_DrawLine
# CP_Graphics_DrawLineAdvanced
# CP_Graphics_DrawRect
# CP_Graphics_DrawRectAdvanced
# CP_Graphics_DrawCircle
# CP_Graphics_DrawEllipse
# CP_Graphics_DrawEllipseAdvanced
# CP_Graphics_DrawTriangle
# CP_Graphics_DrawTriangleAdvanced
# CP_Graphics_DrawQuad
# CP_Graphics_DrawQuadAdvanced
# CP_Graphics_BeginShape
# CP_Graphics_AddVertex
# CP_Graphics_EndShape