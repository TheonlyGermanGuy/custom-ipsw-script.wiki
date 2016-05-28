A bundle tells the script the path of 

1. The Files
2. The patches
3. The IV's
4. The Key's
5. Miscellaneous paths and Firmware names

The Info.plist has these Fields:

Filename: Name of the ipsw
All_flash path: path to the "all_flash.<model>.production"
Firmware Files
    manifest: Path to manifest
    LLB, iBoot and Devicetree
        Name: Name of the file
        Patch: Path to the patch
        File: Path to the file
        IV: IV for decryption
        Key: Key for decryption

Replacing these with your values/strings and you can use other ipsws.

The patches are included in the same directory.
The patches are bsdiffs of the original _decrypted_ files and the patched _decrypted_ files.