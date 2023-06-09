Welcome to the ReShade_advancedfx wiki!

## About

ReShade_advancedfx is an addon for ReShade to connect HLAE baseFx mirv_streams to ReShade.

Please note that mirv_streams and thus this addon **only works with CS:GO!**

Advantages:
- better depth buffer and detection, based on the HLAE mirv_streams one
- effects are applied before the HUD would be drawn
- allows to limit ReShade to a specific stream and recording that stream as usual with mirv_streams

Problems:
- HLAE depth buffer is itself not perfect, so e.g. smokes are problematic just like with HLAE itself
- Currently MSAA still needs to be disabled in CS:GO video options

## Requirements

- HLAE 2.145.7 or newer: https://github.com/advancedfx/advancedfx/releases/latest
- ReShade 5.8.0 or newer with full-addon support: https://reshade.me/ ( https://reshade.me/downloads/ReShade_Setup_5.8.0_Addon.exe )
- ReShade_advancedfx addon for ReShade: https://github.com/advancedfx/ReShade_advancedfx/releases/latest

This guide currently assumes you are already familiar with HLAE mirv_streams and ReShade with HLAE a bit.

## Usage

### Initial installation and setup

#### Extraction / Installation

Create a folder `reshade` on your Desktop and move ReShade_Setup_5.8.0_Addon.exe inside and also put the contents of ReShade_advancedfx.zip inside.

Start the ReShade_Setup_5.8.0_Addon.exe in the `reshade` folder by double-clicking:
- Confirm the first pop-up with OK.
- Use the browser button to select the ReShade_Setup_5.8.0_Addon.exe in the `reshade` folder and then click Next
![image](https://github.com/advancedfx/ReShade_advancedfx/assets/3610128/bf2590b1-c512-4ab8-97ff-370102da5178)
- Select DirectX 9 and then click Next:  
![image](https://github.com/advancedfx/ReShade_advancedfx/assets/3610128/40f6e6d1-5a9a-426c-bae8-c9ab32a59090)
- Skip the Preset Selection by clicking Skip:  
![image](https://github.com/advancedfx/ReShade_advancedfx/assets/3610128/cd97f124-31b0-4491-803c-227a21fb82f2)
- Select the Shader packs you want (we used the default + Legacy at the bottom) and click Next 
- Confirm the Selection of the Shaders with Next
- Click Finish.

#### HLAE settings

- Open HLAE's Custom Loader.
- Set path to your csgo.exe as usual.
- You can use e.g. these command line options `-steam -insecure +sv_lan 1 -window -console -novid`
- Add AfxHookSource.dll of HLAE into the DLLs to inject as first DLL.
- Add d3d9.dll from the `reshade` folder as second DLL to inject
- Optional: set your mmcfg folder for CS:GO/HLAE to be used, by entering the path to the folder into the bottom box (environment variables) as follows: `USRLOCALCSGO=C:\path\to\your\mmcfg-folder`
- Click launch
- **Disable MSAA in CS:GO video settings!**

#### ReShade settings
- Open Reshade (HOME-key)
- Navigate to Add-ons tab
- Disable `Generic Depth` default addon!
- Make sure ReShade_advancedfx addon is enabled.
- Navigate to Home tab
- Click "Skip Tutorial" button if present
- Click "Edit global preprocessor definitions" button
- Add the following entries there (name on left box, value on right box):
 - RESHADE_DEPTH_INPUT_IS_REVERSED 0
 - RESHADE_DEPTH_LINEARIZATION_FAR_PLANE 255
 - Click outside to close / save
- Exit CS:GO!

### Every-day usage
- Launch CS:GO again form HLAE custom loader
- Open a demo

Enter this in console
```
mirv_streams add baseFx myShade
mirv_streams edit myShade reshade enabled 1
mirv_streams preview myShade
```

And start configuring the ReShade effects as you need for your myShade stream.

## Donations

If you want to donate, donate to the original ReShade author, for more information see https://reshade.me/