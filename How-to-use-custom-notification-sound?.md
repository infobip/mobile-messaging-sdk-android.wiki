MM SDK builds notification in notification centre by using default device sound. Default sound is played if:
- custom sound name isn't set in send message API request 

Sound will not be played if:
- sound file targeted by API is not found by the provided name (valid name: `my_sound.wav`)
- sound file is not valid - file is of wrong extension ([supported audio formats](https://developer.android.com/guide/topics/media/media-formats.html#audio-formats))

For playing custom sounds, sound file needs to be added to your application project and targeted by send message API. 

> NOTE: Prerequisite for playing any sound is that sound is enabled for device and for your application.

## Add sound file to the application project
Place custom sound files in your project in `res/raw/` directory. If the folder does not exist, create it. 

## Send message
In order for custom notification sound to be played by the OS, you need to [send message by API](https://dev.infobip.com/docs/send-push-notifications#section-notification-options) with the name of the sound (with or without extension) by using `soundName` parameter in `notificationOptions`.