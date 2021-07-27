This section contains all functions relating to CP_Sounds

# Table Of Contents
* [CP_Sound_Load          ](#CP_Sound_Load)
* [CP_Sound_LoadMusic     ](#CP_Sound_LoadMusic)
* [CP_Sound_Free          ](#CP_Sound_Free)
* [CP_Sound_Play          ](#CP_Sound_Play)
* [CP_Sound_PlayMusic     ](#CP_Sound_PlayMusic)
* [CP_Sound_PlayAdvanced  ](#CP_Sound_PlayAdvanced)
* [CP_Sound_PauseAll      ](#CP_Sound_PauseAll)
* [CP_Sound_PauseGroup    ](#CP_Sound_PauseGroup)
* [CP_Sound_ResumeAll     ](#CP_Sound_ResumeAll)
* [CP_Sound_ResumeGroup   ](#CP_Sound_ResumeGroup)
* [CP_Sound_StopAll       ](#CP_Sound_StopAll)
* [CP_Sound_StopGroup     ](#CP_Sound_StopGroup)
* [CP_Sound_SetGroupVolume](#CP_Sound_SetGroupVolume)
* [CP_Sound_GetGroupVolume](#CP_Sound_GetGroupVolume)
* [CP_Sound_SetGroupPitch ](#CP_Sound_SetGroupPitch)
* [CP_Sound_GetGroupPitch ](#CP_Sound_GetGroupPitch)

# CP_Sound_Load()
Load a [CP_Sound](Sound) by inputting the file path of the sound file as a string (const char*).

## Function
```C 
CP_Sound CP_Sound_Load(const char* filepath); 
```

### Parameters
* filepath - The path to the sound file that you want to load.

### Return
* [CP_Sound](Sound) - The loaded sound, returns a NULL CP_Sound if the sound could not be loaded

## Example
```C
CP_Sound mySound = NULL;
 
void Init()
{
  mySound = CP_Sound_Load("./Assets/Justins_voice.wav");
}
 
void Update()
{
  CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));
 
  CP_Sound_Play(mySound);
}
 
void Shutdown()
{
  CP_Sound_Free(mySound);
}

```

## Related
* [GSDP:GAM100/CProcessing/CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [GSDP:GAM100/CProcessing/CP_Color_Create](Color/#CP_Color_Create)
* [GSDP:GAM100/CProcessing/CP_Sound_Play](#CP_Sound_Play)
* [GSDP:GAM100/CProcessing/CP_Sound_Free](#CP_Sound_Free)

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