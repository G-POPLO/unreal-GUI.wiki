# Adding Sound Effects to UNREAL-GUI

This guide explains how to add new sound effects to the UNREAL-GUI project. 

## Step 1: Add the Audio File

First, place your new audio file in the `Sound` folder. 

## Step 2: Update the SoundFX Class

Open the `SoundFX.cs` file.

The following code example demonstrates how to add a new sound effect:

```csharp
public static void PlaySound(byte type)
{
    string soundFile = type switch
    {
        0 => "ui-sound-on.opus",
        1 => "ui-sound-off.opus",
        2 => "ui-notification.opus",  // New sound effect
        _ => "ui-sound-on.opus"       // Fallback to default sound
    };

```


## Step 3: Use the New Sound in Your Code

```csharp

// Using the byte value directly
SoundFX.PlaySound(2);
```

## Supported Audio Formats

Currently, UNREAL-GUI supports the Opus audio format (.opus files) for sound effects. This format was chosen for its excellent compression ratio while maintaining high audio quality.
 If you need to use a different audio format, you would need to modify the `SoundFX` class to support additional audio libraries or convert your files to Opus format before use. 
 The project uses the `OpusOggWaveReader` class for audio playback.
