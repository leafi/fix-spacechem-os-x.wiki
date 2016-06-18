Idea was to start shipping Mono inside SpaceChem.app, now that Mono's licensed MIT instead of LGPL.

Basis is MonoKickStart - specifically https://github.com/MadMatt04/MonoKickstart/commit/117fe3f63f116f7a35eeee5ed4d463576294289e . However I recompiled against Mono 4.2.4.4 installed locally, as I was having the odd compatibility issue.

Changed/added files & layout:
* Frameworks
* * SDL_image.framework - Changed to older version, as with v1. Symlink added from SDL_image.framework/SDL_image to SDL_image.framework/Versions/A/SDL_image, as MonoKickStart was having trouble.
* * SDL_mixer.framework - Added symlink from SDL_mixer.framework/SDL_mixer to SDL_mixer.framework/Versions/A/SDL_mixer for MonoKickStart library resolving reasons
* * SDL.framework - Added symlink from SDL.framework/SDL to SDL.framework/Versions/A/SDL
* MacOS
* * SpaceChem - Gutted most of the launcher. Doesn't look for mono at all, just `cd`s to Resources and does `./SpaceChem.bin.osx`.
* Resources
* * I18N.dll - Needed for code page 437 support for Ionic.Ziplib.dll
* * I18N.West.dll - As above
* * Mono.Posix.dll - Eh, think it's important
* * Mono.Security.dll - Updating from SpaceChem shipped version to 4.2.4.4 version as policy
* * mscorlib.dll - Basis of the whole .NET set of class libraries. Required to be exact same version (4.2.4.4) as Mono.
* * SpaceChem.bin.osx - MonoKickStart, basically! Note that 64-bit support has been specifically removed, to ensure Mono starts only in 32-bit mode so e.g. libnative.dylib will load correctly.
* * SpaceChem.exe.config - Modified to remove line that modern Mono not only ignores but actively becomes confused at. Also added lines forcing WebRequests to go via System.Net.HttpRequestCreator. It took a very long time to figure this out.
* * steam_appid.txt - Just for if you're running `./SpaceChem.bin.osx` from inside the Resources folder yourself. Not important otherwise.
* * System.Configuration.dll - Needed by a bunch of other Mono libraries trying to parse *.config
* * System.Core.dll - mscorlib, System and System.Core are the trio that go with Mono itself. Needed. 4.2.4.4 of/c.
* * System.Data.dll - Needed by SpaceChem's SQLite shiz. SpaceChem uses SQLite to save.
* * System.Data.SQLite.dll - Updated to latest version of System.Data.SQLite from site. Maybe the old version would've worked, but given my struggles I suspect not.
* * System.dll - Again, goes with Mono 4.2.4.4
* * System.Drawing.dll - Used internally by SpaceChem for some pixel-pushing I think. Oddly, I haven't found the need to add libgdiplus anywhere.
* * System.Net.dll - I assume it's necessary, haven't actually tried removing this one
* * System.Runtime.Serialization.dll - Used by SpaceChem's JSON library. Game doesn't work without it.
* * System.Transactions.dll - Used by SQLite or the JSON library, can't remember which. Took a while to hunt down, that's for sure.
* * System.Xml.dll - .NET loves XML. It needs this.
* * System.Xml.Linq.dll - dependency of the JSON library


Yeah that's all. I'll push a branch of MonoKickStart with my settings applied soon.