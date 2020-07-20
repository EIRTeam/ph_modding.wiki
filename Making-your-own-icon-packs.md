This page explains how to write your own icon packs, so you can make your own note icons.

Generally in order to be able to use an icon pack, only three things are required.

* An icon_pack.json definition file: This file is used internally to build icon packs and let the game know which graphics should be assigned for which note types.
* An atlas.json file: We use atlasify to generate an atlas file and this file is the one that takes care of the mapping from original asset name.
* An atlas.png file: This is the actual graphics file used by the game.

An example of a complete icon pack is included in this repository, you might use it as reference.

Atlases should be power of two images, also they should include 

You should create a notes folder next to your icon_pack.json for convenience and for easy building using atlasify, it is not required to include this folder with the pack though.

# icon_pack.json

The icon_pack.json is also used by HeartbeatNoteGenerator to build the game's graphics from simple shape SVGs, so some keys can be ignored, this will be noted where possible.

HeartbeatNoteGenerator is a very hacky bespoke script, so I don't recommend using it unless you want to copy PH's note style.

This file should have two main keys, the name, which is the icon pack's name and the graphics object.

Inside the graphics object there should be keys for each note type, the following note types are available:

* UP
* DOWN
* LEFT
* RIGHT
* SLIDE_LEFT
* SLIDE_LEFT_HOLD_PIECE: Slide chain small piece left
* SLIDE_RIGHT
* SLIDE_RIGHT_HOLD_PIECE: Slide chain small piece right
* HEART

Inside each note key there should be an object which defines the following values:

* color: Lets the game know what color to assign this note, this is used for trails
* trail_margin: Used for hollow notes, so the trail isn't visible inside them.
* uses_custom_shadow: Used for HeartbeatNoteGenerator, has no effect in game
* shadow_color: ditto
* src: Object containing graphic definitions.

## Graphic definitions

The src object for each note type should be a JSON object with the graphic type as a key, if you implement an icon pack you MUST implement all icon graphics for each type you decide to include in your icon_pack.json.

The following graphic types are available:

* note: Normal notes
* target: Normal targets
* multi_note: Multi note specific note graphic
* multi_note_target: Multi note specific target graphic

Non-slide note types also have the following graphic types available:

* sustain_note: Sustain note
* sustain_target: Sustain target
* double_note: Double notes
* double_target: Double target

Additionally, slide chain pieces have the target_blue graphic type, which is used when holding slide chains and they turn blue.

Graphic definition objects are defined in the following way:

* style: Used for HeartbeatNoteGenerator, not required
* src_path: Ditto, can safely be unused
* target_path: Target path for the graphic relative to the icon_pack, this is the same path that should be defined in the atlas.json for the graphic

## Example

    {
        "name": "Arrows",
        "graphics": {
            "LEFT": {
                "color": "#f971d3",
                "shadow_color": "#f5a0de",
                "uses_custom_shadow": true,
                "src": {
                    "note": {
                        "style": "normal",
                        "src_path": "notes/Left",
                        "target_path": "notes/Left"
                    },
                    "target": {
                        "style": "target",
                        "src_path": "notes/Left",
                        "target_path": "notes/Left_target"
                    },
                    "hold_target": {
                        "style": "hold_target",
                        "src_path": "notes/Left",
                        "target_path": "notes/Left_hold_target"
                    },
                    "multi_note": {
                        "style": "multi_note",
                        "src_path": "notes/Left",
                        "target_path": "notes/Left_multi_note"
                    },
                    "multi_note_target": {
                        "style": "multi_note_target",
                        "src_path": "notes/Left",
                        "target_path": "notes/Left_multi_note_target"
                    },
                    "double_target": {
                        "style": "target_with_fill_color",
                        "src_path": "notes/Double_left",
                        "target_path": "notes/Double_left_target"
                    },
                    "double_note": {
                        "style": "normal",
                        "src_path": "notes/Double_left",
                        "target_path": "notes/Double_letf"
                    }
                }
            },
    }
# Atlasify pipeline
Below we describe the pipeline used when actually developing the game, this is an example but you might use it as a starting point.

For building atlases, an script is used this script is included for reference as build_atlases.py in the scripts folder in this repository, however this script also includes shadow baking code, generally all you need to know is that we call atlasify with the following params from your icon pack's folder (where your icon_pack.json resides):

`atlasify -ast -o atlas.png -p 2 --trim --extrude 1 -m 1024,1024 --save <your_notes_folder>`

<your_notes_folder> should be the notes folder we talked about earlier.

# Loading in the game

In order to load icon packs in the game you should place them in <your_user_folder>/icon_packs, so that the full route is <your_user_folder>/icon_packs/your_icon_pack/icon_pack.json.

Currently icon packs cannot be hot reloaded, a full game reset is necessary.

# Some notes
* If a note type is missing the fallback icon pack is used instead, this is the same icon pack included in this release.