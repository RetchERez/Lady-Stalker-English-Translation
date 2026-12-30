# Lady Stalker English v1.0

By RetchERezzed

> English machine translation patch for Lady Stalker: Kako kara no Chousen on Super Famicom/SNES. Includes IPS patch, documentation, UI/font work, and translation fixes.

**[Download the latest version](https://github.com/RetchERez/Lady-Stalker-English-Translation/releases/latest)**

YES - finally!

English MACHINE TRANSLATION patch for:  
Lady Stalker: Kako kara no Chousen  
Super Famicom / SNES

This patch translates the main story, dialogue, menus, shops, equipment and
status screens, battle text, save/config screens, name entry, opening material,
and other mapped interface text into English. English fonts and several UI
areas were also rebuilt for readability.

## Is This Accurate?

As accurate as a machine can translate.

This is a MACHINE TRANSLATION, not an official or fully human-written
localization. Some wording may differ from a professional localization.

If bugs, errors, or grammatical issues are found, please report them. An update
will be provided in the future when corrections are available.

## Required Source ROM

Apply the IPS only to this clean, UNHEADERED Japanese ROM:

```text
Game:       Lady Stalker: Kako kara no Chousen
Region:     Japan
Size:       2,621,440 bytes / 2560 KiB
CRC32:      4390D719
MD5:        25694e43df2dd3f8cd756132778911a1
SHA-1:      fdf42f544af6bfb45d82556b62253f0f81cc6ba9
SHA-256:    d0275f6fdc38f26b53b017bdd7fe26e13b9871a93671c76f48800e4f733b2385
```

The SHA-256 and file size are the easiest checks to verify.

A 512-byte copier-headered image would be 2,621,952 bytes and is NOT the
verified source. The patch expects the 2,621,440-byte unheadered ROM.

Do not apply this patch over another translation or an already modified ROM.

## How To Patch

1. Make a backup of the clean Japanese ROM
2. Verify the source ROM using the checks above
3. Apply Lady_Stalker_ENG_v10.ips with an IPS patcher such as Floating IPS  
  or Lunar IPS
4. Start the newly patched ROM from a full emulator reset

Avoid old savestates from previous patch versions when checking menus or other
visual changes, since savestates can preserve old VRAM/tilemap data.

## Expected Patched ROM

```text
Size:       4,194,304 bytes / 4096 KiB / 4 MiB
CRC32:      3A59468A
MD5:        239bb4f45167e35bdf565e6100152ce8
SHA-1:      72fb43ed2cd5c8416f1475b3c4279949a3f4e542
SHA-256:    3a698798b844e248cd3cf612941d18d1837bc6af1805df18b6eff609bc97e3cf
```

The 4 MiB size is intentional. Extra ROM space is used for English text,
fonts, interface data, and translated opening/other assets. Do not trim the
patched ROM back to 2560 KiB.

## Patch File

Lady_Stalker_ENG_v10.ips  
SHA-256: 6e4c5fadaeef671c1e95465a35d7fea40d8866707d414038904979fd66565e75

## Special Thanks

Special thanks to the earlier Lady Stalker translation efforts at Aeon Genesis
Translation Proclamation and the contributors documented there:

Gideon Zhi - ROM hacking and project work  
satsu - translation work  
disnesquick - decompressor work

Aeon Genesis:  
https://aeongenesis.net/

Lady Stalker project:  
https://aeongenesis.net/projects/lady

This v1.0 is a separate MACHINE TRANSLATION. The unreleased Aeon Genesis
English script was not used as the wording source.

## Legal

Patch only. You need your own copy of the game; no ROM is included. See [LEGAL.md](LEGAL.md).

\*AI-Directed by Retch
