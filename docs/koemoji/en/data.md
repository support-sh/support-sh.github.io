# Data Handling

Last updated: December 11, 2026

This page is for anyone deciding whether KoeMoji can be used at work, including IT and security teams. It explains where recordings and transcriptions are processed, where they are stored, and where they are never sent. For details, see the [Privacy Policy](privacy.md) and [Terms of Use](terms.md).

## Summary

- **Transcription and summaries run entirely on the iPhone.** The developer has no servers. There is no account
- **The App never sends your audio or transcriptions anywhere.** The developer cannot see or hear them
- Once the speech data for a language is installed, **transcription works in Airplane Mode**
- The App includes no third-party SDKs for ads, analytics or crash reporting

## Where processing happens

| Processing | Where | How |
|---|---|---|
| Speech to text | On the iPhone | Apple's speech recognition (SpeechAnalyzer in the Speech framework) |
| Key-point summaries | On the iPhone (Apple Intelligence devices only) | Apple's on-device language model (Foundation Models). Private Cloud Compute is not used |
| Dictionary replacements | On the iPhone | The App itself |

## When the network is used

The App has no networking code of its own. Network access happens only when:

1. **Speech data for a language is downloaded** (on first use and when you switch the transcription language). iOS fetches it from Apple. No audio or transcription is sent
2. **You buy or restore the App on the App Store.** Apple handles this
3. You open Help, Terms of Use or Privacy Policy from Settings (this site opens in Safari)

## Where data is stored

| Data | Location | iCloud Backup |
|---|---|---|
| Recorded and imported audio | The App's container (Application Support) | **Not included** (excluded from backups) |
| Transcriptions, summaries, Dictionary | The App's container (SwiftData) | **Included** if iCloud Backup is turned on for your iPhone |

- Nothing is synced to iCloud or copied to other devices automatically
- Data is protected by iOS's standard file protection. Please set a passcode on your iPhone
- Deleting the App deletes both the audio and the transcriptions

## When data leaves the iPhone

Audio and transcriptions leave the iPhone only when **you export them yourself** (sending or saving a text, subtitle or Word file from the share sheet), and through the iCloud Backup described above.

## Using KoeMoji at work

- KoeMoji is a paid app on the App Store with no in-app purchases or subscriptions. Organizations can buy and distribute it in volume through Apps and Books in Apple Business Manager
- Get consent from the people you record. Also check whether your workplace allows recording on personal devices and storing data on them
- KoeMoji has not been certified for any specific field such as healthcare or legal services
