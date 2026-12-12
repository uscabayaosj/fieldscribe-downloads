# FieldScribe Desktop for Mac

[Download the latest installer](https://github.com/uscabayaosj/fieldscribe-downloads/releases/latest/download/FieldScribe-Desktop-universal.dmg) · [Release notes and SHA-256 checksums](https://github.com/uscabayaosj/fieldscribe-downloads/releases/latest)

The universal Mac application runs on Apple silicon and Intel Macs. Open the disk image, drag FieldScribe Desktop to Applications and eject the disk image. If you prefer a ZIP, choose `FieldScribe-Desktop-universal.zip` from the same release.

## Updating

Save your work and close FieldScribe Desktop before replacing the application. If an older version cannot check for updates, use the installer above once. Versions starting with 2.2.15 can check this page from **Help → Check for Updates**. For the Mac App Store edition, use the App Store.

## Checking an installer

To check a disk image saved in Downloads, run the following in Terminal and compare the result with the DMG entry in `SHA256SUMS.txt` from the same release.

```sh
shasum -a 256 ~/Downloads/FieldScribe-Desktop-universal.dmg
```

If the values differ or macOS cannot verify the app, stop and download a fresh copy. Keep macOS security settings in place.

[FieldScribe website](https://uscabayaosj.github.io/fieldscribe-site/) · [Open the field journal in your browser](https://uscabayaosj.github.io/fieldscribe/)
