# Serpent's Hand Mimic: PAC3 outfit

**Status:** built and checked outside Garry's Mod. The files are in this repository under mimic/. The world-fixed doorway has not been tested in game.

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
The outfit files no longer add clothing: your normal character shows. The unused clothing meshes and textures have been removed from the repository.

## 4. Event wheel
| Entry | Type | Does |
|---|---|---|
| `mimic_library` | one shot, 11 s | Full entrance |
| `mimic_doorway` | one shot, 6 s | Doorway appears, opens, closes, fades |
| `mimic_disable` | toggle | Hides the doorway and ends the body hide |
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
| 11 | With `mimic.txt`, you reappear |

With `mimic.txt`, your body is hidden once you are just past the doorway (walk through the opening, after second 2). With `mimic_no_entity.txt`, only the library panel hides you, so it works when seen from behind.

The doorway is not solid. It is a PAC3 part drawn with your outfit, so it can disappear for a viewer whose game is not drawing your character. View it in third person. Holster first, because weapons are not hidden.

## 6. Hierarchy
```
Serpent's Hand Mimic (group)
  auto: noclip           event is_in_noclip
  auto: nodraw           event is_no_draw
  wheel: mimic_disable   command toggle
  wheel: mimic_cloak     command toggle
  ACTION enter library (group)
    wheel: mimic_library   command, inverted
    portal sound
    door frame             alpha proxy, world position and facing proxies
      2 door leaves, library interior, reverse side, emerald edge
    crossing proxy > entity part NoDraw (mimic.txt only)
  ACTION manifest doorway (group)
    wheel: mimic_doorway, sound, doorway copy
```

## 7. Noclip and invisibility
- **Noclip:** PAC3's `is_in_noclip` event hides everything, and it returns when noclip ends.
- **Cloak:** `is_no_draw` hides everything only if the server's cloak uses NoDraw. I don't know how Civil Networks cloaks. If the outfit stays visible when cloaked, use `mimic_cloak`. PAC3 has no event for a server's own cloak state.

## 8. Test checklist (on a quiet server or singleplayer)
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
| `mimic/outfit/mimic.txt` | 19.2 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/mimic.txt |
| `mimic/outfit/mimic_no_entity.txt` | 18.0 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/mimic_no_entity.txt |
| `mimic/textures/glow.png` | 51.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/glow.png |
| `mimic/textures/library.png` | 118.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/library.png |
| `mimic/textures/portal_back.png` | 74.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/portal_back.png |
| `mimic/textures/wood_dark.png` | 177.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/wood_dark.png |
| `Magic Cast.ogg` (already in your repo) | 82.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/Magic%20Cast.ogg |

**Total: 1.19 MB of the 15 MB limit** (1.11 MB new, 83 KB existing).

## 10. Checked, and not checked
- PAC3's own OBJ parser read all 6 doorway meshes.
- PAC3's own outfit decoder read both outfit files, and every property name exists in PAC3's source.
- Not checked: anything that needs the game running, including event timing, fades, the world anchoring, the NoDraw hide and Civil Networks' server settings.
- Existing repo models were not reused: each playermodel pack alone is close to the 15 MB limit. No Civil Networks server assets are used.
