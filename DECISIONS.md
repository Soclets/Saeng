# Saeng's decisions

Each decision as Tankun made it, newest last, with their words.

## D1. Saeng is written in Swift, with only Apple's own frameworks

2026-12-26.

**Chosen.** Saeng is a Swift app that uses nothing but what comes with macOS. Apple's own player plays its videos. A file macOS can't
open, such as a `.webm`, is refused, with a message that says so plainly.

**Weighed.**
- FFmpeg for playing videos, as Tankun first had it. It opens almost anything, but HDR, colour and timing would be Saeng's own job.
- FFmpeg only for turning files macOS can't open into ones it can, which the design session recommended, since many live wallpapers
  online are `.webm`. It makes the app bigger, and it needs a build of its own without FFmpeg's GPL parts.
- The cost: people with `.webm` and `.mkv` files have to convert them somewhere else.

**Why this won.** A small app with nothing extra to keep updated and no other licence to follow. macOS already plays H.264, HEVC, AV1 and
ProRes on the video chip of Tankun's Mac, checked the same day.

**Tankun's words.** Tankun: "Del the app. Let's design it 💀
First, lang. I think it should be Swift and use FFmpeg" Asked "Swift with Apple's player, and FFmpeg only for converting files Apple can't
open?", the owner chose: "Nope, Apple's only"

## D2. A wallpaper is a picture or a video

2026-12-26.

**Chosen.** The wallpaper is a picture or a video that someone drops in, in HDR or not. Nothing is drawn live, and no wallpaper is
built in.

- **HDR is the reason Saeng exists.** macOS 27.3 showed an HDR picture as an ordinary one when it was set as the wallpaper, tested on
  Tankun's Mac the same day, while a small test app of our own could show HDR behind the icons.

**Weighed.**
- The planet of Lohk's logo, turning live, as the one built-in wallpaper, which the design session recommended. A test app already drew it.
- Letting people add their own live drawings. It means running a stranger's code.

**Why this won.** Two kinds of thing to get right instead of three.

**Tankun's words.** Asked "Pictures and videos you drop in, plus the planet built in?", the owner chose: "Only the first two. It should
still be there after you full-screened another app, but paused if it's a vid"

## D3. A covered wallpaper stays, and a covered video pauses

2026-12-26.

**Chosen.** When another app goes full screen, the wallpaper stays where it is. A video freezes on the frame it's showing, and carries on
from that frame when the desktop can be seen again, with no black flash and no starting over.

- **The glow goes off while nobody can see it.** The test app showed that the screen stays in its bright mode for as long as a hidden
  window still holds an HDR picture, so a covered wallpaper is held in ordinary brightness until it shows again.

**Not decided.** What happens when windows cover only a part of the desktop.

**Why this won.** It costs nothing while it's covered, and coming back to the desktop looks as if it never left.

**Tankun's words.** Tankun: "Only the first two. It should still be there after you full-screened another app, but paused if it's a vid"

## D4. It's called Saeng, and it's open source

2026-12-26.

**Chosen.** The app is called **Saeng**, from แสง, the Thai word for light, and its source is open.

**Not decided.** The licence. (Settled by D5.) When its repository goes on GitHub. (Settled on 2026-12-26: it's `Soclets/Saeng`, public from the
start.)

**Weighed.**
- Backlit, which the design session thought of first: light, behind things. The Mac App Store already has a "Backlit!".
- The cost: people who don't know Thai won't know how to say it at first, as with Lohk.

**Why this won.** One syllable, a Thai word like Lohk's, and light is what the app is about. No Mac app in the App Store was found with
the name.

**Tankun's words.** Asked "Call it Saeng?", the owner chose: "Yes. open-sourced. Does MIT0 support adding mods? Like "don't claim to be
owner""

## D5. Saeng's licence is zlib

2026-12-26.

**Chosen.** Everything in Saeng's repository is under the zlib licence (`LICENSE`). Anyone can use, change and sell it without crediting
anyone. They can't claim they wrote the original, a changed version of the source has to say it's changed, and the licence's text stays
in the source.

**Weighed.**
- MIT-0, which Tankun asked about first. It asks for nothing, but it also says nothing about claiming someone else's work.
- MIT. Its notice has to go with every copy, the finished app included.
- zlib without the rule that its text stays in the source, which is closest to what Tankun described. It would be a homemade licence,
  which companies avoid, and once the text is gone, the next person can't know whose work it is.
- Lohk's and Friend's three licences. Those are languages that companies build on, and this is one app.
- The cost: someone can rename Saeng and sell it, as long as they don't say they wrote it.

**Why this won.** Tankun wants people to be free to say nothing, but not to say they made it. zlib's first rule says that outright.

**Tankun's words.** Tankun: ""Must not keep your name in the code"
That's the point. I want a license where they don't have to say anything, but they can't say they made this part" Asked "zlib, where the
only thing they keep is that text in the source?", the owner chose: "Y, use zlib"

(Changed by D6: the text of the Markdown files is under CC BY 4.0.)

## D6. The text of Saeng's Markdown files is under CC BY 4.0

2026-12-26.

**Chosen.** The code stays under zlib (D5), code samples inside the Markdown files included. The text of the Markdown files, as the README
and these decisions, is under CC BY 4.0 (`LICENSE-CC-BY-4.0`): anyone can use it for anything, with credit. The README says which is
which, and `REUSE.toml` maps each file to its licence.

**Not decided.** Which licence covers the app's icon and other pictures, once there are any.

**Weighed.**
- zlib for all of it, as D5 had it and the design session recommended: one licence, and the same rule everywhere, that nobody has to
  credit anyone.
- CC BY for the code as well. Creative Commons itself says not to use its licences for software.

**Why this won.** It's what Lohk and Friend do for their text (Friend D36), and Tankun wants it for Saeng too.

**Tankun's words.** Tankun: "What abt other license? Like CC BY" Asked "Keep zlib for all of it?", the owner chose: "Nope, CC BY 4.0
too"

## D7. Saeng is a menu bar app

2026-12-26.

**Chosen.** Saeng is a small icon in the menu bar, with no icon in the Dock and no window of its own.

- **Its menu** has choosing a picture or video, the HDR glow on or off, pausing, opening at login, and quitting.
- **A file dropped on the icon** becomes the wallpaper.
- **The first time it's opened,** it shows a small window to drop a file on, so that nobody thinks nothing happened.

**Not decided.** The icon, and the menu's exact words.

**Weighed.**
- An ordinary app with a Dock icon and a window, such as a gallery of wallpapers. It can still come later.
- The costs: menu bar icons can disappear behind the notch when there are many, and an app with no window is easy to lose.

**Why this won.** A wallpaper is set once and then forgotten for weeks, so its app should stay out of the way.

**Tankun's words.** Asked "A menu bar app, with a drop window the first time?", the owner chose: "Y"
