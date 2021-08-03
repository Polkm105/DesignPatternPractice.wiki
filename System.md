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
    CP_Settings_Background(CP_Color_Create(200, 200, 200, 255));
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
# CP_System_SetFrameRate
# CP_System_GetDt     
# CP_System_GetMillis
# CP_System_GetSeconds