<p align="center"><img src="banner.svg" alt="Newvio" width="100%"></p>

<p align="center"><b>A cleaner, Apple TV inspired take on Nuvio for tvOS.</b></p>

Newvio is my personal build of [NuvioTVOS](https://github.com/bobsupra/NuvioTVOS). It applies one patch to the newest release, so accounts and syncing work the way the original handles them.

## What’s different

**Look**
- Newvio name, sliced N icons in every icon color, and a full screen startup glow
- Home background colored by the title you’re focused on, in a brighter shade
- Cleaner title info and Apple TV style catalog cards with title logos
- Apple TV style details page with a smaller poster
- Accent color gradient on Library and Search

**Home**
- **Spotlight (Modern layout):** full screen artwork on the first row that fades into the top right as you scroll down
- **Poster Grid:** large title, description, ratings and artwork up top with compact posters underneath
- **Light Poster Grid:** an optional light background for the grid
- **Add-on Posters:** standard posters by default, with a switch for your add-ons’ artwork

**Details**
- Press a shortened description to read more, then press again to close it
- Trailers grow to fill the screen
- Smoother, more reliable scrolling in “More like this”

**Side menu**
- Hides until you need it, then slides and fades away when you leave
- Takes you back toward the card you were on

**Older Apple TVs**
- Apple TV HD and the first generation Apple TV 4K automatically use lighter effects and downsized artwork for better performance

**Profiles** (Settings, then Account)
- **Copy Settings:** preferences only, no keys or sign ins
- **Copy API Keys:** keys only, including Gemini
- **Remove Keys and Accounts:** clears keys and tracking sign ins, keeps Gemini

## Screenshots

<img src="Newvio%20Splash.png" alt="Newvio startup screen" width="100%">

<table>
<tr>
<td width="50%"><img src="Newvio%20Screenshot1.png" alt="Newvio screenshot 1" width="100%"></td>
<td width="50%"><img src="Newvio%20Screenshot2.png" alt="Newvio screenshot 2" width="100%"></td>
</tr>
<tr>
<td width="50%"><img src="Newvio%20Screenshot3.png" alt="Newvio screenshot 3" width="100%"></td>
<td width="50%"><img src="Newvio%20Screenshot4.png" alt="Newvio screenshot 4" width="100%"></td>
</tr>
<tr>
<td width="50%"><img src="Newvio%20Screenshot5.png" alt="Newvio screenshot 5" width="100%"></td>
<td width="50%"><img src="Newvio%20Screenshot6.png" alt="Newvio screenshot 6" width="100%"></td>
</tr>
</table>

## Get it

You can download a ready made build or make your own.

### Option 1: Download a release

1. Go to the [latest release](../../releases/latest).
2. Download `Newvio.ipa` under **Assets**.
3. Sign and install it with your signing service.

### Option 2: Build it yourself

Fork this repo first, then in your fork:

1. Open the **Actions** tab and choose **Build Newvio IPA**.
2. Click **Run workflow** and leave the version box blank.
3. When it finishes (this can take close to an hour), download **Newvio** from the Artifacts section and unzip it.
4. Sign and install `Newvio.ipa` with your signing service.

The workflow also runs every Monday and picks up the newest NuvioTVOS release. If an update clashes with the patch, the build fails and the patch needs updating.

## Files

| File | Purpose |
| --- | --- |
| `.github/workflows/build-nuvio.yml` | Builds the IPA |
| `nuvio-clean-copy-settings.patch` | All Newvio changes |
| `banner.svg` | README banner |
| `Newvio *.png` | README screenshots |
| `LICENSE.txt` | License file |

## Credits

Built on [NuvioTVOS](https://github.com/bobsupra/NuvioTVOS) by bobsupra and the Nuvio project. Their license applies to their code. This is an unofficial personal build and isn’t affiliated with Nuvio or Apple.
