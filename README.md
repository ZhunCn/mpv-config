# Randy's MPV Config

This is Randy's personal mpv config for Windows PCs running a high end Nvidia GPU. If replicated with a different GPU or on the platforms Linux and Mac OS X, please check the Carlos Felicio's HDR guide for any adjustments needed for the mpv.conf file.

Keep in mind that .dll files (Windows only) will need to be manually downloaded and installed in the `scripts` directory. The plugins that require .dll files are:

* [mpv-display-plugin](https://github.com/dyphire/mpv-display-plugin)
* [mpv-menu-plugin](https://github.com/tsl0922/mpv-menu-plugin)

# Resources and Plugins used

## Media Players
* [mpv-winbuild](https://github.com/zhongfly/mpv-winbuild) - zhongfly's latest commit build of mpv for Windows PCs
* [IINA](https://iina.io/) - Swift based implementation for Mac OS X


## Guides and Other Resources
* [Carlos Felicio's Guide to mpv HDR playback](https://carlosfelic.io/misc/mpv-hdr-guide-2026/)
* [I am Scum's Guide to mpv.conf](https://iamscum.wordpress.com/guides/videoplayback-guide/mpv-conf/)
* [awesome-mpv](https://github.com/stax76/awesome-mpv) - Curated list of mpv resources

## Plugins
* [hdr-mode](https://github.com/dyphire/mpv-scripts/blob/main/hdr-mode.lua) - Auto switch display mode from SDR to HDR for HDR passthrough (requires mpv-display-plugin)
* [ModernZ](https://github.com/Samillion/ModernZ) - Modern OSC. Additional Plugins Installed include pip_lite and pause_indicator_lite
* [mpv-coverart](https://github.com/CogentRedTester/mpv-coverart) - Auto loading of External Cover Art files
* [mpv-display-plugin](https://github.com/dyphire/mpv-display-plugin) - Display properties for mpv, supports toggling Windows HDR
* [mpv-heuristic-autoload](https://github.com/notuxic/mpv-heuristic-autoload) - Auto populate the playlist with files related to the currently playing file
* [mpv-lrc](https://github.com/guidocella/mpv-lrc) - Manage LRC synchronized lyrics of songs
* [mpv-menu-plugin](https://github.com/tsl0922/mpv-menu-plugin) - Configurable context menu for mpv on Windows, with additional support for native file dialog and clipboard
* [mpv_sponsorblock](https://github.com/po5/mpv_sponsorblock) - Sponsorblock for YouTube Videos
* [pitchcontrol](https://github.com/FichteFoll/mpv-scripts/blob/master/pitchcontrol.lua) - Adjusts audio pitch in half-tone steps
* [thumbfast](https://github.com/po5/thumbfast) - Video thumbnailer
* [videoclip](https://github.com/Ajatt-Tools/videoclip) - Video and audio clipper within mpv
* [visualizer](https://github.com/mfcc64/mpv-scripts/blob/master/visualizer.lua) - Various Audio Visualizations