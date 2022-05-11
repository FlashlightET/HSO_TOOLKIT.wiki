# Format
HTV is a .webm file renamed to .htv

## Video codec
The codec is vp9 with a bitrate averaging 1 to 3 or 4 mbps. A CRF of around 12 should be good, but just set it high enough to not introduce blocking in the video (i have yet to figure out the best value because I'm too impatient for the slow vp9 encoder). -speed 4 looks fine on these videos. Rarely, videos in the game like the "I am The Chowder Man" video are actually poorly compressed and are blocked to the point of the dithering being smoothed out. So don't set CRF too high.

Encoders used by the team include: Premiere Pro??????  Looking at one of the hypnos files in hxd shows it was a "premiere WebM encoder" which is odd because premiere doesn't support webm

Todo: look at more file headers

## Audio codec
Audio codec is opus. 64kbps. Nothing else really to it, it's re-encoded from much lossier formats to achieve that crusty low bitrate aesthetic like the videos.