# API documentation: `SMODS.D6_Joker`
`SMODS.D6_Joker` is used to load all of the API required to make D6 Sides function. If you want to make a D6 Joker, you must extend this
## Required Parameters
- The same as required by `SMODS.Joker`
  - i.e. `key`, `loc_txt`
- `d6_sides`: A table with 6 positions, each set to a valid D6 Side key. 
```
{
	[1] = "chips_side",
	[2] = "mult_side",
	[3] = "chips_side",
	[4] = "mult_side",
	[5] = "chips_side",
	[6] = "mult_side"
}
```
## Additional Parameters
- All of the optional parameters provided by `SMODS.Joker`. 
- `upgrade = "basic_die"`: The key of the die that this D6 Joker will upgrade to when an upgrade effect is used. 
- `impure = false`: Is the die an "Impure" die. 
- `omit_d6_sides_desc = false`: Removes the descriptions of the D6 Side. 
## API Functions
Same as provided to `SMODS.Joker`. Two notes about them: 
1. `SMODS.D6_Joker` uses alot of the functions provided to `SMODS.Jokers` for triggering D6 Sides. If your die also uses them, make sure to call that function in `SMODS.D6_Joker` before or after to let D6 sides using those methods still work. This is especially important for `loc_vars`. 
2. The game injects several values into the D6 Joker config: 
   - Currently selected D6 Side: `card.ability.extra.selected_d6_face -> int`
   - Currently selected D6 Side from "Chaos" side: `card.ability.extra.chaos_selected_die -> key`
   - Check for if the D6 Joker just spawned: `card.ability.extra.d6_joker_spawned -> boolean`
   - Table with all the current D6 Joker sides: `card.ability.extra.local_d6_sides -> table`