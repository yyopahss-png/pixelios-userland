# PixOS iOS Userland (Pixel 7 `panther` / Arch Linux fix)

Recipe and tools to build the **iOS 16.7.16** root filesystem (`userdata`) without `sudo` (`tools/build-ios-root-rootless.sh`), forked from [PixOS-Project/pixelios-userland](https://github.com/PixOS-Project/pixelios-userland).

## Changes in this fork (`arch-fsck-fix`)
- **`tools/build-ios-root-rootless.sh`**: added a fallback to a second `fsck.hfsplus -f -y` check (`appears to be OK`) when `fsck.hfsplus -f -n` from `hfsprogs 540.1-Linux` (Arch / CachyOS) falsely reports `Volume header needs minor repair (1, 0)` on clean journaled HFS+ volumes.

## Usage (for Pixel 7 `panther`)
1. Place the three decrypted/extracted IPSW DMGs (`087-86698-044.dmg`, `087-86593-047.dmg`, `087-86715-047.dmg`) in `~/pixelios-artifacts/ipsw-16.7.16/`.
2. Build `apfs-fuse` in `~/pixelios-artifacts/apfs-src/build/apfs-fuse`.
3. Build the root image:
   ```bash
   tools/build-ios-root-rootless.sh ~/pixelios-artifacts/ipsw-16.7.16 ~/pixelios-artifacts/out/panther-userdata.img
   ```
4. Pair with the [`yyopahss-png/pixelios-kernel`](https://github.com/yyopahss-png/pixelios-kernel) (`panther` branch) boot image:
   ```bash
   fastboot flash userdata ~/pixelios-artifacts/out/panther-userdata.img
   fastboot boot ~/pixelios-artifacts/out/panther-std/shim-boot-avb.img
   ```

## Note on GPU acceleration
This repository contains `sweetgl-mali` / `mesa-patches` for **Mali-G78 (`panfrost`, Pixel 6a)** only. Public `PixOS-Project` repositories do not include `libsweetgl.dylib` for **Mali-G710 CSF (`panther` / `cheetah`)**, so UI on Pixel 7 renders on CPU.

## Credits & License
Forked from [PixOS-Project/pixelios-userland](https://github.com/PixOS-Project/pixelios-userland); built on [ios-sweet](https://github.com/dipa-studio/ios-sweet) ([`LICENSE-ios-sweet.txt`](LICENSE-ios-sweet.txt)).
