Here you'll find the documentation for all of the Engine functions.

# CP_Engine_Run()
## Description
This function is what starts the CProcessing engine. Before calling **CP_Engine_Run()**, 
[CP_Engine_SetNextGameState](#CP_Engine_SetNextGameState) or [CP_Engine_SetNextGameStateForced](#CP_Engine_SetNextGameStateForced) must be called to set the initial state of the program. Failing to do so will cause the program to end immediately.

## Example Usage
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
* [[GSDP:GAM100/CProcessing                                   |Main Page]]
* [[GSDP:GAM100/CProcessing/CP_Engine_Terminate()             |CP_Engine_Terminate()]]
* [[GSDP:GAM100/CProcessing/CP_Engine_SetNextGameState()      |CP_Engine_SetNextGameState()]]
* [[GSDP:GAM100/CProcessing/CP_Engine_SetNextGameStateForced()|CP_Engine_SetNextGameStateForced()]]
* [[GSDP:GAM100/CProcessing/CP_System_Size()|CP_System_Size()]]
* [[GSDP:GAM100/CProcessing/CP_Settings_Background()|CP_Settings_Background()]]
* [[GSDP:GAM100/CProcessing/CP_Color_Create()|CP_Color_Create()]]
* [[GSDP:GAM100/CProcessing/CP_Graphics_DrawRect()|CP_Graphics_DrawRect()]]
* [[GSDP:GAM100/CProcessing/CP_Input_GetMouseX()|CP_Input_GetMouseX()]]
* [[GSDP:GAM100/CProcessing/CP_Input_GetMouseY()|CP_Input_GetMouseY()]]



# CP_Engine_Terminate()
# CP_Engine_SetNextGameState()
# CP_Engine_SetNextGameStateForced()
# CP_Engine_SetPreUpdateFunction()
# CP_Engine_SetPostUpdateFunction()