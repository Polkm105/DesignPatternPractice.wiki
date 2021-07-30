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

# CP_Sound_Load
Load a [CP_Sound](Sound) by inputting the file path of the sound file as a string (const char*).

## Function
```C 
CP_Sound CP_Sound_Load(const char* filepath); 
```

### Parameters
* filepath (const char*) - The path to the sound file that you want to load.

### Return
* [CP_Sound](Types/#CP_Sound) - The loaded sound, returns a NULL CP_Sound if the sound could not be loaded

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
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](Color/#CP_Color_Create)
* [CP_Sound_Play](#CP_Sound_Play)
* [CP_Sound_Free](#CP_Sound_Free)

# CP_Sound_LoadMusic
# CP_Sound_Free
# CP_Sound_Play
# CP_Sound_PlayMusic
# CP_Sound_PlayAdvanced
# CP_Sound_PauseAll
# CP_Sound_PauseGroup
# CP_Sound_ResumeAll
Resumes all [CP_Sounds](Types/#CP_Sounds) that are currently paused.

## Function
```C
void CP_Sound_ResumeAll(void);
```

### Parameters
This function has no parameters

### Return
This function does not return anything

## Example
```C
CP_Sound mySound = NULL;
CP_Sound mySecondSound = NULL;

void init()
{
  mySound = CP_Sound_Load("./Assets/Justins_voice.wav");
  mySecondSound = CP_Sound_Load("./Assets/Justins_laugh.wav");
}

void update()
{
  float songLength = 5;
  static float timer = 0;

  timer += CP_System_GetDt();

  CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

  CP_Sound_PlayAdvanced(mySound, 1, 1, TRUE, CP_SOUND_GROUP_3);
  CP_Sound_PlayAdvanced(mySecondSound, 1, 1, TRUE, CP_SOUND_GROUP_5);

  if(timer >= .5f * songLength)
  {
      // this will pause mySound, but not mySecondSound, because mySecondSound is not in CP_SOUND_GROUP_3
    CP_Sound_PauseGroup(CP_SOUND_GROUP_3);
  }

  if(time >= songLength)
  {
    CP_Sound_ResumeAll();  // play any paused sounds
    timer = 0;             // reset the timer so that the sound pauses 50% further in
  }
}

void shutdown()
{
  CP_Sound_Free(mySound);
  CP_Sound_Free(mySecondSound);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_Load](#CP_Sound_Load)
* [CP_Sound_Free](#CP_Sound_Free)
* [CP_Sound_PlayAdvanced](#CP_Sound_PlayAdvanced)
* [CP_Sound_PauseGroup](#CP_Sound_PauseGroup)
* [CP_Settings_GetDt](Settings/#CP_Settings_GetDt)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](CP_Color/#CP_Color_Create)

# CP_Sound_ResumeGroup
Resumes all [CP_Sounds](Types/#CP_Sound) that are currently paused within the given [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP).

## Function
```C
void CP_Sound_PauseGroup(CP_SOUND_GROUP group);
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The sound group that you want to resume playing

### Return
This function does not return anything

## Example
```C
CP_Sound mySound = NULL;
CP_Sound mySecondSound = NULL;

void init()
{
  mySound = CP_Sound_Load("./Assets/Justins_voice.wav");
  mySecondSound = CP_Sound_Load("./Assets/Justins_laugh.wav");
}

void update()
{
  float songLength = 5;
  static float timer = 0;

  timer += CP_System_GetDt();

  CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

  CP_Sound_PlayAdvanced(mySound, 1, 1, TRUE, CP_SOUND_GROUP_3);
  CP_Sound_PlayAdvanced(mySecondSound, 1, 1, TRUE, CP_SOUND_GROUP_5);

  if(timer >= .5f * songLength)
  {
      // this will pause mySound, but not mySecondSound, because mySecondSound is not in CP_SOUND_GROUP_3
    CP_Sound_PauseGroup(CP_SOUND_GROUP_3);
  }

  if(timer >= songLength)
  {
    CP_Sound_ResumeGroup(CP_SOUND_GROUP_3);  // resume playing all sounds in group 3, currently only mySound
    timer = 0;                               // reset timer so that group 3 pauses another 50% into the timer
  }
}

void shutdown()
{
  CP_Sound_Free(mySound);
  CP_Sound_Free(mySecondSound);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_Load](#CP_Sound_Load)
* [CP_Sound_Free](#CP_Sound_Free)
* [CP_Sound_PlayAdvanced](#CP_Sound_PlayAdvanced)
* [CP_Sound_ResumeGroup](#CP_Sound_ResumeGroup)
* [CP_Settings_GetDt](Settings/#CP_Settings_GetDt)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](CP_Color/#CP_Color_Create)

# CP_Sound_StopAll
Stops all currently playing [CP_Sounds](Types/#CP_Sound) in all [CP_SOUND_GROUPS](Types/#CP_SOUND_GROUP) and resets them to their beginnings.

## Function
```C
void CP_Sound_StopAll(void);
```

### Parameters
This function has no parameters

### Return
This function does not return anything

## Example
```C
CP_Sound mySound = NULL;

void init()
{
  mySound = CP_Sound_Load("./Assets/Justins_voice.wav");
}

void update()
{
  float songLength = 5;
  static float timer = 0;

  timer += CP_System_GetDt();

  CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

  CP_Sound_Play(mySound);

  if(timer >= .5f * songLength)
  {
    CP_Sound_StopAll();     // stop playing mySound and reset it to it's beginning
    CP_Sound_Play(mySound); // play mySound from its beginning
  }
}

void shutdown()
{
  CP_Sound_Free(mySound);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_Load](#CP_Sound_Load)
* [CP_Sound_Free](#CP_Sound_Free)
* [CP_Sound_Play](#CP_Sound_Play)
* [CP_Settings_GetDt](Settings/#CP_Settings_GetDt)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](CP_Color/#CP_Color_Create)

# CP_Sound_StopGroup
Stops all [CP_Sounds](Types/#CP_Sound) that are currently playing within a given group and resets them to their beginnings.

## Prototype
```C
void CP_Sound_StopGroup(CP_SOUND_GROUP group);
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The group that you want to stop all sounds in

### Return
This function does not return anything


## Example
```C
CP_Sound mySound = NULL;

void init()
{
  mySound = CP_Sound_Load("./Assets/Justins_voice.wav");
}

void update()
{
  float songLength = 5;
  static float timer = 0;

  timer += CP_System_GetDt();

  CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

  CP_Sound_PlayAdvanced(mySound, 1, 1, TRUE, CP_SOUND_GROUP_2); // play a looped, but unedited, mySound in group 2

  if(timer >= .5f * songLength)
  {
    CP_Sound_StopGroup(CP_SOUND_GROUP_2);                         // stop playing mySound and reset it to it's beginning
    CP_Sound_PlayAdvanced(mySound, 1, 1, TRUE, CP_SOUND_GROUP_2); // play mySound from its beginning in group 2
  }
}

void shutdown()
{
  CP_Sound_Free(mySound);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_Load](#CP_Sound_Load)
* [CP_Sound_Free](#CP_Sound_Free)
* [CP_Sound_PlayAdvanced](#CP_Sound_PlayAdvanced)
* [CP_Settings_GetDt](Settings/#CP_Settings_GetDt)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](CP_Color/#CP_Color_Create)

# CP_Sound_SetGroupVolume  
Sets the volume of all [CP_Sounds](Types/#CP_Sound) within the given [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP).

## Prototype
```C
void CP_Sound_SetGroupVolume(CP_SOUND_GROUP group, float volume)
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The sound group that you want to pause
* volume (float) - The volume modifier you want to apply to the group (1.0f is normal volume)

### Return
  This function does not return anything

## Example
```C
CP_Sound mySound = NULL;
CP_Sound mySecondSound = NULL;

void init()
{
  mySound = CP_Sound_Load("./Assets/Justins_voice.wav");
  mySecondSound = CP_Sound_Load("./Assets/Justins_laugh.wav");
}

void update()
{
  float songLength = 5;
  static float timer = 0;

  timer += CP_System_GetDt();

  CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

  CP_Sound_PlayAdvanced(mySound, 1, 1, TRUE, CP_SOUND_GROUP_3);
  CP_Sound_PlayAdvanced(mySecondSound, 1, 1, TRUE, CP_SOUND_GROUP_5);

  if(timer >= .5f * songLength)
  {
      // make all sounds in group 3 (currently only mySound) half their original volume
    CP_Sound_SetGroupVolume(CP_SOUND_GROUP_3, .5);
  }
}

void shutdown()
{
  CP_Sound_Free(mySound);
  CP_Sound_Free(mySecondSound);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_Load](#CP_Sound_Load)
* [CP_Sound_Free](#CP_Sound_Free)
* [CP_Sound_PlayAdvanced](#CP_Sound_PlayAdvanced)
* [CP_Settings_GetDt](Settings/#CP_Settings_GetDt)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](CP_Color/#CP_Color_Create)

# CP_Sound_GetGroupVolume
Gets the volume modifier of all [CP_Sounds](Types/#CP_Sound) within the given [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP).

## Prototype
```C
float CP_Sound_GetGroupVolume(CP_SOUND_GROUP group)
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The sound group that you want the volume modifier of

### Return
* float - The current volume modifier applied to all sounds within the given group

## Example
```C
CP_Sound mySound = NULL;
CP_Sound mySecondSound = NULL;

void init()
{
  mySound = CP_Sound_Load("./Assets/Justins_voice.wav");
  mySecondSound = CP_Sound_Load("./Assets/Justins_laugh.wav");
}

void update()
{
  float songLength = 5;
  static float timer = 0;

  timer += CP_System_GetDt();

  CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

  CP_Sound_PlayAdvanced(mySound, 1, 1, TRUE, CP_SOUND_GROUP_3);
  CP_Sound_PlayAdvanced(mySecondSound, 1, 1, TRUE, CP_SOUND_GROUP_5);

  if(timer >= .5f * songLength)
  {
      // set the volume modifier of group 3 to .5
    CP_Sound_SetGroupVolume(CP_SOUND_GROUP_3, .5f);

      // get the modifier of group 3, on the currently .5
    float volume = CP_Sound_GetGroupVolume(CP_SOUND_GROUP_3);
    timer = 0;
  }
}

void shutdown()
{
  CP_Sound_Free(mySound);
  CP_Sound_Free(mySecondSound);
}
```

## Related       
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_Load](#CP_Sound_Load)
* [CP_Sound_Free](#CP_Sound_Free)
* [CP_Sound_PlayAdvanced](#CP_Sound_PlayAdvanced)
* [CP_Sound_SetGroupPitch](#CP_Sound_SetGroupPitch)
* [CP_Settings_GetDt](Settings/#CP_Settings_GetDt)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](CP_Color/#CP_Color_Create)

# CP_Sound_SetGroupPitch
Sets the pitch modifier of all [CP_Sounds](Types/#CP_Sound) within the given [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)

## Function
```C
void CP_Sound_SetGroupPitch(CP_SOUND_GROUP group, float pitch)
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) - The sound group that you want to modify the pitch of
* pitch (float) -  The pitch modifier that you want to give to all sounds in the given group

### Return
This function does not return anything

## Example
```C
CP_Sound mySound = NULL;
CP_Sound mySecondSound = NULL;

void init()
{
  mySound = CP_Sound_Load("./Assets/Justins_voice.wav");
  mySecondSound = CP_Sound_Load("./Assets/Justins_laugh.wav");
}

void update()
{
  float songLength = 5;
  static float timer = 0;

  timer += CP_System_GetDt();

  CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

  CP_Sound_PlayAdvanced(mySound, 1, 1, TRUE, CP_SOUND_GROUP_3);
  CP_Sound_PlayAdvanced(mySecondSound, 1, 1, TRUE, CP_SOUND_GROUP_5);

  if(timer >= .5f * songLength)
  {
      // set the pitch modifier of group 3 to 2
    CP_Sound_SetGroupPitch(CP_SOUND_GROUP_3, 2);

      // get the pitch modifier of group 3, currently 2.0f
    float pitch = CP_Sound_GetGroupPitch(CP_SOUND_GROUP_3);
    timer = 0;
  }
}

void shutdown()
{
  CP_Sound_Free(mySound);
  CP_Sound_Free(mySecondSound);
}
```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_Load](#CP_Sound_Load)
* [CP_Sound_Free](#CP_Sound_Free)
* [CP_Sound_PlayAdvanced](#CP_Sound_PlayAdvanced)
* [CP_Sound_SetGroupPitch](#CP_Sound_SetGroupPitch)
* [CP_Settings_GetDt](Settings/#CP_Settings_GetDt)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](CP_Color/#CP_Color_Create)

# CP_Sound_GetGroupPitch
Gets the pitch modifier applied to all [CP_Sounds](Types/#CP_Sound) within the given [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP).

## Function
```C
float CP_Sound_GetGroupPitch(CP_SOUND_GROUP group);
```

### Parameters
* group ([CP_SOUND_GROUP](Types/#CP_SOUND_GROUP)) -  The sound group that you want to get the pitch of.

### Return
* float - The current pitch modifier of the specified [CP_SOUND_GROUP](Types/#CP_SOUND_GROUP).

## Example
```C
CP_Sound mySound = NULL;
CP_Sound mySecondSound = NULL;

void init()
{
  mySound = CP_Sound_Load("./Assets/Justins_voice.wav");
  mySecondSound = CP_Sound_Load("./Assets/Justins_laugh.wav");
}

void update()
{
  float songLength = 5;
  static float timer = 0;

  timer += CP_System_GetDt();

  CP_Graphics_ClearBackground(CP_Color_Create(255, 255, 255, 255));

  CP_Sound_PlayAdvanced(mySound, 1, 1, TRUE, CP_SOUND_GROUP_3);
  CP_Sound_PlayAdvanced(mySecondSound, 1, 1, TRUE, CP_SOUND_GROUP_5);

  if(timer >= .5f * songLength)
  {
      // set the pitch modifier of group 3 to 2
    CP_Sound_SetGroupPitch(CP_SOUND_GROUP_3, 2);

      // get the pitch modifier of group 3, on the currently 2.0f
    float pitch = CP_Sound_GetGroupPitch(CP_SOUND_GROUP_3);
    timer = 0;
  }
}

void shutdown()
{
  CP_Sound_Free(mySound);
  CP_Sound_Free(mySecondSound);
}

```

## Related
* [CP_Sound](Types/#CP_Sound)
* [CP_Sound_Load](#CP_Sound_Load)
* [CP_Sound_Free](#CP_Sound_Free)
* [CP_Sound_PlayAdvanced](#CP_Sound_PlayAdvanced)
* [CP_Sound_SetGroupPitch](#CP_Sound_SetGroupPitch)
* [CP_Settings_GetDt](Settings/#CP_Settings_GetDt)
* [CP_Graphics_ClearBackground](Graphics/#CP_Graphics_ClearBackground)
* [CP_Color_Create](CP_Color/#CP_Color_Create)