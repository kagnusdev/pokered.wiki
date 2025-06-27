
## Credits
This tutorial is heavily inspired from [the pokecrystal tutorial](https://github.com/pret/pokecrystal/wiki/Allow-more-trainer-parties,-with-individual-DVs,-stat-experience,-nicknames,-variable-teams,-etc) and macros from [Pokémon Polished Crystal](https://github.com/Rangi42/polishedcrystal/).

## Contents

1. [Rewrite parties data as macros](#1-rewrite-parties-data-as-macros)
1. [Replace the terminator byte with a leading size byte](#2-replace-the-terminator-byte-with-a-leading-size-byte)
1. Replace the level byte with flags and include a level byte for every mon
1. Make the parties data able to be in different banks and move it to its own section
1. Include mon moves directly into party data and remove the old way of customizing moves
1. Add support for custom DVs per mon
1. Add support for custom stat exp per mon
1. Add support for mon nicknames
1. Bonus: add asserts to avoid mistakes when using the macros

## 1. Rewrite parties data as macros

First let's create a `constants/trainer_data_constants.asm` file:
```diff
+; legacy value that is not simple flags
+DEF TRAINERTYPE_MULTI_LEVELS EQU $FF
```
It's quite empty for now but we'll add more in the next steps.

Next, let's create a `data/trainers/macros.asm` file:
```diff
+DEF _tr_class = 0
+
+; Usage: def_trainer_class <CLASS_CONSTANT>
+; CLASS_CONSTANT is defined in trainer_constants.asm
+MACRO def_trainer_class
+	assert \1 == _tr_class, "Trainer class ID mismatch"
+	def _tr_class += 1
+	def _tr_party = 1
+ENDM
+
+; Usage: def_trainer <TRAINER_INDEX>, <PARTY_LEVEL>
+; TRAINER_INDEX is 1-based
+; PARTY_LEVEL is the level for the whole party, use TRAINERTYPE_MULTI_LEVELS to set mon levels individually
+MACRO def_trainer
+	; Reset trainer macro state.
+	def _tr_flags = 0
+	def _tr_mons = 0
+	def _tr_nick_lengths = 0
+	assert \1 == _tr_party, "Trainer party ID mismatch"
+	def _tr_lv = \2
+	def _tr_size = 0
+	def _tr_party += 1
+ENDM
+
+; Usage: tr_mon [LEVEL,] <SPECIES>
+; LEVEL determines the level of the mon, it is required if trainer level was set to TRAINERTYPE_MULTI_LEVELS.
+; SPECIES is the species.
+MACRO tr_mon
+	; First, reset all stale data from the previous Trainer's mons.
+	def p = _tr_mons
+
+	if _tr_lv == TRAINERTYPE_MULTI_LEVELS
+		assert _NARG == 2, "Trainer party requires a level for each mon"
+		; Then actually define the data. Level is required for multi.
+		def _tr_pk{d:p}_level = \1
+		SHIFT
+	else
+		; defining the value anyway for easier refactoring
+		def _tr_pk{d:p}_level = _tr_lv
+	endc
+
+	redef _tr_pk{d:p}_species EQUS "\1"
+	def _tr_mons += 1
+ENDM
+
+; Write out the party data from stored trainer buffer.
+MACRO end_trainer
+	; First, write the byte length of the party.
+	; Pokémon data
+	if _tr_lv == TRAINERTYPE_MULTI_LEVELS
+		def _tr_size += 2 ; level, species
+	else
+		def _tr_size += 1 ; species
+	endc
+
+	def _tr_size *= _tr_mons
+
+	; Trainer level
+	def _tr_size += 1
+
+	; Party size should never exceed 255, but just in case...
+	if _tr_size > 255
+		fail "Party size too large"
+	endc
+
+	; level or magic value for multi level
+	db _tr_lv
+
+	; Now for all the mon data.
+	for p, _tr_mons
+		if _tr_lv == TRAINERTYPE_MULTI_LEVELS
+			db _tr_pk{d:p}_level, _tr_pk{d:p}_species
+		else
+			db _tr_pk{d:p}_species
+		endc
+	endr
+
+	db 0 ; terminator
+ENDM
```
These macros are meant to be used like this in the end:
```asm
NewRivalData:
	def_trainer_class NEW_RIVAL
	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
	tr_mon 12, NIDORAN_F
		tr_nick "Nido"
		tr_moves GROWL, TACKLE, SCRATCH, DOUBLE_KICK
	tr_mon 10, JIGGLYPUFF
		tr_nick "Jiggly"
	tr_mon 10, CLEFAIRY
		tr_nick "Clefy"
	tr_mon 13, SQUIRTLE
		tr_nick "Blasty"
		tr_dvs $FF, $FF
	tr_mon 15, DITTO
		tr_nick "Ditty"
	end_trainer
```
Update your `data/trainers/parties.asm` to match [this one](https://github.com/kagnusdev/pokered/blob/8db8b61bbd9926d8a59b0766135b90f8d2afdc8e/data/trainers/parties.asm). You can either directly download the file or, if you already modified the parties before, [this ruby script](https://github.com/kagnusdev/misc_scripts/blob/master/pret_disassemblies/gen_1/transform_parties_data.rb) will help you generate your custom file.

If you want to use the script, you'll probably need to install ruby:
```bash
apt-get update && apt-get install ruby -y
```
To use it, first make sure it's executable:
```bash
chmod +x transform_parties_data.rb
```
Then you can run it to preview the changes:
```bash
transform_parties_data.rb path/to/parties.asm | less
```
If everything looks right to you, you can run it in rewrite mode:
```bash
transform_parties_data.rb --rewrite path/to/parties.asm
```

## 2. Replace the terminator byte with a leading size byte
Edit the `end_trainer` macro in `data/trainers/macros.asm`:
```diff
                fail "Party size too large"
        endc
 
+       ; replace terminator byte with size byte
+       db _tr_size ; new way to skip trainers
        ; level or magic value for multi level
        db _tr_lv
```
```diff
                       db _tr_pk{d:p}_species
                endc
        endr
-
-       db 0 ; terminator
 ENDM
```
Edit `engine/battle/read_trainer_party.asm` to handle the new format.

First part is the trainers skipping. Instead of looking for the terminator, we read the size and add it to hl until we find the right trainer. We're also renaming the label because there is no inner loop anymore:
```diff
 ; and hl points to the trainer class.
 ; Our next task is to iterate through the trainers,
 ; decrementing b each time, until we get to the right one.
-.outer
+.nextTrainer
        dec b
        jr z, .IterateTrainer
-.inner
        ld a, [hli]
-       and a
-       jr nz, .inner
-       jr .outer
+       add l
+       ld l, a
+       adc h
+       sub l
+       ld h, a
+       jr .nextTrainer
 
 ; if the first byte of trainer data is FF,
 ; - each pokemon has a specific level
```
Now, we edit the party reading code by loading the size in c and decreasing it every time we read a byte from the party:
```diff
 ; else the first byte is the level of every pokemon on the team
 .IterateTrainer
        ld a, [hli]
+       ld c, a
+       ld a, [hli]
+       dec c
        cp $FF ; is the trainer special?
        jr z, .SpecialTrainer ; if so, check for special moves
        ld [wCurEnemyLevel], a
 .LoopTrainerData
        ld a, [hli]
-       and a ; have we reached the end of the trainer data?
-       jr z, .FinishUp
        ld [wCurPartySpecies], a
        ld a, ENEMY_PARTY_DATA
        ld [wMonDataLocation], a
        push hl
        call AddPartyMon
        pop hl
+       dec c ; have we reached the end of the trainer data?
+       jr z, .FinishUp
        jr .LoopTrainerData
 .SpecialTrainer
 ; if this code is being run:
```
That was for the regular parties, now let's handle the special ones:
```diff
 ;      (as opposed to the whole team being of the same level)
 ; - if [wLoneAttackNo] != 0, one pokemon on the team has a special move
        ld a, [hli]
-       and a ; have we reached the end of the trainer data?
-       jr z, .AddLoneMove
+       dec c
        ld [wCurEnemyLevel], a
        ld a, [hli]
        ld [wCurPartySpecies], a
```
```diff
        push hl
        call AddPartyMon
        pop hl
-       jr .SpecialTrainer
+       dec c ; have we reached the end of the trainer data?
+       jr nz, .SpecialTrainer
 .AddLoneMove
 ; does the trainer have a single monster with a different move?
        ld a, [wLoneAttackNo] ; Brock is 01, Misty is 02, Erika is 04, etc
```