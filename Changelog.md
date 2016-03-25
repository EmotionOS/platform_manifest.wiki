![](http://i.imgur.com/DpO99yT.png)

# _**Emotion AOSP Changelog**_


====================
     02-26-2016
====================


   * art/
bc97168 ART: make ART extension available only in 32bit for msm8996

   * device/samsung/trlte-common/
d28bb57 trlte-common: update init.te and add untrusted_app.te
c382c49 init.qcom: change go_hispeed_load permission

   * external/sepolicy/
88ee27a Add SElinux rules for /data/misc/trace
939027c su -> daemonsu

   * frameworks/base/
59b8bc7 FullBackup: Add handling for shared storage
3142c3a Merge remote-tracking branch 'AOKP/mm' into mm
64ec698 FWB: Battery light: 100% charged level (1/2)
10c53ab Show correct pinning message for accessibility
69d337f Show correct pinning message without navbar
e9c4a27 NotificationPanelView : Fix incorrect panel translation
c7a9d3d SystemUI: reset tile page after inactivity

   * kernel/samsung/trlte/
3e83a67 cpufreq/cpufreq_interactive.c: change go_hispeed_load permission this patch https://github.com/Emotroid-Rom/android_device_samsung_trlte-common/commit/dd41849927a64c9e651a3ddbe1aab78463063f69 need 0666 permission (temporary hack, revert this later)

   * packages/apps/Settings/
a09b5c0 Settings : Fix back button for sim card lock
55f5bd9 Settings: Battery light: 100% charged level (2/2)

   * packages/services/Telephony/
35582f8 Merge remote-tracking branch 'AOKP/mm' into mm

   * platform_manifest/
f3df499 track own sqlite

   * system/core/
b354853 ueventd: change go_hispeed_load permission

   * vendor/cmsdk/
8ebc8de cmsdk: send intent to intialize CMHW

====================
     02-25-2016
====================


   * build/
a73da84 Merge remote-tracking branch 'aokp/mm' into mm
17814db build: Fix reference to OPEN_JDK

   * device/samsung/trlte-common/
536c306 trlte: remove unnecessary permissions
bc0a9a7 trlte-common: update sepolicies
ef715b1 trlte: fix charging off mode

   * external/sepolicy/
0352bad Add policy to SELinux to allow ViPER4Android in enforcing mode
0f60dd3 Patch to allow SuperSU to run in SELinux enforcing a special thanks to @Chainfire for pointing me to the right places and @imoseyon for helping with the selinux rules
b5fb01d Allow sdcardd tmpfs read access.
94b9a8a vold: allow execute cp and rm
545ff65 Settings: Add option to disable logging
25bc715 Add permissions back to app / shell domains
58891d9 adbd: allow "adb pull /sdcard/"
7c3a194 Temporarily downgrade to policy version number

   * frameworks/base/
b0c4fb1 When the device boots up, netd works more than required
b4e3f5c9 SharedStorageAgent: fix off by 1
ce94665 Make accessing mWaitingForDrawn thread-safe
d26a9c9 Fix NPE in BaseStatusbar in onListenerConnected
f5b0f6a Alarm: Support devices using timerfd without CLOCK_POWEROFF_ALARM
2d6f943 Revert "Alarm: Don't use invalid timerfd alarm types"
1c415bd ActivityManager : Remove POWER_OFF_ALARM_MODE HOME_KEY button override
bd4f2d6 SystemUI: Listen for phone state change
decbebe Inflate custom notifications with the app's theme.
bb5fb86 Fix the NullPointerException
daa725d WifiTracker : Don't queue up duplicate messages for updating access points
73c2542 NetworkPolicyManager: Null check list of packages belonging to UID
e5e6269 SystemUI: Show lockscreen wallpaper if no album art is available
a0eaa49 QS: Show # of clients connected to hotspot
810f075 Automatic translation import

   * kernel/samsung/trlte/
bf04d55 cpufreq: use caf interactive governor
e9c990d msm: mdss: Adding lcd notifier
3352fdf msm: Add MSM Hotplug driver
53ee09a4 cpufreq: add zzmoove governor

   * packages/apps/Contacts/
13a402e Trigger BlockContactHelper's resource clean-up

   * packages/apps/ContactsCommon/
38d016c Expose method to clean up resources in BlockContactHelper

   * packages/apps/Messaging/
60ba9b6 Fix photo url's inclusion in lookup-encoded-uri
bbab6ea Use a hash set to manage listeners in LookupProvider Manager
4582746 Messaging: Fix some quick message ui issues

   * packages/apps/ROMControl/
7ae141f Merge remote-tracking branch 'AOKP/mm' into mm

   * packages/apps/Settings/
a8507c4 Split out drawable to separate from dashboard drawable
78be462 Break out text color value from commonly used color.
0a15d20 PowerUsage : Don't update if profile didn't change
8b9c50c Revert "Customize regulatory info."
554e99e Automatic translation import

   * system/core/
e3f3eda healthd: use timerfd if dev alarm not exist

   * vendor/cmsdk/
be21b28 Uncomment out getHotwordPackageNameInternal impl
53742f9 PerformanceManager : Ensure we clear calling identity
d4f99cb cmsdk: Update binder transaction tests for new interfaces.
d8be0b7 Automatic translation import

====================
     02-24-2016
====================


   * art/
fdbc583 art: fix dex2oat watchdog timeout

   * build/
93e55af Merge "build: Expose the usage of OpenJDK" into mm
6465b44 build: Expose the usage of OpenJDK
8c93843 fix zipname when the unicorn farts

   * device/samsung/trlte-common/
7b67511 Quiet mpdecision spam: core 1 status to offline

   * frameworks/base/
a7b1a83 Fw_base - Add a controller for in-call proximity sensor (1/3)

   * hardware/qcom/keymaster/
0919e4a keymaster: add msm8909 into support list

   * hardware/qcom/media-caf/msm8916/
f0608db Build mm-video-v4l2 on msm8909's

   * packages/apps/DeskClock/
a1de334 DeskClock : Don't set POWER_OFF_ALARM_MODE unecessarily

   * packages/apps/InCallUI/
3d366a4 InCallUI: clean up prox speaker code and improve usability
7615520 InCallUI: Add a controller for in-call proximity sensor (2/3)

   * packages/apps/Messaging/
5d32a6e Fix image and text binding issues in People & Options screen
cdee383 Fix image re-binding issues for contacts obtained via a LookupProvider

   * packages/apps/ROMControl/
a027f85 ROMControl: Don't override proguard printmapping

   * packages/services/Telephony/
799789d Telephony Service - Add a controller for in-call proximity sensor (3/3)

   * platform_manifest/
a281139 track qcom_sepolicy

====================
     02-23-2016
====================


   * build/
218eae7 Merge remote-tracking branch 'AOKP/mm' into mm

   * device/samsung/trlte-common/
bdb2daa fingerprint: Update
d5d5156 trlte-common: revert mpdecision stuff

   * external/ffmpeg/
ea5478c fix invalid linked for target atom , move x86-atom to atom

   * external/sqlite/
811e38e Update DL link in version file
8468602 Reduce sync safety levels from 3 to 1
4894fa7 sqlite: upgrade to SQLite 3.11.0
46e856f sqlite: upgrade to SQLite 3.10.2
d1956cc Reduce sync safety levels from 3 to 1

   * frameworks/opt/telephony/
9950d94 Merge "Fix the invalid number when the one on the other side hangs up" into mm

   * kernel/samsung/trlte/
12eb962 selinux: Android kernel compatibility with M userspace
33d8b4d selinux: extended permissions for ioctls
8f8b10b selinux: remove unnecessary pointer reassignment
9dea28c selinux: do not check open perm on ftruncate call
23682b9 selinux: enable genfscon labeling for sysfs and pstore files
13b6f7d selinux: enable per-file labeling for debugfs files.
c8f3632 selinux: Remove obsolete selinux_audit_data initialization.
d0f6ec9 Revert "SELinux: per-command whitelisting of ioctls"
ebbc429 Revert "SELinux: use deletion-safe iterator to free list"
00e0de2 Revert "SELinux: ss: Fix policy write for ioctl operations"

   * packages/apps/Messaging/
299e655 MessageQueue: Process pending messages per subscription
b606545 Add new colors and icon.

   * packages/apps/Settings/
37eb52a Merge remote-tracking branch 'AOKP/mm' into mm

   * packages/apps/Trebuchet/
3e6ed3e Trebuchet: Featured Apps uses themed composed icons and responds to theme changes

   * packages/services/Telephony/
b92fc09 Automatic translation import

   * platform_manifest/
bb9e62f track external_sepolicy

   * system/bt/
5db0f54 l2cap: ifdef checks for BLE_INCLUDED

   * system/core/
22ee60f Merge remote-tracking branch 'AOKP/mm' into mm

   * vendor/aokp/
64d2138 cm: sepolicy: allow kernel to read storage
7f8f62d init: add permissions for max_freq_hysteresis node
3348c03 apns: Net10 310410: Fix port


====================
     02-22-2016
====================


   * build/
135ae9c Revert "Revert "Add SuperSu to AOKP [2/2]""

   * device/samsung/trlte-common/
0e738c3 Revert "update audio configs files"
5ae4b7e Enable Full Screen Boot Animation for trlte Devices
1688caa Use 3GB dalvik heap and hwui memory (Originally 2GB)

   * frameworks/base/
a937d27 Revert "SystemUI: handle camera launch gesture from keyhadler"
963006e Merge remote-tracking branch 'AOKP/mm' into mm
b665824 Camera: Force HAL1 for predefined package list.
fa3a312 Fix for reboot on connecting to TV through HDMI.
787c1fe BT: Allow user processes to bind to HeadsetService in guest login
4206a49 audio: register for device shutdown notification
92a5c4b Pattern: Correct the web URL to remove the starting Chinese
6828b85 Performance: Postpone service restart during app launch.
65b65b2 bootanimation: Use CLOCK_MONTONIC for pthread
019bb3a base: Fix proximity check on power key
a8a84b3 close file in PersistentDataBlockService jni
32dec1d aapt: Hide "No comment for public symbol" warnings
5f9e165 Show SIM card settings in MSIM devices
fd788bd SystemUI: fix screentimeout tile icon disappearing
da1382c runtime: Handle prebundles on BOARD_NEEDS_VENDORIMAGE_SYMLINK.
db39a8e SystemUI: Make sure to dismiss after disabling ext kg focus.
9dd8769 SysUI: Keep sensitive notifications redacted for swipe
765364c services: Fix publishing of ime tile.
2a3bc87 SystemUI: handle camera launch gesture from keyhadler
a499e8d SystemUI: Dismiss external keyguard views on FP auth.
52478e2 SysUI: Don't blur when showing a Live lock screen

   * packages/apps/Settings/
318252d Add Kernel Adiutor to Settings Dashboard Credits to  fusionjack

   * vendor/aokp/
d2763ed Revert "Revert "Add SuperSu to AOKP [1/2]""

====================
     02-21-2016
====================


   * build/
0760b68 Merge remote-tracking branch 'AOKP/mm' into mm
af4c7d3 Revert "Add SuperSu to AOKP [2/2]"
ba70a8a roomservice: check recursively up the tree for deps
ecf9bf7 Merge remote-tracking branch 'aokp/mm' into mm
8026c9f ota_from_target_files: Don't validate data signatures with data wipe
2885e43 Merge "releasetools: Store the proper base64 release key in the target files" into mm
9365cbb Merge "Implement 'mmap' command" into mm
94d0378 Merge "repopick: Don't crash if change not found" into mm

   * device/qcom/common/
83fd4f1 power-8992: Fix build error and warnings
e41d02c init: Add msm8952-specific init extension library

   * device/samsung/trlte-common/
9ed2e09 quiet mpdecision spam re: core 1 status to offline
595ad36 Adjust fingerprint sensor size (same as shamus was)
ac98b3f recents should use hardware layers for its taskviews.
93e50bb lazy dextop + some prop settings for cores
a88e06e update audio configs files
2f7795c hush up now, gps (thanks niv71)
907227c fix derp
5540bfd Update fingerprint

   * external/boringssl/
e6a7906 boringssl: Fix compilation

   * external/stagefright-plugins/
32e5c38 stagefright-plugins: enlarge audio/video queue

   * frameworks/base/
7be2770 Suppress warnings of MultiDexLegacyAndException
e7c656f Camera2: Fix getInternalFormatSizes for depth
6ff8b77 Fix for launching App from Recent Apps on first click
21b413a Speed up the volume panel timeout
59bfdf0 Fix bugs : when user designate print range, NumberFormatException is occured.
1d7487b Return only if both playback and capture not present
5292b0c Camera: Force HAL1 for predefined package list.
83639be Fix for reboot on connecting to TV through HDMI.
feed88b BT: Allow user processes to bind to HeadsetService in guest login
75808e3 audio: register for device shutdown notification
8887187 Pattern: Correct the web URL to remove the starting Chinese
5bc99bb Performance: Postpone service restart during app launch.
fa0f27b bootanimation: Use CLOCK_MONTONIC for pthread
5172f6b base: Fix proximity check on power key
42d3f83 Performance Optimization: Align texture dirty rect
3f32ae1 Release SQLite page cache as much as it can
8ffc54d Sometimes property service is slow to respond.
42196ba Fix slow wifi connection from QS. Partially revert 0d6a1c445c98f67b4fd314b58d703ec1c28e5658
2abe5e0 SystemUI: FIX No sim - airplane mode padding
9987770 BatteryStats: fix wrong calculation of battery voltage
484a770 Fix merge
8cae25c FWB: Themes Tile (1/2)
b5d8f7d Merge remote-tracking branch 'aokp/mm' into mm
5eb11ea SystemUI: add volume tones back
e8da7cf Merge changes from topic 'CM' into mm
ecffa2a Merge "Revert "DndTile: Always open the detailed view"" into mm
9a8a45a SysUI: Show LLS when state is SHADE_LOCKED
abdcc2d SystemUI: add caffeine qs tile (1/2)
c5e344a update secure keyguard check
625b0d2 Revert "DndTile: Always open the detailed view"

   * packages/apps/CMFileManager/
ec22bb5 CMFilemanager: fix build without jack

   * packages/apps/Eleven/
bc1632e Codecleanup: Use Chained append calls to improve the performance
9af5f0c CodeCleanup : Remove redundant Type Casting
81cd344 Eleven: Synchronization on a non-final field 'mPauseLock'

   * packages/apps/LockClock/
753f27d LockClock: Enable all calendars during first time setup
1f1a0aa Don't warn about webkit

   * packages/apps/Messaging/
1261667 Messaging: Fix missing variable for local compilation

   * packages/apps/ROMControl/
6bc2d5e Fix restartSystemUI command
8a294d3 Merge remote-tracking branch 'aokp/mm' into mm
25eb09d Merge "ROMControl - Material light & colors" into mm
4e7bb12 Merge "ROMControl - Fix AppLauncher tab" into mm

   * packages/apps/Settings/
5d71a8a Merge remote-tracking branch 'aokp/mm' into mm

   * packages/apps/Snap/
0b3e472 Snap: fix camera hang on LGE G4 when flash got used
11f6404 Snap: Remove video snapshot size when not supported
5095288 Snap: Remove auto HDR option when not supported
2a95659 camera: Keep touch focus intact during back-to-back ZSL shots

   * packages/apps/SoundRecorder/
3f8c315 SoundRecorder: use sane bit operations

   * packages/services/Telephony/
91d0037 Merge remote-tracking branch 'aokp/mm' into mm

   * system/core/
2943ee3 Merge remote-tracking branch 'aokp/mm' into mm

   * vendor/aokp/
a65d346 Revert "Add SuperSu to AOKP [1/2]"
61f47ac Revert "recovery: default recovery updating to false"
cddde82 Cleanup APN list for Norway

   * vendor/cmsdk/
6b8a2d8  CMSDK: Themes  Tile (2/2)

====================
     02-20-2016
====================


   * device/samsung/trlte-common/
b1e8eaf trlte: fix offmode charging

   * frameworks/base/
8aeb988 SysUI: Call dismiss() in executeAfterKeyguardGoneAction
80f873d framework: Log applied theme when apps crash
574b6fe Screen Pinning: Show correct text for on screen nav.
c41bd87 SysUI: Wait for keyguard gone before starting activity
73c1301 DreamManager: only notify power manager if lid state changes
c042ebd SystemUI: disable QS tile Edit mode on screen off
633cf97 bootanimation: Move the bootanimation playaudio code
2bb9bb0 Recents : Don't show clear all if no tasks
3c866e9 SystemUI: Don't update if HeadsUp is disabled
8251f7a Frameworks: Allow/Prevent notification light in Zen mode (1 of 3)
2225bdd Automatic translation import
940cdcb Revert "SystemUI: survive notification update spam"
dd5fdd4 Add wakelock option for flashlight
9fbdab8 AudioService: Prevent crash when there is no music app
275e2ef AudioService: don't launch music player while in call
25d87db Do not start music app when headset is unplugged
7d9810a AudioService: launch default music player on headset connect [2/3]
0055413 SystemUI: Switch to AOSP CHARGING_SOUNDS_ENABLED
747e082 SysUI: Don't show LS wallpaper if LLS is available
ab6b5d4 SysUI: Show LLS when state is SHADE_LOCKED
4a3cfba SystemUI: add caffeine qs tile (1/2)
fcfb06e update secure keyguard check
830768e Revert "DndTile: Always open the detailed view"
a4fbb58 Keyguard: disable debug

   * frameworks/native/
b0cda68 binder: MemoryHeapIon: Fix size_t vs integer formatting mismatch

   * hardware/qcom/fm/
2eec31e Merge branch 'changes_from_cm12.1' into HEAD
92871d4 FMRecorder : Save to a private temporary file while recording
10f12bc Fm : Update India bands
db904f4 Automatic translation import
505678b Automatic translation import
d1e021c Automatic translation import
691981c Automatic translation import
d4fac5f Automatic translation import
526d909 Automatic translation import
d0c1142 Automatic translation import
5af5a12 FMRadio : Fix headphone icon
77e07b7 FMRadio : Fix settings UI bugs
a006984 Fix camel case
893a0d7 Fix compile
2259d4d FMRadio : Localization of band types
6265c14 Automatic translation import
5fa1a69 Automatic translation import
282af6b FMRadio : improved band selection
ad34b71 FMRadio : cleaned up band selection code
67a026b Automatic translation import
bcf0e3b FMRadio : Select band based on country
d4d8237 Automatic translation import
d66f3a7 Automatic translation import
a3161fd FMRadio : Keep track of scanned frequencies in service
4149330 Automatic translation import
3a71df1 FMRadio : Ensure scan state is kept in sync
0f42b8e Automatic translation import
ee5cf3a Automatic translation import
24a21c0 FM: The collect channel disappear when quit FM
0031ad5 Automatic translation import
ea1f7ff Automatic translation import
7917505 Fix status text to reflect when FM is enabled.
57e98f0 Automatic translation import
5ab904c Automatic translation import
0a446a8 FM: fix mRadioTextScroller usage in transmitter activity
31d6260 Automatic translation import
19b868f Automatic translation import
6085325 Automatic translation import
5d39c2e FM: respect hw.fm.internal_antenna
fa75ffe Automatic translation import
d991d7b FMRadio : Launch station list automatically after scan
3a9393e Automatic translation import
d559652 Automatic translation import
dde1c56 Automatic translation import
273065f Automatic translation import
48d5b35 FM: reenable radio text visibility after station info updated
c41b123 FM: Store tag num/value in sequence
ae7d8f7 FM: always use overlay default country
755c888 FM: retune last frequency when resume after call
e891e05 FM2: one more missing materialization change
d6e574c FM2: missing materialization changes
57acd44 fmapp2: materialize
ad29d8e FM: fixup strings
e3b4e15 Automatic translation import
ec4417d New Material icon
4333202 Move Indonesia entries to arrays
927bc64 Automatic translation import
3e46fe5 FMRadio: add Indonesia
675e11a Automatic translation import
1fb3b50 Automatic translation import
e7cb9ef Automatic translation import
07459c7 FM: Add property to force use internal antenna
2218e46 Automatic translation import
755c033 FM: Cleanup resources
deb3827 FMRadio : Switch file extension to aac
2a46c79 FMRadio : Call unregister in onPause
db62a93 Scanned frequencies are saved in ascending ordering
3451ea4 FmRadio : Re-add RDS fields to UI
2c17669 Fm : Make default country an overlay
d20ffc5 Fm : Restore seek arrows
8a566c1 FMRadio : Re-vamp UI
d26b556 FM: jni: Fix compile error with TARGET_QCOM_NO_FM_FIRMWARE
7303108 fmapp2: new launcher icon by LeopardSurd
2b99701 jni: Skip loading FM firmware if requested
2d14476 FM2: Update notification to use notification builder
9749993 Break bootclasspath dependency
36ed7f8 Allow library to be used by apps directly

   * packages/apps/ROMControl/
b340d58 Merge remote-tracking branch 'AOKP/mm' into mm

   * packages/apps/SoundRecorder/
493a907 SoundRecorder: fix menu behavior on devices with hardware menu button

   * packages/apps/ThemeChooser/
ac66e05 ThemeChooser: update preview packages names

   * packages/services/Telephony/
a607b8b Single digit MMI codes invalid.
86991b3 Automatic translation import
43f763f PhoneToggler: persist nw mode change

   * platform_manifest/
041e048 track own system_core

   * system/core/
3d09702 healthd: Reduce permissions needed for alarm tracking
f90676c healthd: Reboot to Android when off mode charger timer expires
7704c0d healthd: Separate power off alarm implementation into MSM specific HAL
453cece healthd: Support alarm in power off charging mode
554bfff init: Android.mk: don't build  libext4_utils_static twice
e8f2a03 charger: Show all charger animations
3de69b2 fastboot: add -R, --reboot switch

====================
     02-19-2016
====================


   * packages/apps/LockClock/
398ffe0 LockClock: Disable event calendars dialog if no calendars
c5bb591 LockClock: fix crash in calendar selection

====================
     02-18-2016
====================


   * device/samsung/trlte-common/
dd41849 trlte-common: Disable hispeed_freq while screen is off
1b4d297 trlte-common: use cm powerhal
18ed1fa trlte-common: GPS debugging set to none
23aec80 trlte-common: shim libqc-opt.so
c62dc75 trlte-common: Support Fingerprint Hardware [1/3]

   * external/libtar/
9d133fd libtar: Store gzFile in a global to avoid non-portable casting

   * frameworks/base/
b9038df Fix show charging speed on Keyguard

   * frameworks/opt/telephony/
bef9edc GsmMmiCode: Fix USSD NPE
673186f For NV-based devices like CDMA only devices, ignore ICC Card status change EVENT.
92a65c9 DcSwitchStateMachine: support RILs not implementing REQUEST_ALLOW_DATA
46fb487 Suppress error pop-ups for single digit dials.

   * hardware/qcom/media-caf/msm8996/
6316605 vidc: Fix makefiles

   * hardware/ril-caf/
01c8bfb Merge tag 'LA.BF64.1.2.2-03240-8x94.0' into HEAD

   * kernel/samsung/trlte/
af6ffb7 fingerprint: Update fingerprint drivers [2/3]

   * packages/apps/CMFileManager/
a0cd1ee CMFileManager: Don't show access mode pref on unrooted devices

   * packages/apps/InCallUI/
4551f15 Re-add call recording feature.
afffa68 Automatic translation import

   * packages/apps/Settings/
486d8d3 SIM: Only trigger sub updates if the lifecycle isn't ending
bc7d8ff DevelopmentSettings: initialize recovery update property at boot
b8f4abc Settings: Only show multi-sim card configuration for owners
dc10660 Settings: Allow/Prevent notification light in Zen mode (2 of 3)
29daacb Settings: Fix ethernet data usage tab crash
8f7be32 Add ability to ignore interruptions while active media playback
b157557 Settings: Add CMGlobalSettingSwitchPreference
7fd4f2a Settings: hook up volume tone preference to CMSettings
8627b68 Automatic translation import
99b4e3f Settings: launch default music player on headset connect [1/3]
7e75a14 Remove duplicate charging sounds option

   * packages/apps/Snap/
28c3ed1 Snap: Fix filtering of unsupported HFR/HSR modes
83b1417 SnapdragonCamera: Fix HSR recording
5d2bcdb SnapdragonCamera: Remove bitrate and framerate scaling for HFR
2ecc5b9 SnapdragonCamera: Fix timelapse recording
063146d SnapdragonCamera: Enable audio recording for HSR videos
bc112a1 SnapdragonCamera: Scale up bitrate for HSR recordings
e7098d8 Snap: Don't crash if user saved preference is not valid
2fbbd8c Snap: Cleanup flash icons
4671961 SnapdragonCamera: Implementing SelfieFlash feature

   * packages/apps/SoundRecorder/
ebf0748 SoundRecorder: sign with platform key

   * packages/apps/Trebuchet/
9be4dbb Trebuchet: Don't do reveal animation from apps/widgets to overview

   * packages/services/Telecomm/
22c32ad telecomm: Support DSDA without LCH

   * packages/services/Telephony/
f850c0e Single digit MMI codes invalid.
5330cf7 Automatic translation import
9174300 PhoneToggler: persist nw mode change

   * system/core/
d0b08a7 init: Android.mk: don't build  libext4_utils_static twice
ddd7a54 charger: Show all charger animations
5d52980 fastboot: add -R, --reboot switch

   * system/vold/
73ed08e Fix ioctl parameter

   * vendor/cmsdk/
1b0e032 PerformanceManager : Keep in sync with low power mode
468f12a CMSDK: Allow/Prevent notification light in Zen mode (3 of 3)
4dc06bb Automatic translation import
61a6533 cmsdk: launch default music player on headset connect [3/3]
2e419d3 cmsdk: Deprecate POWER_NOTIFICATIONS_ENABLED setting
592e26b CMSDK : Add caffeine tile (2/2)

   * vendor/samsung/
2adb0ce To avoid missing symbols errors w/vendor/lib/libqc-opt.so:
abeec78 trlte-common: Add Fingerprint libraries [3/3]


February- 18 -2016

   * device/samsung/trlte-common/
dd41849 trlte-common: Disable hispeed_freq while screen is off
1b4d297 trlte-common: use cm powerhal
18ed1fa trlte-common: GPS debugging set to none
23aec80 trlte-common: shim libqc-opt.so
c62dc75 trlte-common: Support Fingerprint Hardware [1/3]

   * external/libtar/
9d133fd libtar: Store gzFile in a global to avoid non-portable casting

   * frameworks/base/
b9038df Fix show charging speed on Keyguard

   * hardware/qcom/media-caf/msm8996/
6316605 vidc: Fix makefiles

   * hardware/ril-caf/
01c8bfb Merge tag 'LA.BF64.1.2.2-03240-8x94.0' into HEAD

   * kernel/samsung/trlte/
af6ffb7 fingerprint: Update fingerprint drivers [2/3]

   * packages/apps/Snap/
28c3ed1 Snap: Fix filtering of unsupported HFR/HSR modes
83b1417 SnapdragonCamera: Fix HSR recording
5d2bcdb SnapdragonCamera: Remove bitrate and framerate scaling for HFR
2ecc5b9 SnapdragonCamera: Fix timelapse recording
063146d SnapdragonCamera: Enable audio recording for HSR videos
bc112a1 SnapdragonCamera: Scale up bitrate for HSR recordings
e7098d8 Snap: Don't crash if user saved preference is not valid
2fbbd8c Snap: Cleanup flash icons
4671961 SnapdragonCamera: Implementing SelfieFlash feature

   * packages/apps/SoundRecorder/
ebf0748 SoundRecorder: sign with platform key

   * packages/apps/Trebuchet/
9be4dbb Trebuchet: Don't do reveal animation from apps/widgets to overview

   * packages/services/Telecomm/
22c32ad telecomm: Support DSDA without LCH

   * system/vold/
73ed08e Fix ioctl parameter

   * vendor/samsung/
2adb0ce To avoid missing symbols errors w/vendor/lib/libqc-opt.so:
abeec78 trlte-common: Add Fingerprint libraries [3/3]

February- 17 -2016
Initial release