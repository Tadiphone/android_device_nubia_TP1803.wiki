**TP1803**, known to the media as **Nubia Mini 5G** is an OEM-unsupported Snapdragon 855+ powered engineering/concept device, distributed brand new in boxes in rather unspecified numbers, supposedly around thousand units. The most attractive characteristics are **secure boot off** state (at least the **SEC_BOOT1** fuse that controls most of verification, except MBA, modem and Qualcomm-controlled bootchain parts **isn't blown**), 5G modem, compact size and low pricing.

***

* [Device specs](https://docs.google.com/document/d/1L9iN0uMFwfTWCCdeRCWq9BEx9ONAWlQfJr3uVfhvD-E/)
* [System dump](https://git.rip/dumps/nubia/tp1803)
* [Raw firmware](https://drive.google.com/drive/folders/1PZcb8x5lUJpL8zSRouZqt-PnngTKiHNy)

***

Currently found hardware flaws that are unit specific are:
* [Little scratch-like areas](https://i.imgur.com/Ww6ezfH.jpg) under the glass around the front camera, most likely caused by production process responsible for handling the camera hole cut. Doesn't seem to affect front camera image. Visible mostly in bright light at an angle. Confirmed **1 unit** ~Tadi.
* Supposed extreme heating and dimmed, messed up backlight brightness behavior that is observed while changing the brightness level by either the slider and the kernel node. Confirmed **1 unit** ~SkyKing. Can be easily tested with root shell on the stock kernel: `for i in $(seq 4095); do echo $i > /sys/class/backlight/panel0-backlight/brightness ; cat /sys/class/backlight/backlight/brightness ; sleep 0.000001 ; done;` - on a proper unit it has to constantly increase the brightness, never push it down (make sure that backlight timeout is preferably 5 minutes in settings). **This unit died**, or at least its screen.
* Power button is acceptably wobbly (clicky and solid enough, but not as tight as volume buttons). Possibly all units? ~Tadi
* Max display brightness creates a bit of warmness in the bottom. Possibly all units? ~Tadi

Currently found all unit sw & hw flaws/characteristics are:
* The brightness difference between the value 1 and 5 in the linear kernel node starts at the value of 5. As much as this is trivial, it may cut a bit of usable brightness slider area. It can be possibly solved in kernel or mapped out in the framework. Confirmed by Tadi, awaits testing from others.
* **GPS is picky**. It works at random, no further debugging attempts have been made.
* Default offline charging implementation can't run with custom system, said to be an issue coming from vendor scripts.
* There's just two notification LED colors: green and red. Both are really dim, so not really reliable. Maybe an _OC_ is possible?
* Apps relying on DRM freeze on AOSP 10 GSI, including DRM Info app and Chrome. Widevine isn't present.
* Touch detection always stays at the same pressure and size levels, both `0.56`. The minimal distance of detected initial movement is around 1-2 milimeters.
* Low call loudspeaker volume, at least on matching stock CAF tag system image ~Tadi.
* _The default rear camera is extremely dim due to being forced to ISO 100._ Fixable by renaming `com.qti.sensor.nx629j_imx586.so` file in `/vendor/lib64/camera/` to `com.qti.sensor.tp1803_imx586.so`. Further exposure modifications are possible.
* _`IBootControl` **causes bootloops** on non-stock system images._ `/vendor/etc/vintf/manifest.xml` modification is required (the whole `hal format` section of IBootControl has to go away.
* _By default, the phh's GSI doubles the logarythmic brightness changes._ This requires a toggle to be clicked in the Treble App shipped with the GSI.
* _Stock ships with `persist.radio.multisim.config` set to `dsds` in vendor, so some systems may dislike it._ This is fixed by changing this prop to `ssss`, as it's a single SIM device.
* _Stock fastboot mode is really limited._ This is solved by flashing custom abl, that currently comes with few hiccups, but is otherwise more usable.