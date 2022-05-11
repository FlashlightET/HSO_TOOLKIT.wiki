# Format
HTV is a .webm file renamed to .htv

![image](https://user-images.githubusercontent.com/29938499/167959756-745f3844-5c9a-421b-862d-6629c7cac24e.png)


Placeholder example video

https://user-images.githubusercontent.com/29938499/167849438-a88fe59b-c7bd-4215-902f-88f0ada5e75a.mp4



## Video codec
The codec is vp9 with a bitrate averaging 1 to 3 or 4 mbps. A CRF of around 12 should be good, but just set it high enough to not introduce blocking in the video (i have yet to figure out the best value because I'm too impatient for the slow vp9 encoder). -speed 4 looks fine on these videos. 

Rarely, videos in the game like the "I am The Chowder Man" video (awesomevid.htv) are actually poorly compressed and are blocked to the point of the dithering being smoothed out. So don't set CRF too high. 

![image](https://user-images.githubusercontent.com/29938499/167959407-de14693c-bbd8-4352-b8ff-3e72e907b4e1.png)


Keep the resolution lower than 480x270 which is the game resolution (don't do 480x270 i haven't tested yet whether it breaks the screen or goes off screen)

Encoders used by the team include: Premiere Pro??????  Looking at one of the hypnos files in hxd shows it was a "premiere WebM encoder" which is odd because premiere doesn't support webm

Todo: look at more file headers

## Audio codec
Audio codec is opus. 64kbps. Nothing else really to it, it's re-encoded from much lossier formats to achieve that crusty low bitrate aesthetic like the videos.

# Process

Todo: include command line instructions. for now look at the htv converter issue.

## Video

Low resolution (360x180??? I'm at school can't check), framerate typically 15fps. The video is converted to a gif (**not dropping frames!**) beforehand with a low color global palette. 

Resolutions:
* I'm at school can't check
* I personally use 256x192p12-18fps and 32 colors.

## Audio

Typically low bitrate vorbis, low bit depth pcm, maybe wma. Refer to (link here) for in depth audio detailing. THERE IS STEREO AUDIO!!! Anywhere that says it can only be mono is FALSE INFORMATION!!!!!! Purposely spread even!
