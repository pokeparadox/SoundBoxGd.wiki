Welcome to the SoundBox GD wiki!

![FeatureImageAndroidSoundBoxGD](https://github.com/pokeparadox/SoundBoxGd/assets/816975/62f770b4-6950-4353-be5c-73a482fe8da3)

# About
SoundBox GD is a soundboard application with Twitch chat support (coming soon) which is configured using the file browser of the OS.

# Features
* Play sound effects at the push of a button.
* Multiple sound boxes to organise your sounds.
* Use an image as a button icon.
* Send chat messages to your Twitch channel.
* Send chat commands to your Twitch channel.
* Push to Talk voice recording and playback

# Usage
## SoundBox GD editable files
A **SoundBoxGD** folder will be created in your **Documents** folder
* Linux - /home/[USER]/Documents/SoundBoxGD
* Windows - Documents\SoundBoxGD
* Android - InternalStorage/Documents/SoundBoxGD

In here there will be a subfolder **soundboxes**. The folders you create within **soundboxes** group together your sound buttons.

## Creating a Sound Box
A Sound Box is a group of Buttons that can trigger a sound and/or a Twitch chat string or chat command.
Create a new folder in the **soundboxes** folder with your file manager the name of the folder will be used as the name of the Sound Box in the app.

## Creating a SFX Button
Inside of this folder, create a new folder and give it a name. The name given will be the name displayed as the button text in the App.
Copy an **mp3** or **wav** sound file into your newly created button folder. This sound will be triggered if the button is pressed in SoundBox GD.

### Using an button icon image
Copy a **png** file, ideally with square dimensions, into your sound button folder. The button will automatically use the png as the icon and scale it. There is no resolution restriction but it is recommended to stay around the 128x128 range.

### Using a Twitch chat string
**NOTE that Twitch integration is early please try it and feed back**
Create a new text file within your sound button folder and call it **twitch.txt**
Edit the text file and write the text that you would like to be sent to the Twitch channel from your Twitch user using this button.
* Provided you complete the OAuth login process in the settings menu, the chat text will be sent each time you press the button.
* Note that this can also be used to send chat commands to Twitch by writing the command in the text file as you would type it in chat.

## Twitch chat integration
**NOTE that Twitch integration is early please try it and feed back**
1. Press the **Menu** button (triple dots) in the top right corner.
2. Type your Twitch channel into the text field.
3. Check the **Login on startup** box and hit **Save**
4. Follow the process in the web-browser to login on Twitch
5. **Success** will display on a minimal web page
6. Return to SoundBox GD and press your buttons configured with Twitch chat strings or chat commands.
7. You can prevent Twitch login if you need to by un-checking the box and saving.

## Push to Talk
* Press and hold the Push to Talk button.
* Speak into your PC/Phone/Tablet microphone.
* Let go of the Push to Talk button.
* The recording will play back immediately.
* Combine with Bluetooth to capture in OBS or similar

# Credits and 3rd Party Licenses
Sound Box GD (c) 2023
Pirate Games
## Created By 
[PokeParadox](https://github.com/pokeparadox)

## Special Thanks 
* [WolfWinnie](https://www.twitch.tv/wolfwinnie)  
* [RubixPrism](https://www.twitch.tv/rubixprism)

## Powered by 
* [GodotEngine](https://godotengine.org/)
* [Gift](https://github.com/issork/gift)
