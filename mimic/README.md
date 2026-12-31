# Serpent's Hand Mimic: PAC3 outfit

**Status:** built and checked outside Garry's Mod. The files are in this repository under mimic/. The walk-in and held items have not been tested in game.

## 1. Before you wear it on Civil Networks
Rules: https://civilnetworks.net/community/threads/scp-rp-rules.2244/
- 5.01: excessive PACs need approval through Character Bios (PAC request tag). The doorway is likely to count, so apply first.
- 5.10: the outfit has no entity part and does not change your model.
- 5.03: the doorway sound is set to a short radius. Don't spam it.

- Server restrictions: the outfit uses no combat effects, projected textures, halos or lights. The library picture and green edge are flat models.

## Serpent's Hand maul (separate outfit)
Load https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/maul.txt. To keep the mimic outfit on too, right-click empty space in the PAC3 part list and use **load > load from url** (the top-bar load replaces what is there).

Wheel entry `mimic_maul` is a toggle. On: your right hand reaches over your shoulder, pulls the maul off your back and brings it round. You then hold it in the game's own two-handed melee stance (`melee2`), standing or walking (about 1.4 s). Off: it goes back on your back (about 1.3 s). The stow animation also plays once when you first wear it. Stand still to draw and stow. Don't use it together with a held item. The maul is cosmetic only and deals no damage. A large weapon may need approval under rule 5.01.

`mimic_swing` (while the maul is out) plays the game's own two-handed melee swing (`range_melee2_b`), with a slight lean from the outfit so the head reaches the floor. It lands after about 0.4 s with a metal-on-metal bang, three quick impact frames, two shockwave rings, glowing cracks, a rune circle and flying rock. Stand still; walking cancels the effects. To put it on a key: `bind g "pac_event mimic_swing"`. The effects are plain models and one sound, with no lights, halos, particles or entity parts, and nothing deals damage. Rapidly flashing shapes appear at impact. Keep use occasional (rules 5.03 and 5.06), and check with staff that the slam doesn't count as a combat effect.

## Serpent's Hand shield (separate outfit)
Load https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/shield.txt (right-click in the part list > **load > load from url** to keep other outfits on). A large black and green tower shield with a central emerald. It appears only while you hold `riot_shield`, and hides that weapon's own model. It is cosmetic: the weapon still does the blocking, and its hit area doesn't change. Server rule 5.05 says weapons may not be re-skinned, so ask staff before using it.

## 2. Install
1. The files are already on the `main` branch, in the `mimic` folder.
2. Open one URL from the table in a browser to confirm it downloads.
3. In game open the PAC3 editor, clear the current outfit, then **load > load from url** and paste:
   - https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/mimic.txt
   - or https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/mimic_no_entity.txt (now the same outfit as `mimic.txt`)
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
| `mimic_tome` | toggle | A closed tome floats over your right hand |
| `mimic_token` | 4.5 s | Flips a two-faced token from your right hand. It lands, then rises to show the serpent emblem. Soft coin ring |
| `mimic_burn` | 5.5 s | A coded note appears above your hands, burns upward with a green edge and drops ash. Crackle sound |
| `mimic_disable` | toggle | Hides everything from this outfit |

Turn one held item off before turning on another, or they overlap. Holster your weapon first. Your arms use the game's own holding stances (`revolver` for the crystal ball and book, `duel` for the map, `slam` for the tome), so they keep holding the item while you stand, walk or run.

## 5. Using the entrance
Stand still and pick `mimic_library`. The doorway appears 58 units ahead and stays there.

| Seconds | What happens |
|---|---|
| 0 to 1.2 | Doorway fades in; sound plays |
| 1.4 to 2.4 | Doors swing toward you, opening onto the library |
| 2.6 to 4.8 | Your character walks forward through the doorway by itself |
| 8 to 9 | Doors close |
| 9.5 to 10.4 | Doorway fades and is gone |
| 11 | You reappear where you stood |

Only the drawn body walks: your real position and hitbox stay put. At about 4.3 s the drawn body is moved far below the map, so you vanish until the action ends. Your nameplate and shadow are not controlled by the outfit.

The doorway is not solid. View it in third person.

## 6. Hierarchy
```
Serpent's Hand Mimic (group)
  auto: noclip, auto: nodraw, wheel: mimic_disable
  ACTION enter library: command, sound, doorway, pelvis bone offset, walk animation
  ACTION manifest doorway: command, sound, doorway
  HOLD crystal ball / open book / map of Ways / floating tome:
                        command, game holding stance, prop models
```

## 7. Noclip and invisibility
- **Noclip:** PAC3's `is_in_noclip` event hides everything, and it returns when noclip ends.
- **Cloak:** `is_no_draw` hides everything only if the server's cloak uses NoDraw. I don't know how Civil Networks cloaks. If the doorway or props stay visible when cloaked, turn them off or use `mimic_disable`. PAC3 has no event for a server's own cloak state.

## 8. Test checklist (quiet server or singleplayer)
- [ ] `mimic_library`: your character walks straight into the doorway and, vanishes
- [ ] `mimic_orb`, `mimic_book`, `mimic_scroll`, `mimic_tome`: the item sits in your hands, standing and walking
- [ ] Noclip on and off; cloak on and off; `mimic_disable` on and off

The item positions, walk-in and vanish were calculated from the `Courier1.zip` skeleton and have not been seen in game. On a model with different proportions the hands may not meet the item.

## 9. Files and size
| Path | Size | Raw URL |
|---|---|---|
| `mimic/models/door_frame.obj` | 286.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_frame.obj |
| `mimic/models/door_glow.obj` | 60.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_glow.obj |
| `mimic/models/door_leaf_l.obj` | 154.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_leaf_l.obj |
| `mimic/models/door_leaf_r.obj` | 152.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_leaf_r.obj |
| `mimic/models/door_library.obj` | 13.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_library.obj |
| `mimic/models/door_veil.obj` | 13.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/door_veil.obj |
| `mimic/models/maul2_chunk.obj` | 1.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_chunk.obj |
| `mimic/models/maul2_crack.obj` | 15.1 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_crack.obj |
| `mimic/models/maul2_crackglow.obj` | 15.1 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_crackglow.obj |
| `mimic/models/maul2_eye.obj` | 8.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_eye.obj |
| `mimic/models/maul2_faces.obj` | 6.7 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_faces.obj |
| `mimic/models/maul2_flashb.obj` | 10.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_flashb.obj |
| `mimic/models/maul2_flashg.obj` | 9.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_flashg.obj |
| `mimic/models/maul2_flashw.obj` | 12.1 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_flashw.obj |
| `mimic/models/maul2_glow.obj` | 38.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_glow.obj |
| `mimic/models/maul2_gold.obj` | 97.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_gold.obj |
| `mimic/models/maul2_haft.obj` | 6.7 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_haft.obj |
| `mimic/models/maul2_iron.obj` | 78.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_iron.obj |
| `mimic/models/maul2_rune.obj` | 28.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_rune.obj |
| `mimic/models/maul2_shock.obj` | 41.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_shock.obj |
| `mimic/models/maul2_wrap.obj` | 13.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/maul2_wrap.obj |
| `mimic/models/mimic_clasp.obj` | 4.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_clasp.obj |
| `mimic/models/mimic_coat_tail_l.obj` | 111.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_coat_tail_l.obj |
| `mimic/models/mimic_coat_tail_r.obj` | 112.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_coat_tail_r.obj |
| `mimic/models/mimic_coat_torso.obj` | 112.1 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_coat_torso.obj |
| `mimic/models/mimic_hood.obj` | 392.0 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_hood.obj |
| `mimic/models/mimic_mantle.obj` | 177.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_mantle.obj |
| `mimic/models/mimic_mask.obj` | 98.1 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_mask.obj |
| `mimic/models/mimic_sash.obj` | 70.2 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_sash.obj |
| `mimic/models/mimic_satchel.obj` | 12.7 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/mimic_satchel.obj |
| `mimic/models/note_0.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/note_0.obj |
| `mimic/models/note_1.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/note_1.obj |
| `mimic/models/note_2.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/note_2.obj |
| `mimic/models/note_3.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/note_3.obj |
| `mimic/models/note_4.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/note_4.obj |
| `mimic/models/note_5.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/note_5.obj |
| `mimic/models/note_6.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/note_6.obj |
| `mimic/models/note_7.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/note_7.obj |
| `mimic/models/note_8.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/note_8.obj |
| `mimic/models/note_9.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/note_9.obj |
| `mimic/models/note_edge.obj` | 14.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/note_edge.obj |
| `mimic/models/note_flake.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/note_flake.obj |
| `mimic/models/prop_book_cover.obj` | 4.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_book_cover.obj |
| `mimic/models/prop_book_pages.obj` | 4.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_book_pages.obj |
| `mimic/models/prop_orb.obj` | 158.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_orb.obj |
| `mimic/models/prop_rods.obj` | 4.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_rods.obj |
| `mimic/models/prop_scroll.obj` | 0.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_scroll.obj |
| `mimic/models/prop_tome_cover.obj` | 7.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_tome_cover.obj |
| `mimic/models/prop_tome_pages.obj` | 2.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/prop_tome_pages.obj |
| `mimic/models/shield_back.obj` | 100.0 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/shield_back.obj |
| `mimic/models/shield_bezel.obj` | 6.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/shield_bezel.obj |
| `mimic/models/shield_front.obj` | 98.0 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/shield_front.obj |
| `mimic/models/shield_gemd.obj` | 2.2 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/shield_gemd.obj |
| `mimic/models/shield_geml.obj` | 2.0 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/shield_geml.obj |
| `mimic/models/shield_gemm.obj` | 3.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/shield_gemm.obj |
| `mimic/models/shield_grip.obj` | 15.2 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/shield_grip.obj |
| `mimic/models/shield_rim.obj` | 158.0 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/shield_rim.obj |
| `mimic/models/shield_rivets.obj` | 11.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/shield_rivets.obj |
| `mimic/models/shield_setting.obj` | 6.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/shield_setting.obj |
| `mimic/models/shield_spark.obj` | 2.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/shield_spark.obj |
| `mimic/models/shield_trim.obj` | 143.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/shield_trim.obj |
| `mimic/models/token_emblem.obj` | 8.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/token_emblem.obj |
| `mimic/models/token_plain.obj` | 8.1 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/token_plain.obj |
| `mimic/models/token_rim.obj` | 16.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/models/token_rim.obj |
| `mimic/outfit/maul.txt` | 277.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/maul.txt |
| `mimic/outfit/mimic.txt` | 73.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/mimic.txt |
| `mimic/outfit/mimic_no_entity.txt` | 73.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/mimic_no_entity.txt |
| `mimic/outfit/shield.txt` | 7.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/outfit/shield.txt |
| `mimic/sounds/maul5_clang.ogg` | 16.2 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/sounds/maul5_clang.ogg |
| `mimic/sounds/note_burn.ogg` | 34.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/sounds/note_burn.ogg |
| `mimic/sounds/token_ting.ogg` | 7.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/sounds/token_ting.ogg |
| `mimic/textures/cloth_charcoal.png` | 65.7 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/cloth_charcoal.png |
| `mimic/textures/cloth_emerald.png` | 66.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/cloth_emerald.png |
| `mimic/textures/cloth_green.png` | 65.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/cloth_green.png |
| `mimic/textures/cover.png` | 82.0 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/cover.png |
| `mimic/textures/emblem.png` | 4.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/emblem.png |
| `mimic/textures/glow.png` | 51.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/glow.png |
| `mimic/textures/leather.png` | 87.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/leather.png |
| `mimic/textures/library.png` | 118.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/library.png |
| `mimic/textures/map.png` | 4.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/map.png |
| `mimic/textures/mask.png` | 66.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/mask.png |
| `mimic/textures/maul2_black.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/maul2_black.png |
| `mimic/textures/maul2_dark.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/maul2_dark.png |
| `mimic/textures/maul2_eye.png` | 89.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/maul2_eye.png |
| `mimic/textures/maul2_face.png` | 8.0 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/maul2_face.png |
| `mimic/textures/maul2_glow.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/maul2_glow.png |
| `mimic/textures/maul2_gold.png` | 65.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/maul2_gold.png |
| `mimic/textures/maul2_iron.png` | 82.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/maul2_iron.png |
| `mimic/textures/maul2_rock.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/maul2_rock.png |
| `mimic/textures/maul2_white.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/maul2_white.png |
| `mimic/textures/maul2_wood.png` | 57.0 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/maul2_wood.png |
| `mimic/textures/maul2_wrap.png` | 5.7 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/maul2_wrap.png |
| `mimic/textures/note.png` | 7.9 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/note.png |
| `mimic/textures/note_ash.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/note_ash.png |
| `mimic/textures/note_ember.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/note_ember.png |
| `mimic/textures/orb.png` | 203.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/orb.png |
| `mimic/textures/pages.png` | 4.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/pages.png |
| `mimic/textures/portal_back.png` | 74.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/portal_back.png |
| `mimic/textures/shield_back.png` | 41.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/shield_back.png |
| `mimic/textures/shield_black.png` | 30.3 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/shield_black.png |
| `mimic/textures/shield_face.png` | 209.7 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/shield_face.png |
| `mimic/textures/shield_gemd.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/shield_gemd.png |
| `mimic/textures/shield_geml.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/shield_geml.png |
| `mimic/textures/shield_gemm.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/shield_gemm.png |
| `mimic/textures/shield_glow.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/shield_glow.png |
| `mimic/textures/shield_rim.png` | 80.6 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/shield_rim.png |
| `mimic/textures/shield_spark.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/shield_spark.png |
| `mimic/textures/token_emblem.png` | 5.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/token_emblem.png |
| `mimic/textures/token_plain.png` | 4.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/token_plain.png |
| `mimic/textures/token_rim.png` | 1.5 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/token_rim.png |
| `mimic/textures/tome.png` | 3.7 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/tome.png |
| `mimic/textures/wood_dark.png` | 177.4 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/mimic/textures/wood_dark.png |
| `Magic Cast.ogg` (already in your repo) | 82.8 KB | https://raw.githubusercontent.com/EclipseMC/scp/main/Magic%20Cast.ogg |

**Total: 5.18 MB of the 15 MB limit** (5.10 MB new, 83 KB existing).

## 10. Checked, and not checked
- PAC3's own OBJ parser read all 13 meshes.
- PAC3's own outfit decoder read both outfit files, and every property name exists in PAC3's source.
- Not checked: anything that needs the game running, including event timing, fades, the world anchoring, the NoDraw hide and Civil Networks' server settings.
- Existing repo models were not reused: each playermodel pack alone is close to the 15 MB limit. No Civil Networks server assets are used.
