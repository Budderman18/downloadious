Forked version of Invidious that drastically improves its downloading functionality. The planned changes are as follows (will put a checkmark next to any once completed). This helps turn Invidious into more of a media server, and let you not need any sort of YouTube access if you watch certain content regularly, which can help to get around "Sign in to prove you are not a bot" messages. This is intended only for self-hosters who only maintain invidious for themselves or a small group of people. This is NOT recommend for public instances.

- Generate PO token only if a video cant load to help reduce bot detection
- Option to require account creation before watching any videos (lets you lock the service to only yourself)
- Combine audio & video for all resolutions, not just 360p (will still keep separate audio options)
- downloads now download captions
- "Archive downloads" - Downloaded videos now automatically store in the invidious directory, and can be viewed anytime without any YouTube access (i.e. even if "Sign in to confirm you are not a bot" occurs)
- Admin accounts to utilize the above feature. Normal users can only download like regular invidious works. Admins wil have the ability to archive download.
- "Download all/ Archive all" button on playlists & channels, with option to specify resolution and weather or not to replace existing videos (so if the button needs to be re-clicked due to bot detection, you can skip what was already archived)
- Sponserblock support in downloads: SKip function will fully remove that segment from the download/archive
- Add "Show title, Show description, Show Comments" options, mostly for next point to work
- Only ping Youtube if either an non-archived resolution is selected OR if any of the buttons above are pressed, to help reduce not only dependacy on YOuTube's servers, but to help reduce bot detection.

What we will NOT add that is related to this project.
- Archival of descriptions and comments.
