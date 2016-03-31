![](http://i.imgur.com/DpO99yT.png)

# _**Emotion AOSP Changelog**_


====================
     03-31-2016
====================


   * device/samsung/trlte-common/
dfa6648 trlte-common: Allow Snap to use mediaserver
efacf76 trlte-common: update overlay for snap camera
e28dc33 init.qcom.rc: clean up

   * frameworks/base/
24304fd SystemUI: HeadsUp whitelists (2/3)
b43652d SystemUI: HeadsUp blacklists (2/3)
d0b832b LiveLockScreenController: Fix derp
3544fe3 Make task manager button themeable
a8daa9a Add emergency calls only string
916cddb Update task manager icon
7d73dd9 Improve expanded header icon padding
21f138b Fix Task manager icon layout and get rid of QS emergency calls only text
4da099d LLS: Add LiveLockScreenController
e73c8bc Fix incorrect behavior for statusbar and quicksettings panel
b901181 set default journal mode to TRUNCATE, not PERSIST
faee6e7 Fix ownership for files/folders created by ExternalStorageProvider on ext4/f2fs
288ef38 HeadsUp: add timeout option (1/2)

   * frameworks/opt/telephony/
53f6b4c Fix LTE attach issue due to wrong initial attach profile.

   * packages/apps/Bluetooth/
8c5b9fe Merge branch 'LA.BF.1.1.3_rb1.11' of git://codeaurora.org/platform/packages/apps/Bluetooth into cm-13.0

   * packages/apps/BluetoothExt/
9292fb9 Merge branch 'LA.BF.1.1.3_rb1.11' of git://codeaurora.org/platform/vendor/qcom-opensource/bluetooth into cm-13.0

   * packages/apps/CMFileManager/
de3fb3d Default file manager fails to search files with Russian file name

   * packages/apps/FMRadio/
f9e74ef Fix force close when Google Play Music is not installed

   * packages/apps/Settings/
1a41218 LLS: Add LiveLockScreenSettings to ENTRY_FRAGMENTS
ae3b6da Settings: implicitly link to lls settings
1cc73e5 HeadsUp: add timeout option (2/2)
63c5f6b Settings: HeadsUp whitelists (3/3)
3c888b1 Settings: HeadsUp blacklists (3/3)

   * packages/inputmethods/LatinIME/
3b29d2a LatinIME: Disable Hungarian spell checking
4901deb LatinIME: Add Bulgarian, Georgian and Ukrainian wordlists

   * packages/services/LiveLockScreenService/
191efc4 LLS: Add live lock screen service [2/4]

   * packages/services/Telephony/
59da08a Phone: Sprint MWI Quirk: Phantom message wait indicator workaround

   * platform_manifest/
e669f2d This is Emotroid
ce1ddf1 LLS: Add live lock screen service [4/4]

   * prebuilts/cmsdk/
3094da8 prebuilts/cmsdk: Update release api text for LL.

   * system/bt/
ef16766 Merge branch 'LA.BF.1.1.3_rb1.11' of git://codeaurora.org/platform/system/bt into cm-13.0

   * system/core/
95e51ce sched_policy: zero proc_name buffer before populating

   * vendor/cmsdk/
1a1df2a LLS: add type
30521c0 cmsdk: add live lock screen settings action intent
fb38678 LLS: Add live lock screen service [1/4]
2e09be3 CMSettings: HeadsUp whitelists (1/3)
351e20f CMSettings: HeadsUp blacklists (1/3)

   * vendor/emotion/
7be6f89 LLS: Add live lock screen service [3/4]
7711a3a LatinIME: Refresh remaining dictionaries
380b3c1 vendor: update sepolicy
95a0707 vendor: sepolicy for kcal
5b76328 sepolicy: fix two new denials
1f8f00e vendor: update changelog

====================
     03-30-2016
====================


   * cts/
cbaad06 Merge "Any charging device will stay awake during CTS" into marshmallow-cts-release
3e4e12c Any charging device will stay awake during CTS

   * frameworks/base/
b408c80 Fix NullPointerException
64686b8 Fix headsup notification setting (peeking) resetting on reboot
136c275 SystemUI: improve tile vertical padding
83abfcb SystemUI: set number of QS rows (1/2)
0779c05 Set number of tile columns [1/2]
aa14dbb Option to show four tiles per row This also reduces the size of the ripple when using 4 tiles per row

   * frameworks/opt/telephony/
76a36c4 telephony: Add oldril feature setPrefNwTypeOnUnsolConnected.
369603a Revert "Fix the invalid number when the one on the other side hangs up"

   * hardware/samsung/
5608dcb libril: Remove RIL_REQUEST_DIAL_EMERGENCY

   * kernel/samsung/trlte/
9069d91 Merge pull request #3 from Senthil360/patch-2

   * packages/apps/DeskClock/
3be951a Wrap some view id lookups that layers could break
84ec21f Revert "AlarmActivity: Fix NPE temporary by removing animations"
e23d170 Automatic translation import

   * packages/apps/InCallUI/
e4aa161 Automatic translation import
78944e2 Automatic translation import

   * packages/apps/ROMControl/
4d0970d Tiles: change text by numbers
4867f8b NotificationsDrawerFragment: fix compile error
2f747a7 values: update Spanish translation
4aef30a AE: set number of QS rows (2/2) PS2: change strings back
08ff0d7 Set number of tile columns [2/2]

   * packages/apps/Snap/
6058c38 Fix histogram not being hidden after disabling it.
6611f21 Beautify and optimize histogram view.

   * packages/inputmethods/LatinIME/
4ca397b Fixing layouts and adding 5th row to QWERTZ.
8c5a61b Add 5th number row to keyboard.

   * packages/services/Telephony/
046fb1c Automatic translation import

   * vendor/emotion/
08e6d18 vendor: don't copy cm sdk version to build.prop
ef86cdb Prebuilt: Delete mgerrit * we don't use it
cabc47d Prebuilt: Add AdAway * AdAway-release_Build-Mar.11.2016.apk
fbb830d Kernel Adiutor: update

====================
     03-29-2016
====================


   * cts/
90ea1ef Merge "DO NOT MERGE: Increase AdoptableHostTest timeout." into marshmallow-cts-release
34bb9fd DO NOT MERGE: Increase AdoptableHostTest timeout.

   * device/qcom/common/
41b58e4 power: Encode optimization
5436ef0 power: Modify camera encode/preview hint
032f125 power: Enable camera preview hint in powerhal
1915eb6 power: Add and update resources for encode powerHAL
c798dcf power: Introduce 8996 specific handling
cd39e2e init: Add MSM-specific init extension library for msm8996

   * frameworks/base/
342b2a5 SystemUI: remove deleted broadcast receiver
ef304aa Revert "base: AOKP start up strings"
e17d111 pm: Don't call into AppSuggestManager before service available.
4fa1ebd Don't block wake locks for required always-on system apps
18d83ff Frameworks AppOps: Enable MODE_IGNORED for OP_WAKE_LOCK
82bb185 SystemUI: stop hiding hotspot & color inversion tiles
2067b54 Automatic translation import

   * hardware/samsung/
d82d1d6 ril: fix libril if we don't overwrite the header in our device tree
c694ff0 libril: Move vendor commands header

   * kernel/samsung/trlte/
816608f Update deadline-iosched.c

   * packages/apps/BluetoothExt/
835ae50 hiddTestApp: disable from launcher

   * packages/apps/Messaging/
0132f00 Messaging: Fix file mode
503af9b Automatic translation import
a831659 Messaging App is crashing when storage  memory is full

   * packages/apps/Settings/
043f4b4 Settings: Fix one-time vibration intensity restore
ce98bca Settings: Fix selinux and Setupwizard OnBoot, crash on first boot
3fe6d24 Fix systemUI restart command
890d994 Settings: reflect/inform user of disabled wakelock appop
2165cd6 Automatic translation import

   * packages/apps/Snap/
bf93e1b Automatic translation import
98a1a3c Protect against multiple shutter callbacks per frame in longshot mode.
d525fe3 Re-enable processing of drawable state.

   * packages/providers/DownloadProvider/
ed04a8a Automatic translation import

   * vendor/cmsdk/
acaffd1 cmsdk: Add hidden interface for getService on AppSuggestManager.
399dab9 Automatic translation import
3fbaeab Fix: "cmsdk: Mandate partner feature xml's for service implementation."

   * vendor/emotion/
72f0d4a cmsdk_common: Move ro.cm.display.version to its place
3f94fda Common: Don't build CyanogenSetupWizard
021aabd Prebuilt: Savoka-kcal is presigned
ceec377 cmsdk_common.mk: cm is the author

====================
     03-28-2016
====================


   * cts/
90ea1ef Merge "DO NOT MERGE: Increase AdoptableHostTest timeout." into marshmallow-cts-release
34bb9fd DO NOT MERGE: Increase AdoptableHostTest timeout.
664155a Merge "Temporarily disable com.android.cts.cpptools.RunAsHostTest#testRunAs" into marshmallow-cts-release
bb9317a Temporarily disable com.android.cts.cpptools.RunAsHostTest#testRunAs
1205c12 Merge "Fix issues in SensorBatchingTests" into marshmallow-cts-release
9ac7d3e Fix issues in SensorBatchingTests
f6672c0 Merge "DO NOT MERGE ANYWHERE: Bumping CTS 6.0 to R5" into marshmallow-cts-release
a6d2f6b DO NOT MERGE ANYWHERE: Bumping CTS 6.0 to R5

   * device/qcom/common/
41b58e4 power: Encode optimization
5436ef0 power: Modify camera encode/preview hint
032f125 power: Enable camera preview hint in powerhal
1915eb6 power: Add and update resources for encode powerHAL
c798dcf power: Introduce 8996 specific handling
cd39e2e init: Add MSM-specific init extension library for msm8996

   * device/samsung/qcom-common/
092b370 Automatic translation import

   * device/samsung/trlte-common/
484f63d Added Missing Camera Lib
4461f31 trlte-common: Fingerprint - Add quotation marks missing

   * frameworks/base/
e17d111 pm: Don't call into AppSuggestManager before service available.
4fa1ebd Don't block wake locks for required always-on system apps
18d83ff Frameworks AppOps: Enable MODE_IGNORED for OP_WAKE_LOCK
82bb185 SystemUI: stop hiding hotspot & color inversion tiles
2067b54 Automatic translation import
2829197 JobScheduler: handle connectivity action in bg looper
ef6e1cf Correctly init code cache path for RS
302de80 Make BluetoothManagerCallback oneway to prevent waiting on response
dec7833 NullPointerException when starting VoiceInteractionManagerService

   * hardware/qcom/fm/
7f9e252 Automatic translation import

   * hardware/samsung/
812f99c Automatic translation import

   * packages/apps/AudioFX/
f2e65d6 Automatic translation import

   * packages/apps/BasicSmsReceiver/
dcf25e2 Automatic translation import

   * packages/apps/Bluetooth/
d7199f6 Automatic translation import

   * packages/apps/BluetoothExt/
835ae50 hiddTestApp: disable from launcher
8c812f6 Automatic translation import

   * packages/apps/Browser/
6cbb497 Automatic translation import

   * packages/apps/CMFileManager/
ef48c44 Automatic translation import

   * packages/apps/CMWallpapers/
01dbbfe Automatic translation import

   * packages/apps/Calendar/
0f26215 Automatic translation import

   * packages/apps/Camera2/
09b03eb Automatic translation import

   * packages/apps/CellBroadcastReceiver/
d08c6e7 Automatic translation import

   * packages/apps/CertInstaller/
8963303 Automatic translation import

   * packages/apps/Contacts/
1b9de1a Automatic translation import

   * packages/apps/ContactsCommon/
0d14760 Automatic translation import

   * packages/apps/Dialer/
fae4e43 Automatic translation import

   * packages/apps/Eleven/
2c9da4a Automatic translation import

   * packages/apps/Email/
bab9090 Automatic translation import

   * packages/apps/ExactCalculator/
0811be0 Automatic translation import

   * packages/apps/Exchange/
899a3a2 Automatic translation import

   * packages/apps/FMRadio/
91b8bae Automatic translation import

   * packages/apps/Gallery2/
2bca058 Automatic translation import

   * packages/apps/HTMLViewer/
324672f Automatic translation import

   * packages/apps/KeyChain/
6c5a184 Automatic translation import

   * packages/apps/LockClock/
475447a Automatic translation import

   * packages/apps/ManagedProvisioning/
3af74ba Automatic translation import

   * packages/apps/Messaging/
0132f00 Messaging: Fix file mode
503af9b Automatic translation import
a831659 Messaging App is crashing when storage  memory is full

   * packages/apps/Nfc/
474bd34 Automatic translation import

   * packages/apps/PackageInstaller/
4dae9f3 Automatic translation import

   * packages/apps/PhoneCommon/
8967f2f Automatic translation import

   * packages/apps/Profiles/
615f4c8 Automatic translation import

   * packages/apps/Screencast/
ff5ff1c Automatic translation import

   * packages/apps/Settings/
3fe6d24 Fix systemUI restart command
890d994 Settings: reflect/inform user of disabled wakelock appop
2165cd6 Automatic translation import

   * packages/apps/SetupWizard/
f9fe68c Automatic translation import

   * packages/apps/Snap/
bf93e1b Automatic translation import
98a1a3c Protect against multiple shutter callbacks per frame in longshot mode.
d525fe3 Re-enable processing of drawable state.

   * packages/apps/SoundRecorder/
6042d6c Automatic translation import

   * packages/apps/Stk/
bf57068 Automatic translation import

   * packages/apps/Tag/
cc441c8 Automatic translation import

   * packages/apps/Terminal/
cf0ce29 Automatic translation import

   * packages/apps/ThemeChooser/
007e5b1 Automatic translation import

   * packages/apps/Trebuchet/
fd94d2f Automatic translation import

   * packages/apps/TvSettings/
b9dda27 Automatic translation import

   * packages/apps/UnifiedEmail/
3ae2975 Automatic translation import

   * packages/inputmethods/LatinIME/
2608af8 Automatic translation import

   * packages/providers/BookmarkProvider/
bffe7bd Automatic translation import

   * packages/providers/CalendarProvider/
1d0a091 Automatic translation import

   * packages/providers/CallLogProvider/
0cbcc78 Automatic translation import

   * packages/providers/ContactsProvider/
8259514 Automatic translation import

   * packages/providers/DownloadProvider/
ed04a8a Automatic translation import

   * packages/providers/MediaProvider/
17f0028 Automatic translation import

   * packages/providers/TelephonyProvider/
ea5a496 Automatic translation import

   * packages/providers/ThemesProvider/
e981c2b Automatic translation import

   * packages/providers/UserDictionaryProvider/
274e2e5 Automatic translation import

   * packages/screensavers/Basic/
d06b108 Automatic translation import

   * packages/screensavers/PhotoTable/
8b474fb Automatic translation import

   * packages/services/Mms/
0bc7241 Automatic translation import

   * packages/services/Telecomm/
51a5dd8 Automatic translation import

   * packages/wallpapers/Basic/
1fab5d5 Automatic translation import

   * packages/wallpapers/Galaxy4/
7da1e29 Automatic translation import

   * packages/wallpapers/LivePicker/
489e1c1 Automatic translation import

   * packages/wallpapers/MagicSmoke/
fd64cf9 Automatic translation import

   * packages/wallpapers/PhaseBeam/
90de936 Automatic translation import

   * packages/wallpapers/PhotoPhase/
2bc3ccb Automatic translation import

   * platform_manifest/
eddf0c0 track chromium-webview

   * vendor/cmsdk/
acaffd1 cmsdk: Add hidden interface for getService on AppSuggestManager.
399dab9 Automatic translation import
3fbaeab Fix: "cmsdk: Mandate partner feature xml's for service implementation."

   * vendor/emotion/
ebf3fc4 Use correct path
a9dc3d3 vendor/emotion - Fix a path

====================
     03-27-2016
====================


   * kernel/samsung/trlte/
b931b41 Merge pull request #1 from Senthil360/cm-13.0
7ce7ebb Update cpufreq_conservativex.c

   * vendor/samsung/
094257b Revert "trlte-common: update Samsung 6.0.1 adreno & drm proprietary"


====================
     03-26-2016
====================


   * device/samsung/trlte-common/
2643172 Revert "trlte-common: use cm gps hal"
50f65b4 trlte-common: Update fingerprint strings

   * frameworks/base/
eb67261 SystemUI: attach a queue to media player notifications
08effc0 Enable shader cache for applications that shared UID with multiple packages too

   * packages/apps/AudioFX/
6b8d526 Merge "audiofx: Add support for session callback API" into cm-13.0

   * packages/apps/ROMControl/
4095e47 ROMControl - Fix landscape mode
2044634 ROMControl - Fix Gesture fc

   * packages/apps/Settings/
2f79045 Update rom control icon

   * packages/apps/SetupWizard/
4da02b0 SetupWizard: Update for themes api changes.

   * packages/apps/Snap/
ac95bcd Snap: Fall back to REVIEW intent before VIEW intent

   * packages/apps/ThemeChooser/
bc079ea ThemeChooser: Update for Theme api changes.

   * packages/apps/Trebuchet/
c8e0058 Ignore tap below scrubber in the app container padding area

   * packages/providers/ThemesProvider/
e7d94a6 ThemesProvider: Update for themes api changes.

   * prebuilts/cmsdk/
5a08d04 prebuilts/cmsdk: Update themes api text.

   * vendor/cmsdk/
34efc38 cmsdk: Mandate partner feature xml's for service implementation.
b6b47f3 cmsdk: Mandate performance feature xml's for service implementation.
ac5d213 cmsdk: Mandate themes feature xml's for service implementation.
3969e33 cmsdk: Mandate telephony feature xml's for service implementation.
7c11ef1 cmsdk: Mandate app suggest feature xml's for service implementation.
43d79a0 cmsdk: Mandate profile feature xml's for service implementation.
e40de59 cmsdk: Mandate cm sb feature xml's for service implementation.

   * vendor/emotion/
be30f26 fix derp
81aede5 cm: Introduce partner feature xml.
75b36b6 cm: Introduce performance feature xml.
cea749d cm: Introduce telephony feature xml.
ddfc218 cm: Introduce appsuggest feature xml.
a60efd8 cm: Introduce profiles feature xml.
2c03157 cm: Introduce statusbar feature xml.

   * vendor/samsung/
9149b11 trlte-common: update Samsung 6.0.1 adreno & drm proprietary * we use Samgsung MM blobs instead fo shamu. * revert all Shamu changes

====================
     03-25-2016
====================


   * device/samsung/trlte-common/
730a703 proprietary-files: fix drm

   * frameworks/base/
9748df4 Themes: Fail theme install if common resources fail

   * hardware/qcom/audio/default/
9828fdc post_proc: Squash upstream changes

   * hardware/qcom/media-caf/msm8974/
1f27f2c Revert "mm-video-v4l2: vidc: venc: Update color conversion decision"
b2df30f mm-video-v4l2: venc: Accept Venus color format in opaque mode
d44cb37 mm-video-v4l2: vidc: venc: Update color conversion decision
b564be7 mm-video-v4l2: vidc: venc: make color conversion independent of filledlen
838db82 mm-video-vidc: change buffer index logic in EBD

   * packages/apps/DeskClock/
eecf224 Revert "Import translations. DO NOT MERGE"
355e6c8 AlarmActivity: Fix NPE temporary by removing animations

   * packages/apps/FMRadio/
6cd7a60 FMRadio: Immediately mute AudioTrack once stopRender is called
c2c2cbf FMRadio: Pause and stop AudioTrack before stopping
4711f65 FMRadio: Run render thread at THREAD_PRIORITY_AUDIO

   * packages/apps/ROMControl/
f9416ae Update ROMControl icon
22a4833 Update Emotroid logo

   * packages/apps/Settings/
b8f1b2e androidmanifest: Add embedded Kernel Adiutor and Color control

   * packages/apps/Trebuchet/
e812052 Trebuchet: Fix NPE while binding unavailable items

   * packages/services/Telephony/
fabf4da multi-sim: use getFirstPhoneForEmergencyCall()

   * platform_manifest/
6823835 track DeskClock

   * system/core/
8900527 libcutils: make sched_policy more robust

   * vendor/cmsdk/
66cd745 cmsdk: fix javadoc for performance profiles

   * vendor/emotion/
de1cd0e app: update kcal apk
bb14f19 bootanimation: final bootanimation

   * vendor/samsung/
068b9cb drm: delete this lib
df97e13 lib: fix drm issue

====================
     03-24-2016
====================


   * frameworks/av/
9160868 audioflinger: clear mMixerBuffer if frame is not ready
6a5c401 Avoid parsing CC SEI payload beyond buffer end
6214cb4 CameraService: Fix cameraId type of onDeviceStatusChanged
2367f48 MPEG4Extractor: cast media time to int64_t in order to avoid check on unsigned integer overflow.
3a84ca7 Overflow fixes for amrwbenc
a1544fa libcameraservice: Allow media server to disconnect camera even unlocked
2c27227 Fix benign integer overflow conditions for VSYNC add and removal.
377d8d6 Fix harmless unsigned overflow in recoverPTS
81dfd33 Fix integer overflow in time conversion
9fc9273 Prevent divide by zero in WAVExtractor
042c755 OMXCodec: fix potential OOB read in parseHEVCCodecSpecificData
e71590d Prevent integer underflows in ID3::Iterator
f875ec7 Stagefright: Remove unused variables and files
3332a35 h264dec: Use intptr_t when a pointer is treated as an integer
821d4fc MPEG4Extractor: still more NULL dereference fixes
c889052 Use errno correctly.
10c3604 Fix 64-bit comparison
0c3337d Revert "Fixed comparison on 64 bit system"
5bed89b audio: Remove LEGACY_ALSA_AUDIO ifdefs from AudioPolicyManager.cpp

   * frameworks/base/
5ade99a SystemUI: Fix missing semi colon.
b28e186 SystemUi: Show correct iconography for default left affordance settings.
7f72d08 camera2 legacy: Allow HDR processing to take a while
4f1cb85 fix derp
9889f8e Add option to hide lockscreen alarm text & cleanup [1/2]
bf891ba SystemUI: Hide system/notification when config changes on kg.
c6d261b NetworkManagement : Add ability to restrict app data/wifi usage

   * hardware/qcom/audio-caf/msm8996/
28d166a audio: Extend platform parser to allow device name aliasing

   * packages/apps/AudioFX/
bf30e5b audiofx: Add support for session callback API

   * packages/apps/ROMControl/
0646c24 move Longpress power lockscreen torch
df1d5b6 Add Emotroid logo
cd27119 remove about fragment
a049153 Add option to hide lockscreen alarm text [2/2]

   * packages/apps/Settings/
cdd5806 Improve data usage strings
a4ca264 Settings: forward decrypt required on boot flag
78e6bb5 Settings : Fix default privacy guard preference
9791bbb Settings: Respect config_proximityCheckOnWakeEnabledByDefault
f61722c Settings : Add per app internet/data control
da95ccf Settings: fix BT switch enabling discoverable mode
0b653a0 Settings: Update contributors cloud DB
d1a4542 Improve protected apps string
a0d9e74 Automatic translation import

   * packages/services/Telecomm/
02b1cb2 Telecomm: Don't get default phones outside of phone process.

   * packages/services/Telephony/
26f9c48 PhoneToggler: fix setting sub for single sim
8d5db39 Automatic translation import

====================
     03-23-2016
====================


   * device/samsung/trlte-common/
9ae36eb trlte-common: remove deprecated egl.cfg
6e4ece9 trlte-common: Device specific graphic for fingerprint enrollment
033e369 trlte-common: Fix for remove finger BUG
d274bbc trlte-common: denoise in Snap by default

   * device/samsung/trltexx/
cd3aedd Update fingerprint (niv71)

   * frameworks/base/
3ec7ad4 [1/4] Pass call extras to addcall

   * hardware/qcom/audio-caf/msm8916/
df326e3 audio: msm8916: Squashed audio amp commits

   * hardware/qcom/fm/
b1bfaea Reset FM audio settings on off.

   * hardware/qcom/media-caf/msm8974/
f542f45 mm-video-vidc: Handle ETB with EOS for NV12 ENCODEABLE format

   * hardware/samsung/
a6d5bd7 Move Advanced Display so exynos5/7 can use it

   * kernel/samsung/trlte/
e05a97e pipe: iovec: Fix memory corruption when retrying atomic copy as non-atomic

   * packages/apps/Dialer/
4271c5b update addCall to account for extra paramter

   * packages/apps/Messaging/
252ac72 Change lookup request's origin to INCOMING_SMS

   * packages/apps/Settings/
28da6d8 Add kcal to display
0503165 Fix APN settings

   * packages/providers/ContactsProvider/
e5d4dc7 update addCall to account for extra paramter

   * packages/services/Telecomm/
971508d Telecomm: Verify foreGroundCallId is numeric when looking up id for ringtone.
934d29b [2/4] Pass call extras to addcall

   * vendor/emotion/
8b23d59 Emotify bootanimation
1fa9c28 vendor: use prebuilt Savoca-kcal
341255a Revert "vendor: use prebuilt AdvancedDisplay"
976a1d2 vendor: update supersu to RC v2.70
50c5b95 vendor: update live su policy
a4df4be vendor: use prebuilt AdvancedDisplay

====================
     03-22-2016
====================


   * build/
0c4a648 roomservice: Only consider device repos for device dependencies

   * device/qcom/sepolicy/
96726c0 qcom - track vendor/emotion sepolicy

   * device/samsung/qcom-common/
89b32ec doze: Use new mechanism to include tiles into settings dashboard.

   * frameworks/base/
ee9c2d2 SystemUI: improve battery saver tile
03c9a0f Compile app theme in background
fcfa34a Accept underscore and tilde in web URLs.
431a38d Automatic translation import

   * hardware/qcom/fm/
aae515a Add two new callbacks for FM start/stop.
7ea733e Restore default wired headset on FM power off
525a5c6 Update mute API usage to fix pops and consistency
4df923a Need to update UI in onResume though fmservice not bound
1fb70c3 Do not disable FM receiver on Music Service commands
9106d4e Disable/enable radio on factory reset
ef247c4 Request for audio focus on activity resume
8f2d9e0 Check for audio focus before enabling audio path
e48b2e6 Stop recording only if its storage is unmounted
daaa11b Change value of mSpeakerPhoneOn when BT becomes on or off
6706ef9 Reset notch filter only if it is set.
10d0ec6 FM: Fix ANR due to incorrect error handling in stopRecording
97cca41 FM: stop AudioTrack before switching output device
d7dd054 Change FM off button to release media and audio resources.
a8ad0bd fmapp2: de-select A2DP audio route on A2DP disconnection.
63e7e75 fmapp2: Allow switching between wired and Bluetooth headset
40a5d4b FM: Regional requirement for FM
bd28479 Revert "FMRecorder : Save to a private temporary file while recording"
28adb84 FM: update fm app to use device loopback

   * hardware/samsung/
cc48856 exynos4: squash opensource libUMP
9b5063f exynos4: commonize AdvancedDisplay [1/3]

   * packages/apps/Contacts/
9791b63 Fix NPE in Contact Card

   * packages/apps/ContactsCommon/
765b782 LookupProviderImpl : add synchronization around ProviderInfo
a8419cc Add RequestOrigin to LookupRequest
c5ab573 Extend LookupProvider api to add an unique identifer

   * packages/apps/Dialer/
fae80bf Fix crash in call log.

   * packages/apps/Eleven/
14ad1d7 Merge "Fix some scaling issues with non-square album art." into cm-13.0

   * packages/apps/Messaging/
fed2b36 Fix menu item highlight color.

   * packages/apps/Settings/
4050aea rom control: change icon

   * packages/apps/SetupWizard/
0410f84 SetupWizard: Fix regression on GMS account setup skip.
d114a09 SetupWizard: Conditionally supress d2d on lack of nfc.

   * packages/apps/Trebuchet/
27f915d Fix metric reporting for remote folder

   * vendor/cmsdk/
5420a66 Themes: Check theme api level in onBootPhase
cdb6db4 Automatic translation import
e73b185 Fix derp

   * vendor/emotion/
3ccf21c Modify method how to get device dependencies and create roomservice.xml Credit to PAC-ROM Project
d6750e2 Revert "Bring back Exchange2"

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