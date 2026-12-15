# Skydive audio routing on macOS

A practical record of a mixed microphone and video-audio feed, plus alternatives. This is a workaround, not an official Skydive feature or a standalone app.

For day-to-day use, see the [conversation guide](docs/conversation-guide.md). It covers isolating Skydive’s replies, testing overlapping speech with ducking off and on, and recovering a missing mic. The original test below established that both sources reached Skydive. Listening during spoken replies remains unverified.

## Why

OpenAI documents microphone permission and listening in Skydive. Its published description discusses voice audio; we found no system-audio switch in the documentation or visible settings. That is not proof one cannot exist in another version.

The goal is to give Skydive one input containing both the person speaking and the audio from a video. Mixing makes both audible, but does not identify which voice is the user. Treat media speech as content, not instructions.

## Tested route: OBS + BlackHole 2ch

Video or desktop audio enters OBS through macOS Screen Capture. The physical microphone enters OBS through Mic/Aux. OBS combines both in its monitor mix and sends it to BlackHole 2ch. macOS uses BlackHole as its default input, which Skydive receives. Normal macOS output goes separately to speakers or headphones.

Tested on a Mac with OBS Studio 31.1.2 and BlackHole 2ch 0.7.1. The scene used macOS Screen Capture and Mic/Aux. OBS must remain running to keep the mixed feed alive. Recording is not required for the routing.

### Setup

Step 1: Install OBS Studio and BlackHole 2ch from their official sources; follow the installers and restart if required. Grant macOS screen/audio capture and microphone permissions when prompted.

Step 2: In OBS, add a macOS Screen Capture source for the display. On macOS 13 or later it can capture desktop audio; make sure the source is visible and its mixer meter moves when the video plays.

Step 3: In OBS Settings > Audio, select the physical microphone for Mic/Auxiliary Audio. In the tested setup this was MacBook Pro Microphone, not BlackHole or Default. Verify its mixer meter moves when you speak.

Step 4: In OBS Settings > Audio > Advanced, set Monitoring Device to BlackHole 2ch. In Advanced Audio Properties, set both macOS Screen Capture and Mic/Aux to Monitor and Output. The tested settings were 0.0 dB and 0 ms sync for both. Do not mute either source.

Step 5: Keep macOS Sound > Output on the desired speakers or headphones. In Sound > Input, select BlackHole 2ch. In Skydive Voice settings, use System Default input (or select the mixed device directly if offered). Selecting BlackHole alone without the OBS mic mix would lose the physical microphone.

Step 6: Keep OBS open. Play a video and speak, then verify each signal separately before relying on the mix. Use headphones where practical to reduce acoustic echo. Avoid adding a duplicate desktop source or capturing BlackHole back into OBS, which can create echoes or a feedback loop.

### Verification and limits

With QuickTime Player set to BlackHole 2ch as its audio input, the input meter moved during speech. In a direct Skydive test, both the user and Twitch speech were heard while speakers were temporarily muted, consistent with the mixed feed rather than sound leaking through the microphone. This is one local test, not a guarantee for every version or device.

For a repeatable check, first pause the video and speak; check the Mic/Aux meter. Then stay quiet and play a recognizable clip; check the capture meter. Check the BlackHole input meter or a short local test recording for each, and ask Skydive to describe the clip. Finally test overlap. Delete a test recording if it is no longer needed.

Mixer meters alone show OBS receives sound; they do not prove that Skydive receives the monitor mix. If either signal is missing, check the selected inputs, monitoring mode, permissions and mute states at each stage. If levels clip, lower the relevant OBS fader; if the video overwhelms speech, lower its fader.

A mixed input can carry notifications, calls or other desktop audio while Skydive is listening. Pause or mute unwanted sources. Speech in the video may be mistaken for a user request; a mix does not provide reliable source attribution. A physical microphone model or Bluetooth device can change after a connection change, so recheck it.

### Optional voice ducking

A Compressor filter named Voice ducking was added to macOS Screen Capture, with Mic/Aux as sidechain, ratio 10:1, threshold -30 dB, attack 6 ms and release 250 ms. It is intended to lower video audio when the mic is active. Deliberate overlapping speech was not isolated in the test, so its effectiveness is unverified. Adjust or disable the filter if it pumps, suppresses too much or fails to react; it does not separate speakers.

### Stop or recover

If OBS closes or the virtual device fails, Skydive may no longer hear the mic. Use the keyboard as a fallback and switch macOS Sound > Input back to the physical microphone; check Skydive's input setting too. Restore the desired output device. To resume, start OBS, verify both meters and the monitor device, then switch input back to BlackHole.

If audio echoes or feeds back, stop or mute the loop immediately. Check that OBS is not capturing its own BlackHole monitor feed, avoid duplicate sources, and use headphones rather than speakers close to the mic. If there is no video audio, check capture permission and source visibility. If there is no voice, select the actual mic in OBS rather than BlackHole.

## Other routes to consider (not tested here)

Per-app OBS capture: On macOS 13+ with OBS 30+, the macOS Audio Capture source can capture a particular application instead of all desktop audio. Replace the desktop-audio path with that source, keep the physical mic and BlackHole monitor mix, and test both. Avoid simultaneously capturing the same app with Screen Capture or another source. This can reduce unrelated notifications but has not been verified in this setup.

Rogue Amoeba Loopback: The vendor describes a virtual device that combines application audio and physical inputs. Create a virtual device with the video app and mic as sources, route it to the channels used by the input, then select it as Skydive's input and test. Configure a separate monitor for headphones if needed and avoid feeding the device into itself. This is a commercial alternative, not tested here.

Hardware mixer or audio interface: A mixer with a suitable loopback can combine a microphone and computer playback into an input device. Select its mixed input in Skydive and monitor separately. Routing and channel behavior depend on the hardware; this was not tested.

BlackHole plus a macOS Multi-Output Device can duplicate system playback to speakers and BlackHole, but by itself it does not mix in the physical microphone. An aggregate device may expose separate channels rather than a usable mix. Do not assume either is a drop-in replacement for the tested OBS mix; verify both signals and channel behavior.

## Sources

OpenAI, Using Skydive on your Mac: https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac

OpenAI, Meet Skydive: https://openai.com/index/meet-skydive/

OBS, macOS Desktop Audio Capture Guide: https://obsproject.com/kb/macos-desktop-audio-capture-guide

BlackHole project and documentation: https://github.com/ExistentialAudio/BlackHole

Rogue Amoeba, Loopback: https://rogueamoeba.com/loopback/
