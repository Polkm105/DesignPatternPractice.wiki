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
This function draws a line using two points. For most shapes you can set the color using [CP_Settings_Fill](Settings/#CP_Settings_Fill), but a line is only a stroke, so you must use [CP_Settings_Stroke](Settings/#CP_Settings_Stroke) to set the color. 

## Function
```C
void CP_Graphics_DrawLine(float x1, float y1, float x2, float y2);
```

### Parameters
* x1 - (float) the first point's x position
* y1 - (float) the first point's y position
* x2 - (float) the second point's x position
* y2 - (float) the second point's y position

### Return
This function does not return anything.

## Example
```C
void update() 
{
    // set the stroke color to orange
    CP_Settings_Stroke(CP_Color_Create(255, 160, 20, 255));

    // draw a line from (100, 100) to (100, 200)
    //                      x1      y1      x2      y2
    CP_Graphics_DrawLine(100.0f, 100.0f, 500.0f, 100.0f);

    // set the stroke color to light blue
    CP_Settings_Stroke(CP_Color_Create(0, 160, 255, 255));

    // draw a line from the origin to the mouse position
    CP_Graphics_DrawLine(0.0f, 0.0f, CP_Input_GetMouseX(), CP_Input_GetMouseY());
}
```

## Related
* [CP_Settings_Stroke](Settings/#CP_Settings_Stroke)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)
* [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)

# CP_Graphics_DrawLineAdvanced
A specialized version of the [CP_Graphics_DrawLine](Graphics/#CP_Graphics_DrawLine) function which allows the user to specify a rotation (in degrees). The line is always rotated around the center.

## Function
```C
void CP_Graphics_DrawLineAdvanced(float x1, float y1, float x2, float y2, float degrees);
```

### Parameters
* x1 - (float) the horizontal position of the start of the line
* y1 - (float) the vertical position of the start of the line
* x2 - (float) the horizontal position of the end of the line
* y1 - (float) the vertical position of the end of the line
* degrees - (float) the rotation in degrees

### Return
This function does not return anything.

## Example
```C
void update() 
{
    // a line from (100, 100) to (200, 100) rotated 45 degrees about the center
    CP_Graphics_DrawLineAdvanced(100.0f, 100.0f, 200.0f, 100.0f, 45.0f);
}
```

## Related
* [CP_Graphics_DrawLine](Graphics/#CP_Graphics_DrawLine)

# CP_Graphics_DrawRect
This is a function that draws a rectangle on the screen at a specified point with a specified width and height. 

## Function
```C
void CP_Graphics_DrawRect(float x, float y, float w, float h);
```

### Parameters
* x - (float) the horizontal position of the rectangle
* y - (float) the vertical position of the rectangle
* w - (float) the width of the rectangle
* h - (float) the height of the rectangle

### Return
This function does not return anything.

## Example
```C
void update() 
{
    // Clear the background to a blue color
    CP_Graphics_ClearBackground(CP_Color_Create(20, 200, 255, 255));

    // Draw a rectangle at the point (100, 100)
    CP_Graphics_DrawRect(100.0f, 100.0f, 50.0f, 50.0f);

    // Draw a rectangle at the mouse position
    CP_Graphics_DrawRect(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 25.0f, 25.0f);
}
```

## Related
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)
* [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)

# CP_Graphics_DrawRectAdvanced
This is a specialized version of the [CP_Graphics_DrawRect](#CP_Graphics_DrawRect) function which additionally allows you to specify a rotation (in degrees). This rotates the rectangle around the reference point at which you draw the rectangle, so the CP_POSITION_CENTER [CP_Settings_RectMode](Settings/#CP_Settings_RectMode) will rotate around the center of the rectangle, while the CP_POSITION_CORNER [CP_Settings_RectMode](Settings/#CP_Settings_RectMode) will rotate around the top-left corner.

## Function
```C
void CP_Graphics_DrawRectAdvanced(float x, float y, float w, float h, float degrees, float cornerRadius);
```

### Parameters
* x - (float) the horizontal position of the rectangle
* y - (float) the vertical position of the rectangle
* w - (float) the width of the rectangle
* h - (float) the height of the rectangle
* degrees - (float) the rotation in degrees
* cornerRadius - (float) the radius of the rounded corners of the rectangle (0 for no rounded corners)

### Return
This function does not return anything.

## Example
```C
void update()
{
    // draw a 100x50 rectangle rotated by 45 degrees
    CP_Graphics_DrawRectAdvanced(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 100.0f, 50.0f, 45.0f);
}
```

## Related
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
* [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)
* [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)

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