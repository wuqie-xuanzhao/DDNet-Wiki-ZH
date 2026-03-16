# GFX Troubleshooting

> **来源**: DDNet Wiki (English)
> **原始标题**: GFX Troubleshooting

---

<translate>
<!--T:1-->
There are numerous graphics (GFX) related bugs users encountered. Not all are fixable, but might have workarounds.
This site is there to collect these to help those encountering the same issues.

For general troubleshooting guidance also refer to the article [Troubleshooting](Troubleshooting).

== Game not starting == <!--T:2-->

<!--T:3-->
Generally there are two different types of users encountering these problems. Users with old computers (2015 and older) and users with new computers.

</translate>

<translate>
=== For users with older computers === <!--T:4-->

<!--T:5-->
Usually it’s enough to force OpenGL 1.x and the game should start.
Do this by editing `settings_ddnet.cfg` that is located inside the config directory ([is the DDNet config, config directory or save directory?](FAQ#Where)(Special:MyLanguage/FAQ#config-dir)).
Make sure no DDNet Client is running (best is you even check in the Task-Manager or reboot your system first).
At the bottom of this file add a new line containing:

 <!--T:6-->
 gfx_gl_major 1; gfx_backend opengl
If you are using Steam, you can also pass it as Steam start parameter with `"gfx_gl_major 1; gfx_backend opengl"` (**including** the `"`) (Right-click DDNet in Steam → Properties → Start arguments).

<!--T:7-->
If all this still does not help, you can still fallback to software rendering. Software rendering means it runs all graphics calls on your CPU instead of your GPU. This results in far less FPS, but might still be playable with some tweaks. Grab the latest 64-bit version of ddnet from https://ddnet.org/downloads. Now download and install [7-Zip](https://www.7-zip.org/). Download the latest Mesa for Windows from https://github.com/pal1000/mesa-dist-win/releases
which should be named like this: `mesa3d-xx.y.z-release-mingw.7z`.
Unpack the DDNet client somewhere and unpack mesa. From Mesa move all `.dll` files from the `x64` directory inside the DDNet client’s directory. So all `.dll` files are next to `DDNet.exe`. If you did everything right it should start the client again, if not try to add the following line at the end of the `settings_ddnet.cfg` file:

 <!--T:8-->
<pre>gfx_backend Vulkan</pre>

=== For users with new computers === <!--T:10-->

<!--T:11-->
Usually this is caused by bad drivers. You should check the manufacturers website for the newest drivers
([AMD](https://www.amd.com/en/support), [NVIDIA](https://www.nvidia.com/download/index.aspx?lang=en-us), [Intel](https://www.intel.com/content/www/us/en/download-center/home.html)). For Intel also note this article: [Warning: Installing This Graphics Driver From Intel May Overwrite Customizations From Your Computer Manufacturer (OEM)](https://www.intel.com/content/www/us/en/support/articles/000058958/graphics.html).
If it’s still crashing you should try to use Vulkan.
Do this by editing `settings_ddnet.cfg` that is located inside the config directory ([is the DDNet config, config directory or save directory?](FAQ#Where)(Special:MyLanguage/FAQ#config-dir)).
Make sure no DDNet Client is running (best is you even check in the Task-Manager or reboot your system first).
At the bottom of this file add a new line containing:

<!--T:12-->
<pre>gfx_backend Vulkan</pre>
If you are using Steam, you can also pass it as Steam start parameter with `"gfx_backend Vulkan"` (**including** the `"`) (Right-click DDNet in Steam → Properties → Start arguments).

</translate>

<translate>
==Some text is invisible with the Vulkan backend == <!--T:13-->

<!--T:14-->
[graphics bug with missing text|center](thumb|Vulkan)(File:Vulkangraphicsbug.jpg)

<!--T:15-->
Users with an AMD card reported this and it’s caused by AMD driver from 2021. Just visit and download a driver from March 2022 or newer from https://www.amd.com/en/support.
If there is no driver from 2022 you should switch back to OpenGL, you sadly cannot use Vulkan then. Inside the client paste `gfx_gl_major 3; gfx_gl_minor 3; gfx_backend opengl` in the F1 console and restart the client.

==Some text looks broken == <!--T:16-->

<!--T:17-->
[Cortex-Overlay makes text unreadable|center](thumb|Razer)(File:Razer-Cortex-Overlay.png)

<!--T:18-->
Some users reported broken text, e.g. text that is unreadable as if the text was stretched.
This is caused by external overlays. Most people with this problem reported they used the "Razer Cortex" overlay. Disabling/uninstalling fixed the problem.

##  Client crashes with Vulkan "device lost" error 
The "device lost" error when using Vulkan can have many different causes. Most likely your graphics driver is outdated or broken. Make sure that you installed the latest release version of your graphics drivers. Avoid alpha, beta or nightly driver versions unless stable release versions do not work. It's also important to *Restart* your system after updating your graphics drivers (not *Shutdown*, which works differently).

Also refer to the section [FPS, stuttering or other problems](Low)(Special:MyLanguage/GFX_Troubleshooting#low-fps-stuttering-or-other-problems) below for other possible fixes.

If nothing helps, you should switch back to OpenGL, you sadly cannot use Vulkan then. Inside the client paste `gfx_gl_major 3; gfx_gl_minor 3; gfx_backend opengl` in the F1 console and restart the client.

==Client randomly crashes with an Intel GPU == <!--T:19-->

<!--T:20-->
Usually DDNet has a strong fallback system for Intel GPUs on Windows as they often caused bugs with OpenGL 2.1.
If you have a recent Intel GPU you can simply switch to Vulkan in the graphic settings inside the client.
Else paste `gfx_gl_major 2; gfx_gl_minor 0; gfx_backend opengl` in the F1 console of the client and restart the client.

</translate>

<translate>
==Low FPS, stuttering or other problems == <!--T:25-->

<!--T:26-->
These problems can be caused by many things, most commonly stuttering is caused by a bad driver or overheating of some component.
Here is a guide that can help eliminate these kind of problems:
*Update all drivers, and the operating system to latest version. On Windows go in the Windows safe mode and uninstall the graphics driver using [DDU](https://www.guru3d.com/files-details/display-driver-uninstaller-download.html) (not open source, please replace it with a similar tool) or similar tools and then install the latest driver from the manufacturer's website. This can fix more problems than you could guess.
*For Windows:
**Restart Windows using the *Restart* button (not *Shutdown*). This will clear some caches.
**Set Windows to high performance mode in the power settings.
**Perform general Windows maintenance. Open `cmd` as admin:
**#Enter `dism /Online /Cleanup-image /Restorehealth`, press enter, wait until it's done.
**#Enter `sfc /scannow`, press enter, wait until it's done.
**#Repeat 1. and 2. until both commands say that no errors were found.
*Clean your computer's coolers. Remove any kind of dust with some air pressure (better don't use a vacuum cleaner because of electric charges). Watch if temperatures of the hardware components are below their proclaimed threshold.
*Make sure the hardware (e.g. the graphics card) is properly plugged in.
*Try to lower the refresh rate in the client (`cl_refresh_rate`, `gfx_refresh_rate`).
*Close all other software (e.g. Discord, Steam, Mouse/Keyboard tools).
*Unplug all USB devices that you don't need (USB sticks, controllers etc.).
*Try a different renderer in the DDNet client (*Settings* → *Graphics* → *Renderer*).

==Absolutely nothing helps == <!--T:21-->

<!--T:22-->
If you are sure you did everything correct and nothing helped, report this bug in the #bugs channel on the [DDNet Discord server](https://ddnet.org/discord). You are the first encountering this situation. The only known modern GPU that caused problems is an AMD Ryzen 3 2200g, if you don’t use the AMD beta drivers (confirmed with Adrenalin 22.5.1 Recommended (WHQL)).
You can simply switch to OpenGL backend, see [text is invisible with the Vulkan backend](Some)(Special:MyLanguage/GFX_Troubleshooting#some-text-is-invisible-with-the-vulkan-backend). Else you have to accept using an OpenGL 1.x backend as described in [users with older computers](For)(Special:MyLanguage/GFX_Troubleshooting#for-users-with-older-computers).
It’s also quite possible that the problem is not graphics-related. Add an exception in your antivirus software for DDNet. Make sure you use a recent Windows/Linux/macOS version and install all available updates for your operating system. Always try 64-bit versions first as they are more tested.

==Some ingame tiles are invisible or look broken == <!--T:23-->

<!--T:24-->
You are probably using an old GPU, see [users with older computers](For)(Special:MyLanguage/GFX_Troubleshooting#for-users-with-older-computers) for the solution.
</translate>