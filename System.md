***PARTIAL***

This section contains all functions relating to CP_System

# Table Of Contents
* [CP_System_SetWindowSize     ](#CP_System_SetWindowSize)
* [CP_System_SetWindowPosition ](#CP_System_SetWindowPosition)
* [CP_System_Fullscreen        ](#CP_System_Fullscreen)
* [CP_System_FullscreenAdvanced](#CP_System_FullscreenAdvanced)
* [CP_System_GetWindowWidth    ](#CP_System_GetWindowWidth)
* [CP_System_GetWindowHeight   ](#CP_System_GetWindowHeight)
* [CP_System_GetDisplayWidth   ](#CP_System_GetDisplayWidth)
* [CP_System_GetDisplayHeight  ](#CP_System_GetDisplayHeight)
* [CP_System_GetWindowHandle   ](#CP_System_GetWindowHandle)
* [CP_System_SetWindowTitle    ](#CP_System_SetWindowTitle)
* [CP_System_ShowCursor        ](#CP_System_ShowCursor)
* [CP_System_GetFrameCount     ](#CP_System_GetFrameCount)
* [CP_System_GetFrameRate      ](#CP_System_GetFrameRate)
* [CP_System_SetFrameRate      ](#CP_System_SetFrameRate)
* [CP_System_GetDt             ](#CP_System_GetDt)
* [CP_System_GetMillis         ](#CP_System_GetMillis)
* [CP_System_GetSeconds        ](#CP_System_GetSeconds)

# CP_System_SetWindowSize     
# CP_System_SetWindowPosition 
# CP_System_Fullscreen     
# CP_System_FullscreenAdvanced
# CP_System_GetWindowWidth  
# CP_System_GetWindowHeight 
# CP_System_GetDisplayWidth  
# CP_System_GetDisplayHeight 
# CP_System_GetWindowHandle
Returns the window handle (HWND) of the program running. See https://docs.microsoft.com/en-us/windows/win32/apiindex/windows-api-list for windows.h documentation and examples.
# CP_System_SetWindowTitle   
# CP_System_ShowCursor         
# CP_System_GetFrameCount
Returns the current frame count.  The frame count starts at 0 when the program launches and increments every frame until the program ends.

Note: the frame count can't be set by the user and isn't reset when changing game states

## Function
```C
int CP_System_GetFrameCount();
```

### Parameters
This function has no parameters.

### Return
int

## Example
```C
void update(void) 
{
    // print the current frame count to the center of the window
    CP_Settings_TextSize(200);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));
    CP_Settings_Fill(CP_Color_Create(100, 20, 100, 255));
    
    int currentFrameCount = CP_System_GetFrameCount();
    
    char buffer[16] = { 0 };
    sprintf_s(buffer, _countof(buffer), "%i", currentFrameCount);
    CP_Font_DrawText(buffer, 200, 200);
}
```

## Related
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_System_GetFrameRate
Returns the current frames per second.

## Function
```C
float CP_System_GetFrameRate(void);
```

### Parameters
This function has no parameters.

### Return
float

## Example
```C
void update(void) 
{
    // print the current frame rate to the center of the window
    CP_Settings_TextSize(200);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));
    CP_Settings_Fill(CP_Color_Create(100, 20, 100, 255));
    
    float currentFrameRate = CP_System_GetFrameRate();
    
    char buffer[16] = { 0 };
    sprintf_s(buffer, _countof(buffer), "%.1f", currentFrameRate );
    CP_Font_DrawText(buffer, 200, 200);
}
```

## Related
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)

# CP_System_SetFrameRate
Sets the target frame rate (fps) for the application.

The internal frame rate controller manages when each update call happens.  If the processing required to complete one update finishes quickly then the frame rate controller will idle the CPU.  Once the total desired frame time has passed it will then start the next frame.  If the processing required to complete one update takes longer than one frame's worth of time then the next frame will start immediately.

## Function
```C
void CP_System_SetFrameRate(float fps)
```

### Parameters
* fps - the target application update speed in frames per second.

### Return
This function does not return anything.

## Example
```C
void init(void)
{
    // set framerate to 2 fps (slow)
    CP_System_SetFrameRate(2.0f);

    // initialize settings
    CP_Settings_TextSize(200);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Settings_Fill(CP_Color_Create(100, 20, 100, 255));
}

void update(void) 
{
    // clear the screen
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // print the current frame count to the center of the window
    int currentFrameCount = CP_System_GetFrameCount();
    
    char buffer[16] = { 0 };
    sprintf_s(buffer, _countof(buffer), "%i", currentFrameCount);
    CP_Font_DrawText(buffer, 200, 200);
}
```

## Related
* [CP_System_GetFrameCount](System/#CP_System_GetFrameCount)
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_System_GetDt
Returns the elapsed time from the last frame.  This is very important when making frame independent calculations such as movement or physics.

## Function
```C
float CP_System_GetDt(void);
```

### Parameters
This function has no parameters.

### Return
float

## Example
```C
void init(void)
{
    // initialize settings
    CP_Settings_TextSize(150);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Settings_Fill(CP_Color_Create(100, 20, 100, 255));
}

void update(void)
{
    // clear the background
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // get dt and then print total elapsed time
    float currentElapsedTime = CP_System_GetDt();
    static float totalElapsedTime = 0;
    totalElapsedTime += currentElapsedTime;

    char buffer[16] = { 0 };
    sprintf_s(buffer, _countof(buffer), "%.2f", totalElapsedTime);
    CP_Font_DrawText(buffer, 200, 200);
}
```

## Related
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_System_GetMillis
Returns the total milliseconds from the start of the program.

NOTE: This number is always increasing and cannot be changed or reset by the user.

## Function
```C
float CP_System_GetMillis(void);
```

### Parameters
This function has no parameters.

### Return
float

## Example
```C
void init(void)
{
    // initialize settings
    CP_Settings_TextSize(150);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Settings_Fill(CP_Color_Create(100, 20, 100, 255));
}

void update(void) 
{
    // clear the background
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // print milliseconds since program start
    float totalMillis = CP_System_GetMillis();

    char buffer[16] = { 0 };
    sprintf_s(buffer, _countof(buffer), "%.1f", totalMillis);
    CP_Font_DrawText(buffer, 200, 200);
}
```

## Related
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)

# CP_System_GetSeconds
Returns the total number of seconds from the start of the program.

NOTE: This number is always increasing and cannot be changed or reset by the user.

## Function
```C
float CP_System_GetSeconds(void);
```

### Parameters
This function has no parameters.

### Return
float

## Example
```C
void init(void)
{
    // initialize settings
    CP_Settings_TextSize(150);
    CP_Settings_TextAlignment(CP_TEXT_ALIGN_H_CENTER, CP_TEXT_ALIGN_V_MIDDLE);
    CP_Settings_Fill(CP_Color_Create(100, 20, 100, 255));
}

void update(void) 
{
    // clear the background
    CP_Graphics_ClearBackground(CP_Color_Create(200, 200, 200, 255));

    // print seconds since program start
    float totalSeconds = CP_System_GetSeconds();

    char buffer[16] = { 0 };
    sprintf_s(buffer, _countof(buffer), "%.2f", totalSeconds);
    CP_Font_DrawText(buffer, 200, 200);
}
```

## Related
* [CP_Settings_TextSize](Settings/#CP_Settings_TextSize)
* [CP_Settings_TextAlignment](Settings/#CP_Settings_TextAlignment)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Font_DrawText](Font/#CP_Font_DrawText)
