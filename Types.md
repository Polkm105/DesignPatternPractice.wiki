This section contains all C_Processing types declared in cprocessing_common.h

# Table Of Contents
* [CP_BOOL](#CP_BOOL)
* [CP_Image](#CP_Image)
* [CP_Sound](#CP_Sound)
* [CP_Font](#CP_Font)
* [CP_Color](#CP_Color)
* [CP_ColorHSL](#CP_ColorHSL)
* [CP_LINE_CAP_MODE](#CP_LINE_CAP_MODE)
* [CP_LINE_JOINT_MODE](#CP_LINE_JOINT_MODE)
* [CP_POSITION_MODE](#CP_POSITION_MODE)
* [CP_BLEND_MODE](#CP_BLEND_MODE)
* [CP_IMAGE_FILTER_MODE](#CP_IMAGE_FILTER_MODE)
* [CP_IMAGE_WRAP_MODE](#CP_IMAGE_WRAP_MODE)
* [CP_TEXT_ALIGN_HORIZONTAL](#CP_TEXT_ALIGN_HORIZONTAL)
* [CP_TEXT_ALIGN_VERTICAL](#CP_TEXT_ALIGN_VERTICAL)
* [CP_SOUND_GROUP](#CP_SOUND_GROUP)
* [CP_Vector](#CP_Vector)
* [CP_Matrix](#CP_Matrix)
* [CP_KEY](#CP_KEY)
* [CP_MOUSE](#CP_MOUSE)
* [CP_GAMEPAD](#CP_GAMEPAD)
* [CP_MAX_GAMEPADS](#CP_MAX_GAMEPADS)

# CP_BOOL
A TRUE (1) or FALSE (0) type.

# CP_Image
A type used to store loaded images. 

## Related
* [All Image Functions](Image)
* [CP_Image_Load](Image/#CP_Image_Load)
* [CP_Image_Draw](Image/#CP_Image_Draw) 
* [CP_Image_Free](Image/#CP_Image_Free)

# CP_Sound
A type used to store loaded sounds.

## Related
* [All Sound Functions](Sound)
* [CP_Sound_Load](Sound/#CP_Sound_Load)
* [CP_Sound_Play](Sound/#CP_Sound_Play)
* [CP_Sound_Free](Sound/#CP_Sound_Free)

# CP_Font
A type used to store loaded fonts.

## Related
* [All Font Functions](Font)
* [CP_Font_Load](Font/#CP_Font_Load)
* [CP_Font_Set](Font/#CP_Font_Set)
* [CP_Font_Free](Font/#CP_Font_Free)

# CP_Color
A type that stores red, green, blue, and alpha values of a color (RGBA). Each color is represented by a number between 0 and 255.

Some common colors are:
* black - CP_Color_Create(0, 0, 0, 255)
* white - CP_Color_Create(255, 255, 255, 255)
* gray 50% - CP_Color_Create(128, 128, 128, 255)
* red - CP_Color_Create(255, 0, 0, 255)
* green - CP_Color_Create(0, 255, 0, 255)
* blue - CP_Color_Create(0, 0, 255, 255) 

## Related
* [All Color Functions](Color)
* [CP_ColorHSL](#CP_ColorHSL)
* [CP_Color_Create](Color/#CP_Color_Create)

# CP_ColorHSL
A type that stores the hue, saturation, light, and alpha of a color (HSLA). Hue has a range of 0 - 360, Saturation and Light have a range of 0 - 100, and Alpha has a range of 0 - 255.

## Related
* [All HSL Color Functions](Color)
* [CP_ColorHSL_Create](Color/#CP_ColorHSL_Create)

# CP_LINE_CAP_MODE
# CP_LINE_JOINT_MODE
# CP_POSITION_MODE
# CP_BLEND_MODE
# CP_IMAGE_FILTER_MODE
# CP_IMAGE_WRAP_MODE
# CP_TEXT_ALIGN_HORIZONTAL
# CP_TEXT_ALIGN_VERTICAL
# CP_SOUND_GROUP
# CP_Vector
# CP_Matrix
# CP_KEY
# CP_MOUSE
# CP_GAMEPAD
# CP_MAX_GAMEPADS