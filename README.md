# 🧩 Bing Tweaks

Patches for the Microsoft Bing app (`com.microsoft.bing`), for use with Morphe.

## ❓ About

Bing's daily live wallpaper stamps a Bing logo in the bottom-right corner and always shows the
left side of the image. These patches fix both:

- **Remove wallpaper watermark**: the live wallpaper shows the image without the Bing logo.
- **Center wallpaper**: the live wallpaper is centered horizontally instead of aligned to the left edge.

After patching, set Bing as your live wallpaper again so it downloads a fresh, unmarked image.

### How to use these patches

Click the button below, or manually add this repo url to Morphe Manager: https://github.com/Ezorith/bing-tweaks

<a href="https://morphe.software/add-source?github=Ezorith/bing-tweaks">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

## 🩹 Patches list

<!-- PATCHES_START -->

<!-- Do not modify this section by hand. The patch list is generated when release.yml creates a new release.

     This section shows one row for each app. The details of each patch are in PATCHES.md,
     which is generated at the same time. -->

#### A list of the patches will automatically be shown here after the first release is created.

&nbsp;

<!-- PATCHES_END -->

## 🧑‍💻 Development

- Make all changes on the `dev` branch and use semantic commits (`feat:`, `fix:`, `chore:`).
  `feat:` and `fix:` commits create pre-releases; merge `dev` into `main` (no squash) for a stable release.
- Releases are created only by [release.yml](.github/workflows/release.yml). Do not edit generated files
  (`patches-list.json`, `patches-bundle.json`, `PATCHES.md`, `CHANGELOG.md`) by hand.
- See the [patcher documentation](https://github.com/MorpheApp/morphe-patcher/blob/main/docs/1_patcher_intro.md).

### ✅ Checking the patches against a real APK

`verifyPatch` applies the patches to an APK with the Morphe patcher and writes the patched APK.
It is a local check and is not part of the patches file.

```
./gradlew :patches:verifyPatch -Papk=path/to/base.apk -Pout=path/to/patched.apk
```

Use it after a Bing update to confirm the fingerprints still match.

### 🛠️ Building locally

- Run `./gradlew buildAndroid`
- The built patches .mpp file is found in `patches/build/libs/patches-*.mpp`
- Patch the mpp file using [Morphe-Desktop](https://github.com/MorpheApp/morphe-desktop)
  or Morphe Manager like any other patch bundle.

See the [Morphe documentation](https://github.com/MorpheApp/morphe-documentation) for more information.

## 📜 License

Bing Tweaks are licensed under the [GNU General Public License v3.0](LICENSE).
Bing Tweaks is an independent project, compatible with Morphe, and is not made by or affiliated
with the Morphe project or Microsoft.
