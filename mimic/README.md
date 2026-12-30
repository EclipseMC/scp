# Serpent's Hand Mimic: PAC3 outfit

**Status:** built and checked outside Garry's Mod. The files are in this repository under mimic/. The world-fixed doorway has not been tested in game.

## 1. Before you wear it on Civil Networks
Rules: https://civilnetworks.net/community/threads/scp-rp-rules.2244/
- 5.01: capes and excessive PACs need approval through Character Bios (PAC request tag). The hood, shoulder mantle, long coat and doorway are likely to count, so apply first.
- 5.10: PAC3 must not be set as the ENTITY without approval. `mimic.txt` uses an entity part only to stop drawing your body after you pass through (no model change). Ask about it in your application. `mimic_no_entity.txt` has no entity part.
- 5.03: the doorway sound is set to a short radius. Don't spam it.

## 2. Install
1. The files are already on the `main` branch, in the `mimic` folder.
2. Open one URL from the table in a browser to confirm it downloads.
3. In game open the PAC3 editor, clear the current outfit, then **load > load from url** and paste:
   - https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/mimic.txt
   - or https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/mimic_no_entity.txt
4. Save it locally, then wear it.
5. Bind the wheel once in console: `bind g +pac_events` (any free key).

Nothing is installed on the server. PAC3 downloads the meshes, textures and sound from the raw links on each viewer's PC. Viewers need PAC3 enabled, and their PAC web content limits can block downloads.

## 3. Look
| Piece | Bone | Texture |
|---|---|---|
| Deep hood | Head | charcoal |
| Lower-face veil with emerald stitching | Head | veil |
| Ragged shoulder mantle | Spine4 | muted green |
| Coat body, open at the front | Spine1 | charcoal |
| Two coat tails | Left and right thigh | charcoal |
| Emerald sash | Pelvis | emerald |
| Satchel | Pelvis | leather |
| Small hand-and-serpent clasp (original design) | Spine4 | emblem |

Your job's player model shows underneath. It is not changed. Hats and helmets may clip the hood.

## 4. Event wheel
| Entry | Type | Does |
|---|---|---|
| `mimic_library` | one shot, 11 s | Full entrance |
| `mimic_doorway` | one shot, 6 s | Doorway appears, opens, closes, fades |
| `mimic_disable` | toggle | Hides the whole outfit and doorway; your normal appearance remains |
| `mimic_cloak` | toggle | Same, for use when cloaked |

## 5. Using the entrance
The doorway appears 58 units in front of you and **stays at that spot**. Walk into it yourself.

| Seconds | What happens |
|---|---|
| 0 to 1.2 | Doorway fades in; sound plays. Stand still for the first moment |
| 1.4 to 2.4 | Doors open onto the library |
| 2.4 to 8 | Walk straight through |
| 8 to 9 | Doors close |
| 9.5 to 10.4 | Doorway fades and is gone |
| 11 | With `mimic.txt`, you and the outfit reappear |

With `mimic.txt`, your body and outfit are hidden once you are just past the doorway (walk through the opening, after second 2). With `mimic_no_entity.txt`, only the library panel hides you, so it works when seen from behind.

The doorway is not solid. It is a PAC3 part drawn with your outfit, so it can disappear for a viewer whose game is not drawing your character. View it in third person. Holster first, because weapons are not hidden.

## 6. Hierarchy
```
Serpent's Hand Mimic (group)
  auto: noclip           event is_in_noclip
  auto: nodraw           event is_no_draw
  wheel: mimic_disable   command toggle
  wheel: mimic_cloak     command toggle
  OUTFIT (group)
    9 models
  ACTION enter library (group)
    wheel: mimic_library   command, inverted
    portal sound
    door frame             alpha proxy, world position and facing proxies
      2 door leaves, library interior, reverse side, emerald edge, light
    crossing proxies, group with entity part NoDraw (mimic.txt only)
  ACTION manifest doorway (group)
    wheel: mimic_doorway, sound, doorway copy
```

## 7. Noclip and invisibility
- **Noclip:** PAC3's `is_in_noclip` event hides everything, and it returns when noclip ends.
- **Cloak:** `is_no_draw` hides everything only if the server's cloak uses NoDraw. I don't know how Civil Networks cloaks. If the outfit stays visible when cloaked, use `mimic_cloak`. PAC3 has no event for a server's own cloak state.

## 8. Test checklist (on a quiet server or singleplayer)
- [ ] All nine pieces appear and sit correctly on your job model
- [ ] Coat tails look acceptable walking, crouching and sitting
- [ ] `mimic_doorway` fades in and out (if it pops in solid, the fade is not supported by the mesh material; it still cleans up)
- [ ] The doorway stays put while you walk and turn the camera
- [ ] `mimic_library`: doors open, you walk through and disappear, nothing remains
- [ ] With `mimic.txt`: afterwards your skin, size and body look as before (PAC3 resets skin to 0 and size to 1 when an entity part hides)
- [ ] Noclip on and off; cloak on and off; `mimic_disable` on and off
- [ ] The doorway sound may play once when you first wear the outfit

## 9. Files and size
| Path | Size | Raw URL |
|---|---|---|
| `mimic/models/door_frame.obj` | 286.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_frame.obj |
| `mimic/models/door_glow.obj` | 60.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_glow.obj |
| `mimic/models/door_leaf_l.obj` | 154.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_leaf_l.obj |
| `mimic/models/door_leaf_r.obj` | 152.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_leaf_r.obj |
| `mimic/models/door_library.obj` | 13.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_library.obj |
| `mimic/models/door_veil.obj` | 13.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_veil.obj |
| `mimic/models/mimic_clasp.obj` | 4.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_clasp.obj |
| `mimic/models/mimic_coat_tail_l.obj` | 111.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_coat_tail_l.obj |
| `mimic/models/mimic_coat_tail_r.obj` | 112.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_coat_tail_r.obj |
| `mimic/models/mimic_coat_torso.obj` | 112.1 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_coat_torso.obj |
| `mimic/models/mimic_hood.obj` | 392.0 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_hood.obj |
| `mimic/models/mimic_mantle.obj` | 177.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_mantle.obj |
| `mimic/models/mimic_mask.obj` | 98.1 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_mask.obj |
| `mimic/models/mimic_sash.obj` | 70.2 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_sash.obj |
| `mimic/models/mimic_satchel.obj` | 12.7 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_satchel.obj |
| `mimic/outfit/mimic.txt` | 25.7 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/mimic.txt |
| `mimic/outfit/mimic_no_entity.txt` | 23.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/mimic_no_entity.txt |
| `mimic/textures/cloth_charcoal.png` | 65.7 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/cloth_charcoal.png |
| `mimic/textures/cloth_emerald.png` | 66.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/cloth_emerald.png |
| `mimic/textures/cloth_green.png` | 65.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/cloth_green.png |
| `mimic/textures/emblem.png` | 4.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/emblem.png |
| `mimic/textures/glow.png` | 51.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/glow.png |
| `mimic/textures/leather.png` | 87.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/leather.png |
| `mimic/textures/library.png` | 118.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/library.png |
| `mimic/textures/mask.png` | 66.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/mask.png |
| `mimic/textures/portal_back.png` | 74.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/portal_back.png |
| `mimic/textures/wood_dark.png` | 177.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/wood_dark.png |
| `Magic Cast.ogg` (already in your repo) | 82.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/Magic%20Cast.ogg |

**Total: 2.62 MB of the 15 MB limit** (2.54 MB new, 83 KB existing).

## 10. Checked, and not checked
- PAC3's own OBJ parser read all 15 meshes (8,040 triangles).
- PAC3's own outfit decoder read both outfit files, and every property name exists in PAC3's source.
- Fit was checked against the skeleton and body of the playermodel in `Courier1.zip`. The preview images are my renderer, not the game.
- Not checked: anything that needs the game running, including event timing, fades, the world anchoring, the NoDraw hide and Civil Networks' server settings.
- Existing repo models were not reused: each playermodel pack alone is close to the 15 MB limit. No Civil Networks server assets are used.
