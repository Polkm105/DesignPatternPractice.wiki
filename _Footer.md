Testing [Hyperlink test](https://github.com/Polkm105/DesignPatternPractice/wiki/hyperlink-Test-page)

=CP_Image_CreateFromData()=
== Description ==
Creates a [[GSDP:GAM100/CProcessing/CP_Image|CP_Image]] from the given data

== Function Definition ==
[[GSDP:GAM100/CProcessing/CP_Image|CP_Image]] CP_Image_CreateFromData(int width, int height, unsigned char* pixelData);

==== Parameters ====
*width- (int) The width you want the created image to be (must correspond to the size of the data given)
*height- (int) The height you want the created image to be (must correspond to the size of the data given)
*pixelData- (unsigned char*) The data to use to create the new image

==== Return ====
*[[GSDP:GAM100/CProcessing/CP_Image|CP_Image]]- This function returns a new [[GSDP:GAM100/CProcessing/CP_Image|CP_Image]]

== Example ==
<syntaxhighlight lang='c'>
CP_Image justinFace = NULL;

void init()
{
  unsigned char pixelData[] = {
    255, 0, 0, 255, 255, 0, 0, 255, // 2 red pixels
    0, 0, 255, 255, 0, 0, 255, 255  // 2 blue pixels
  };


  justinFace = CP_Image_CreateFromData(2, 2, pixelData);
}

void update()
{
  CP_Settings_Background(CP_Color_Create(255, 255, 255, 255));

  int width = CP_System_GetWindowWidth();
  int height = CP_System_GetWindowHeight();

    // draws the top left quarter of the image
  CP_Image_DrawImage(justinFace, width / 2, height / 2, width, height, 255);
}

void shutdown()
{
  CP_Image_Free(justinFace);
}

</syntaxhighlight>

== Related ==                           
* [[GSDP:GAM100/CProcessing                               |Main Page                     ]]
* [[GSDP:GAM100/CProcessing/CP_Image                      |CP_Image                      ]]
* [[GSDP:GAM100/CProcessing/CP_Image_Load()               |CP_Image_Load()               ]]
* [[GSDP:GAM100/CProcessing/CP_Image_Free()               |CP_Image_Free()               ]]
* [[GSDP:GAM100/CProcessing/CP_Image_GetWidth()           |CP_Image_GetWidth()           ]]
* [[GSDP:GAM100/CProcessing/CP_Image_GetHeight()          |CP_Image_GetHeight()          ]]
* [[GSDP:GAM100/CProcessing/CP_Image_Draw()               |CP_Image_Draw()               ]]
* [[GSDP:GAM100/CProcessing/CP_Image_DrawAdvanced()       |CP_Image_DrawAdvanced()       ]]
* [[GSDP:GAM100/CProcessing/CP_Image_DrawSubImage()       |CP_Image_DrawSubImage()       ]]
* [[GSDP:GAM100/CProcessing/CP_Image_CreateFromData()     |CP_Image_CreateFromData()     ]]
* [[GSDP:GAM100/CProcessing/CP_Image_Screenshot()         |CP_Image_Screenshot()         ]]
* [[GSDP:GAM100/CProcessing/CP_Image_GetPixelData()       |CP_Image_GetPixelData()       ]]
* [[GSDP:GAM100/CProcessing/CP_Image_GetPixelBufferSize() |CP_Image_GetPixelBufferSize() ]]
* [[GSDP:GAM100/CProcessing/CP_Image_UpdatePixelData()    |CP_Image_UpdatePixelData()    ]]