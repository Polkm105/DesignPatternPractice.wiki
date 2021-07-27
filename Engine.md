Here you'll find the documentation for all of the Engine functions.

# Table of Contents
* [CP_Engine_Run](#CP_Engine_Run)
* [CP_Engine_Terminate](#CP_Engine_Terminate)
* [CP_Engine_SetNextGameState](#CP_Engine_SetNextGameState)
* [CP_Engine_SetNextGameStateForced](#CP_Engine_SetNextGameStateForced)
* [CP_Engine_SetPreUpdateFunction](#CP_Engine_SetPreUpdateFunction)
* [CP_Engine_SetPostUpdateFunction](#CP_Engine_SetPostUpdateFunction)
* [CP_Engine_GetWindowHandle](#CP_Engine_GetWindowHandle)

# CP_Engine_Run()
## Description
This function is what starts the CProcessing engine. Before calling **CP_Engine_Run()**, 
[CP_Engine_SetNextGameState](#CP_Engine_SetNextGameState) or [CP_Engine_SetNextGameStateForced](#CP_Engine_SetNextGameStateForced) must be called to set the initial state of the program. Failing to do so will cause the program to end immediately.

## Example
```C
void init(void)
{
  /* Set the size of the window */
  CP_System_Size(500, 500);
}

void update(void)
{
  /* Set the background color to black every frame */
  CP_Settings_Background(CP_Color_Create(0, 0, 0, 255));

  /* Draw a rectangle at the mouse position */
  CP_Graphics_DrawRect(CP_Input_GetMouseX(), CP_Input_GetMouseY(), 50, 50);
}

int main(void)
{
  // Set the initial game state
  CP_Engine_SetNextGameState(init, update, NULL);

  // Run the program
  CP_Engine_Run();    
}

```
## Related

* [CP_System_Size](System/#CP_System_Size)
* [CP_Settings_Background](Settings/#CP_Settings_Background)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
* [CP_Input_GetMouseX](Input/#CP_Input_GetMouseX)
* [CP_Input_GetMouseY](Input/#CP_Input_GetMouseY)

# CP_Engine_Terminate()
## Description
This will end the program after completing the current frame.

## Example Usage
```C
// Horizontal position of the square
float x_pos;
void init()
{
  // Start the square at the left of the screen
  x_pos = 0;

  // Set the square to draw yellow
  CP_Settings_Fill(CP_Color_Create(255, 255, 0, 255));
}

void update()
{
  // Set background to black
  CP_Settings_Background(CP_Color_Create(0, 0, 0, 255));

  // Draw the square
  CP_Graphics_DrawRect(x_pos, (float)CP_System_GetWindowHeight()/ 2.0f, 100, 100);
  x_pos += 2;

  // If space pressed, reset the state 
  if (CP_Input_KeyTriggered(KEY_SPACE))
  {
    CP_Engine_SetNextGameStateForced(init, update, NULL);
  }

  // If escape is pressed, end the program
  if (CP_Input_KeyTriggered(KEY_ESCAPE))
  {
    CP_Engine_Terminate();
  }
}

int main(void)
{
  // Set the initial game state
  CP_Engine_SetNextGameState(init, update, NULL);

  // Run the program
  CP_Engine_Run();    
}
```
## Related
* [CP_Settings_Background](Settings/#CP_Settings_Background)
* [CP_Settings_Fill](Settings/#CP_Settings_Fill)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Graphics_DrawRect](Graphics/#CP_Graphics_DrawRect)
* [CP_Input_KeyTriggered](Input/#CP_Input_KeyTriggered)
* [CP_System_GetWindowHeight](System/#CP_System_GetWindowHeight)

# CP_Engine_SetNextGameState()
# CP_Engine_SetNextGameStateForced()
# CP_Engine_SetPreUpdateFunction()
# CP_Engine_SetPostUpdateFunction()
# CP_Engine_GetWindowHandle()