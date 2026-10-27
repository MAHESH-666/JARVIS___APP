# JARVIS — Desktop Voice Assistant

A Windows desktop voice-assistant experiment built with WPF and the .NET Framework. It uses the system microphone for speech recognition and Windows speech synthesis to respond to predefined commands.

## Features

- Continuous speech recognition using the default audio input
- Text-to-speech responses
- Commands loaded from `Commands.txt`
- Example commands to open common websites
- WPF window with animated visual assets

## Technology

- C#
- WPF
- .NET Framework 4.7.2
- `System.Speech`
- Visual Studio

## Run locally

1. Use Windows and install Visual Studio with the .NET desktop development workload.
2. Open `JARVIS.sln`.
3. Restore NuGet packages.
4. Ensure the command file is available at the path expected by the app.
5. Select the `JARVIS` project and run it.
6. Allow microphone access and speak one of the commands listed in the command file.

## Notes and limitations

- Speech recognition behavior depends on microphone permissions, language, and the speech engine available on the machine.
- Commands are predefined; this is not a general-purpose conversational AI assistant.
- Review the command list before use. Avoid adding commands that launch untrusted programs or execute arbitrary shell input.
- Dispose of speech-recognition resources and improve error handling before extending the project.
