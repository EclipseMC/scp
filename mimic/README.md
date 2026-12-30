# Serpent's Hand Mimic: PAC3 outfit

**Status:** built and checked outside Garry's Mod. The files are in this repository under mimic/. The walk-in and held items have not been tested in game.

## 1. Before you wear it on Civil Networks
Rules: https://civilnetworks.net/community/threads/scp-rp-rules.2244/
- 5.01: excessive PACs need approval through Character Bios (PAC request tag). The doorway is likely to count, so apply first.
- 5.10: PAC3 must not be set as the ENTITY without approval. `mimic.txt` uses an entity part only to stop drawing your body after you pass through (no model change). Ask about it in your application. `mimic_no_entity.txt` has no entity part.
- 5.03: the doorway sound is set to a short radius. Don't spam it.

- Server restrictions: the outfit uses no combat effects, projected textures, halos or lights. The library picture and green edge are flat models.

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
The outfit files add no clothing: your normal character shows.

## 4. Event wheel
| Entry | Type | Does |
|---|---|---|
| `mimic_library` | one shot, 11 s | Doorway appears and your character walks into it |
| `mimic_doorway` | one shot, 6 s | Doorway appears, opens, closes, fades |
| `mimic_orb` | toggle | Holds a crystal ball in both hands |
| `mimic_book` | toggle | Reads an open book |
| `mimic_scroll` | toggle | Studies a map of the Ways |
| `mimic_tome` | toggle | A closed tome floats over your left hand |
| `mimic_disable` | toggle | Hides everything from this outfit |

Turn one held item off before turning on another, or they overlap. Holster your weapon first. The arm poses replace your normal idle and leg animation while on, so use them standing still.

## 5. Using the entrance
Stand still and pick `mimic_library`. The doorway appears 58 units ahead and stays there.

| Seconds | What happens |
|---|---|
| 0 to 1.2 | Doorway fades in; sound plays |
| 1.4 to 2.4 | Doors open onto the library |
| 2.6 to 4.8 | Your character walks forward through the doorway by itself |
| 8 to 9 | Doors close |
| 9.5 to 10.4 | Doorway fades and is gone |
| 11 | You reappear where you stood |

Only the drawn body walks: your real position and hitbox stay put. With `mimic.txt` the body vanishes at about 4.3 s. With `mimic_no_entity.txt` there is no vanish: the library panel covers you from the front, but you can be seen behind the doorway, especially after it fades.

The doorway is not solid. View it in third person.

## 6. Hierarchy
```
Serpent's Hand Mimic (group)
  auto: noclip, auto: nodraw, wheel: mimic_disable
  ACTION enter library: command, sound, doorway, pelvis bone offset, walk animation
                        (+ entity part NoDraw in mimic.txt)
  ACTION manifest doorway: command, sound, doorway
  HOLD crystal ball / open book / map of Ways / floating tome:
                        command, custom arm animation, prop models
```

## 7. Noclip and invisibility
- **Noclip:** PAC3's `is_in_noclip` event hides everything, and it returns when noclip ends.
- **Cloak:** `is_no_draw` hides everything only if the server's cloak uses NoDraw. I don't know how Civil Networks cloaks. If the doorway or props stay visible when cloaked, turn them off or use `mimic_disable`. PAC3 has no event for a server's own cloak state.

## 8. Test checklist (quiet server or singleplayer)
- [ ] `mimic_library`: your character walks straight into the doorway and, with `mimic.txt`, vanishes
- [ ] `mimic_orb`, `mimic_book`, `mimic_scroll`, `mimic_tome`: arms reach the item; toggling off restores your arms
- [ ] Noclip on and off; cloak on and off; `mimic_disable` on and off

The arm poses and walk-in were calculated from the `Courier1.zip` skeleton and have not been seen in game. On a model with different proportions the hands may not meet the item.

## 9. Files and size
| Path | Size | Raw URL |
|---|---|---|
| `mimic/models/door_frame.obj` | 286.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_frame.obj |
| `mimic/models/door_glow.obj` | 60.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_glow.obj |
| `mimic/models/door_leaf_l.obj` | 154.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_leaf_l.obj |
| `mimic/models/door_leaf_r.obj` | 152.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_leaf_r.obj |
| `mimic/models/door_library.obj` | 13.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_library.obj |
| `mimic/models/door_veil.obj` | 13.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_veil.obj |
| `mimic/models/prop_book_cover.obj` | 4.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_book_cover.obj |
| `mimic/models/prop_book_pages.obj` | 4.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_book_pages.obj |
| `mimic/models/prop_orb.obj` | 158.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_orb.obj |
| `mimic/models/prop_rods.obj` | 4.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_rods.obj |
| `mimic/models/prop_scroll.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_scroll.obj |
| `mimic/models/prop_tome_cover.obj` | 7.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_tome_cover.obj |
| `mimic/models/prop_tome_pages.obj` | 2.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_tome_pages.obj |
| `mimic/outfit/mimic.txt` | 34.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/mimic.txt |
| `mimic/outfit/mimic_no_entity.txt` | 33.7 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/mimic_no_entity.txt |
| `mimic/textures/cover.png` | 82.0 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/cover.png |
| `mimic/textures/glow.png` | 51.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/glow.png |
| `mimic/textures/library.png` | 118.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/library.png |
| `mimic/textures/map.png` | 4.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/map.png |
| `mimic/textures/orb.png` | 203.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/orb.png |
| `mimic/textures/pages.png` | 4.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/pages.png |
| `mimic/textures/portal_back.png` | 74.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/portal_back.png |
| `mimic/textures/tome.png` | 3.7 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/tome.png |
| `mimic/textures/wood_dark.png` | 177.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/wood_dark.png |
| `Magic Cast.ogg` (already in your repo) | 82.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/Magic%20Cast.ogg |

**Total: 1.69 MB of the 15 MB limit** (1.61 MB new, 83 KB existing).

## 10. Checked, and not checked
- PAC3's own OBJ parser read all 13 meshes.
- PAC3's own outfit decoder read both outfit files, and every property name exists in PAC3's source.
- Not checked: anything that needs the game running, including event timing, fades, the world anchoring, the NoDraw hide and Civil Networks' server settings.
- Existing repo models were not reused: each playermodel pack alone is close to the 15 MB limit. No Civil Networks server assets are used.
