<p align="center"><img src="banner.svg" alt="Newvio" width="100%"></p>

<p align="center"><b>A cleaner, Apple TV inspired take on Nuvio for tvOS.</b></p>

Newvio is my personal build of [NuvioTVOS](https://github.com/bobsupra/NuvioTVOS). It applies one patch to the newest release, so accounts and syncing work the way the original handles them.

## What’s different

**Look**
- Newvio name, sliced N icons in every icon color, and a full screen startup glow
- Home background colored by the title you’re focused on
- Cleaner title info and Apple TV style catalog cards with title logos
- Side menu that hides until you need it
- Apple TV style details page with a smaller poster
- Accent color gradient on Library and Search

**Profiles** (Settings, then Account)
- **Copy Settings:** preferences only, no keys or sign ins
- **Copy API Keys:** keys only, including Gemini
- **Remove Keys and Accounts:** clears keys and tracking sign ins, keeps Gemini

## Get it

You can download a ready made build or make your own.

### Option 1: Download a release

1. Go to the [latest release](../../releases/latest).
2. Download `Newvio.ipa` under **Assets**.
3. Sign and install it with your signing service.

### Option 2: Build it yourself

Fork this repo first, then in your fork:

1. Open the **Actions** tab and choose **Build Newvio IPA**.
2. Click **Run workflow**.
3. When it finishes, download **Newvio** from the Artifacts section and unzip it.
4. Sign and install `Newvio.ipa` with your signing service.

The workflow also runs every Monday and picks up the newest NuvioTVOS release. If an update clashes with the patch, the build fails and the patch needs updating.

## Files

| File | Purpose |
| --- | --- |
| `.github/workflows/build-nuvio.yml` | Builds the IPA |
| `nuvio-clean-copy-settings.patch` | All Newvio changes |
| `banner.svg` | README banner |

## Credits

Built on [NuvioTVOS](https://github.com/bobsupra/NuvioTVOS) by bobsupra and the Nuvio project. Their license applies to their code. This is an unofficial personal build and isn’t affiliated with Nuvio or Apple.
