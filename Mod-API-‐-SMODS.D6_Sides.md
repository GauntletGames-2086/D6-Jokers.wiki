# API documentation: `SMODS.D6_Side`
`SMODS.D6_Side` represents each individual side of every D6 Joker. 

## Required Parameters
- `key = "chips_side"`: The D6 Side key
  - Note that this API does not have an innate prefix or suffix, and mod prefix is omitted. 
- `loc_txt = {}`: Skeleton: 
```
{
	name = "{C:attention}Chips{}", --Shown as name in joker desc
	text = {
		"{C:chips}+#1#{C:attention} Chips" --Shown in joker desc
	},
	label = "Chips" --Shown as name in tooltip and collections menu
}
```
- `atlas = "atlas_key"`: The atlas of the D6 Side. Included as due to how D6 Side injection works the game will default to the sticker atlas instead of a D6 Side atlas. Will try to fix later. 

## Additional Parameters
- `config = {}`: Where variables are stored. 
- `pos = {x=0, y=0}`: Position of the D6 Side atlas when appearing in joker descriptions. This should be set to where the die face in the 1st position would be, and all other positions of the die are to the left clockwise. Refer to the sprite atlases used in this mod for reference. 
- `icon_pos = {x=0, y=0}`: The position of the D6 Side icon. Used in collection and tooltips. 
  - Note that custom icon atlases are NOT supported yet. The game will always use the main mod `d6_side_icons` atlas. 
- `upgrade = "chips_plus_side"`: The key of the D6 Side that this side will upgrade to. 
- `order = 1`: The order of the D6 Side in the collections menu and in the tooltips. 

## API Functions
- Methods: 
  - `SMODS.D6_Side.reverse_lookup_name[<D6 Side name>]`: Returns the key from the name of the D6 Side (set to the D6 Side's `self.loc_txt.label` text). 
  - `SMODS.D6_Side.get_obj(key)`: Returns the SMODS.D6_Side object
  - `SMODS.D6_Side.get_die_info(context, die_side_key, card, ignore_debuff)`: Returns info about active D6 sides. 
    - `context = "left", card = card, ignore_debuff = nil/true`: Returns the D6 Side object to the left of specified card. 
    - `context = "count", die_side_key = <D6 Side key>, ignore_debuff = nil/true`: Returns list of all D6 Sides active that match the specified key. 
  - `SMODS.D6_Side.is_die_side(die_key_to_check, die_key, card)`: Checks if the die keys specified are the same. Exists for possible manipulation of the return (i.e. "Bypass X" effect) (this is not supported yet xdd)
- Functions: 
  - `loc_vars(self, info_queue, card)`: Used for passing variables in D6 Side descriptions. 
  - `add_to_deck(self, card, from_debuff, from_roll)`: Used when the D6 Side is initially rolled. `from_roll` checks for if it's from the card being purchased/spawned or when the D6 Joker selects this side. 
  - `remove_from_deck(self, card, from_debuff, from_roll)`: Used when the D6 Side is being removed. `from_roll` checks for if it's from the card being destroyed or after D6 Joker is rolled. 
  - `calculate(self, card, context)`: Used when calculating D6 Side effect. 
  - `calc_dollar_bonus(self, card)`: Used when calculating money earned at end of round. 