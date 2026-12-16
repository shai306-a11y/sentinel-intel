# sentinel-intel

Signed indicator lists for the [Sentinel](https://github.com/shai306-a11y/sentinel) Android app: signs of stalkerware and spyware that the app checks on the phone itself. Phones that are not connected to their own Sentinel server download the list from here about once a day.

This repository holds data only, never code.

| File | What it is |
|---|---|
| `ioc.json` | The list: app package names, signing-certificate fingerprints, domains, and SHA-256 hashes of known stalkerware app files, plus a `version`. |
| `manifest.json` | Version, creation time, size and SHA-256 of `ioc.json`, signed with ECDSA P-256. |

## How a phone checks a list

The app holds the public key. It takes a new list only if:

1. the signature on `manifest.json` is valid for that key;
2. `ioc.json` has exactly the size and SHA-256 in the manifest;
3. the version is newer than the list it already has.

A list that fails any check is ignored, and the phone keeps the list it has. The signed text is `sentinel-intel/1\n{version}\n{created}\n{sha256}\n{size}`. See `tools/sign_intel.py` and `android/.../intel/IntelUpdate.kt` in the Sentinel repository.

Android's public AOSP test key is never used as an indicator. Many legitimate system components are signed with it.

## Sources and licenses

The list is built with `tools/gen_android_ioc.py` from public indicators. The values are normalised (lower-case domains without `www.`, upper-case certificate hashes) and merged into one file.

- **Stalkerware indicators** by Echap, [AssoEchap/stalkerware-indicators](https://github.com/AssoEchap/stalkerware-indicators) (`ioc.yaml`, `samples.csv`). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Amnesty International Security Lab**, [AmnestyTech/investigations](https://github.com/AmnestyTech/investigations): NSO Group Pegasus, Cytrox/Predator, a surveillance campaign linked to a mercenary spyware company, Wintego Helios, NoviSpy (Serbia). Licensed under [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/).
- **Mobile Verification Toolkit indicators**, [mvt-project/mvt-indicators](https://github.com/mvt-project/mvt-indicators): Predator, RCS Lab, Quadream KingSpawn, Operation Triangulation, WyrmSpy and DragonEgg, EagleMsgSpy, Candiru (DevilsTongue), ResidentBat, Cellebrite, DarkSword, Coruna, Morpheus, BTMOB, Spyrtacus, Robco Ultramob. Licensed under MIT. The original research is credited in each set and in MVT's `indicators.yaml`.

The sources warn that their indicators come without any guarantee of accuracy. So does this list. A match is a reason to look closer, not proof, and no match is not a guarantee.

## Publishing a new list

```
python tools/gen_android_ioc.py --data-dir <server data dir>
python tools/sign_intel.py sign --key <private key> --out <this repository>
```

Then commit and push. The private key is never stored here.
