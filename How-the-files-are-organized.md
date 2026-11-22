# How the files are organized

What each folder is, what each file type is, and why CLS files look half empty.

Understanding this is the difference between making mods and copying steps without knowing what's happening.

## The three folders

Everything lives under `Space Marine 2\client_pc\root\`:

| Folder | What it is | Does the game read it? |
|---|---|---|
| `mods_source\` | **Your workshop.** The game sources, decompressed. You edit here. | ❌ Never |
| `local\` | **Your mod under test.** Loose files that override the originals. | ✅ Yes |
| `mods\` | **Packed mods.** `.pak` files ready to distribute. | ✅ Yes |

✅ Verified: the game ignores `mods_source\` entirely. You can edit anything you like in there and nothing will change in-game until you copy the result into `local\`.

That split is deliberate. `mods_source\` is your working copy, all 522 MB of it, and stays intact as a reference. `local\` holds only the two or three files your mod actually changes.

### Why copy instead of move

When you finish an edit, **copy** to `local\`, don't move. If you move, you lose your edited source, and next time you want to tweak the mod you'll be starting from scratch.

## The path rule

✅ Verified — the most common mistake when installing a mod

To take a file from your workshop into `local\`:

> Take the full path, **delete everything up to and including `mods_source\default_other\`**, and recreate the rest inside `local\`.

A real example:

```
mods_source\default_other\ ssl\characters\player\marine\outfits\story_titus\file.cls
                   local\ ssl\characters\player\marine\outfits\story_titus\file.cls
                           └────────── this part stays byte-for-byte identical ──────────┘
```

You have to create the intermediate folders by hand. If the hierarchy doesn't match **exactly**, the game never finds the file and your mod does nothing — no warning, no error.

## The file types

### `.cls` — actor classes

✅ Verified

An *actor* is anything in the game with logic of its own: Titus, a bolter, an explosive barrel. A `.cls` defines a class of actor.

They are **plain text**. You can open them in Notepad and read them. Here's how Titus's starts:

```
properties   =   {
   geom   =   {
      nameTpl   =   "cc_titus"
   }
   prop_character_tags   =   {
      tags   =   {
         CLASS   =   {
            __value   =   "MARINE_TITUS"
            __type   =   "CharacterTag"
         }
      }
   }
```

And the **last line of the file** declares what it inherits from:

```
__type   =   "pc_marine_story_authority"
```

### `.prop` — properties

📄 Official docs

These describe individual properties that get plugged into an actor: geometry, sound, animation. Even "can take damage" is a property, which is why it can be attached to an enemy or to a piece of scenery alike.

### `.sso` — generic classes

📄 Official docs

Arbitrary classes that aren't actors: the checkpoint system, enemy spawn logic, accessibility settings. For instance `clip_settings.sso` configures magazine capacity and reload behavior.

### `.resource` — dependency manifest

✅ Verified

A list of everything that object needs in order to load. **The editor generates it for you on save** — you never write one by hand.

It's text, in YAML format. Trimmed down, Titus's looks like this:

```yaml
__type: res_desc_cls
cls: pc_marine_pve_story_titus_authority.cls
linksDesc:
- res://ssl/cloth/prop_cloth_sim.prop.resource
- res://ssl/math/physics/prop_phys_jiggle.prop.resource
linksTpl:
- res://tpl/cc_titus.tpl/cc_titus.tpl.resource
parents:
- res://ssl/characters/player/marine/pc_marine_story_authority.cls.resource
typemask:
- client
```

Note `parents:` — inheritance shows up here too.

> ⚠️ If you extracted the sources incorrectly (see [Setting up the environment](Setting-up-the-environment)), the editor generates **invalid** `.resource` files and the game crashes. Diagnostic trick: delete your mod's `.resource` and launch. If it starts now, your sources are badly extracted and Step 2 has to be redone from scratch.

## Inheritance: why CLS files look empty

✅ Verified

A `.cls` stores **only what differs** from its parent. Everything else is inherited. That's why a 59 KB file defines a mere 14 properties: the rest comes from above.

Titus's real chain, with the number of properties each level defines:

```
pc_marine_pve_story_titus_authority     14 properties    59 KB
      v
pc_marine_story_authority                4 properties     1 KB
      v
pc_marine_pve_authority                 25 properties    25 KB
      v
pc_marine_base_authority               114 properties   150 KB   <- the big one
      v
player_character_authority              12 properties     2 KB
      v
net_actor_client                         0 properties
      v
net_actor                                0 properties
      v
iactor                                   (engine class)
```

`pc_marine_base_authority` is where nearly everything shared by all marines lives. Titus only adds his 14 differences.

### The example that explains everything

Titus's `geom` block contains **a single line**:

```
   geom   =   {
      nameTpl   =   "cc_titus"
   }
```

There's no `scale` line at all. Does that mean Titus has no scale? No — he inherits it, and it's `1`.

The moment you change Scale to `2` in the editor and save, this appears:

```diff
  properties   =   {
     geom   =   {
        nameTpl   =   "cc_titus"
+       scale   =   2
     }
```

That one new line is, literally, your entire mod.

This is also why modified values show up **in bold** in the editor: bold means "this value is no longer inherited, I define it". The arrow button next to it reverts to inherited.

### The practical consequence

The higher up you edit, the more you affect. Changing scale in `pc_marine_base_authority` resizes **every** marine in the game at once. Changing it in Titus's CLS resizes only him.

## Naming: `authority` and `client`

✅ Verified

You'll see the same files duplicated with two suffixes:

| Suffix | Who it is |
|---|---|
| `_authority` | The player controlling that character — **you** |
| `_client` | How everyone else sees them |

To another player, they are the *authority* and you are the *client*. For a single-player mod, `_authority` is usually all you need.

> ⚠️ **Watch out for sibling files.** Titus's folder holds ten `.cls` files: `_authority`, `_client`, `_assault_`, `_damaged_`, `_undamaged_`, `_deathwatch_`... They are distinct actors. Editing the wrong one is the classic cause of "the game says MODS DETECTED but I don't see any change".

## Next

With this clear, the next step is making a real mod: change a value, copy it to `local\`, and see it in-game.
