This section contains all functions relating to CP_Sounds

# Functions
* [CP_Sound_Load()          ](#CP_Sound_Load)
* [CP_Sound_LoadMusic()     ](#CP_Sound_LoadMusic)
* [CP_Sound_Free()          ](#CP_Sound_Free)
* [CP_Sound_Play()          ](#CP_Sound_Play)
* [CP_Sound_PlayMusic()     ](#CP_Sound_PlayMusic)
* [CP_Sound_PlayAdvanced()  ](#CP_Sound_PlayAdvanced)
* [CP_Sound_PauseAll()      ](#CP_Sound_PauseAll)
* [CP_Sound_PauseGroup()    ](#CP_Sound_PauseGroup)
* [CP_Sound_ResumeAll()     ](#CP_Sound_ResumeAll)
* [CP_Sound_ResumeGroup()   ](#CP_Sound_ResumeGroup)
* [CP_Sound_StopAll()       ](#CP_Sound_StopAll)
* [CP_Sound_StopGroup()     ](#CP_Sound_StopGroup)
* [CP_Sound_SetGroupVolume()](#CP_Sound_SetGroupVolume)
* [CP_Sound_GetGroupVolume()](#CP_Sound_GetGroupVolume)
* [CP_Sound_SetGroupPitch() ](#CP_Sound_SetGroupPitch)
* [CP_Sound_GetGroupPitch() ](#CP_Sound_GetGroupPitch)

# CP_Sound_Load()
Load a [[GSDP:GAM100/CProcessing/CP_Sound|CP_Sound]] by inputting the file path of the sound file as a string (const char*).

## Function
[CP_Sound](Sound) CP_Sound_Load(const char* filepath);

### Inputs
* filepath - (const char*) The path to the sound file that you want to load.

### Return
* [CP_Sound](Sound) - The loaded sound, returns NULL if the sound could not be loaded

## Example
```C
int testingCode;

```

## Related                         
* [GSDP:GAM100/CProcessing](Home)
* [GSDP:GAM100/CProcessing/CP_Sound_SetGroupPitch()](#CP_Sound_SetGroupPitch)
* [GSDP:GAM100/CProcessing/CP_Engine_Run](Engine/#CP_Engine_Run)

* [[GSDP:GAM100/CProcessing/CP_Sound_Load()          |CP_Sound_Load()          ]]
* [[GSDP:GAM100/CProcessing/CP_Sound_LoadMusic()     |CP_Sound_LoadMusic()     ]]
* [[GSDP:GAM100/CProcessing/CP_Sound_Play()          |CP_Sound_Play()          ]]

# CP_Sound_LoadMusic()
# CP_Sound_Free()
# CP_Sound_Play()
# CP_Sound_PlayMusic()
# CP_Sound_PlayAdvanced()
# CP_Sound_PauseAll()
# CP_Sound_PauseGroup()
# CP_Sound_ResumeAll()
# CP_Sound_ResumeGroup()
# CP_Sound_StopAll()

Text


# CP_Sound_StopGroup()
# CP_Sound_SetGroupVolume()  
# CP_Sound_GetGroupVolume()
# CP_Sound_SetGroupPitch()
# CP_Sound_GetGroupPitch() 