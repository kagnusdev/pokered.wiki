
## Credits
This tutorial is heavily inspired from [the pokecrystal tutorial](https://github.com/pret/pokecrystal/wiki/Allow-more-trainer-parties,-with-individual-DVs,-stat-experience,-nicknames,-variable-teams,-etc) and macros from [Pokémon Polished Crystal](https://github.com/Rangi42/polishedcrystal/).

## Contents

1. [Rewrite parties data as macros](#1-rewrite-parties-data-as-macros)
1. [Replace the terminator byte with a leading size byte](#2-replace-the-terminator-byte-with-a-leading-size-byte)
1. [Replace the level byte with flags and include a level byte for every mon](#3-replace-the-level-byte-with-flags-and-include-a-level-byte-for-every-mon)
1. [Make the parties data able to be in different banks and move it to its own section](#4-make-the-parties-data-able-to-be-in-different-banks-and-move-it-to-its-own-section)
1. [Include mon moves directly into party data and remove the old way of customizing moves](#5-include-mon-moves-directly-into-party-data-and-remove-the-old-way-of-customizing-moves)
1. [Add support for custom DVs per mon](#6-add-support-for-custom-dvs-per-mon)
1. [Add support for custom stat exp per mon](#7-add-support-for-custom-stat-exp-per-mon)
1. [Add support for mon nicknames](#8-add-support-for-mon-nicknames)
1. [Add asserts to avoid mistakes when using the macros](#9-add-asserts-to-avoid-mistakes-when-using-the-macros)
1. [Going further](#10-going-further)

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
		tr_moves SING, POUND
		tr_nick "Jiggly"
	tr_mon 10, CLEFAIRY
		tr_nick "Clefy"
		tr_moves POUND, GROWL, METRONOME
	tr_mon 13, SQUIRTLE
		tr_nick "Blasty"
		tr_dvs $FF, $FF
		tr_moves TACKLE, TAIL_WHIP, BUBBLE, WITHDRAW
		tr_stat_exp $400, 0, 0, 0, 0
	tr_mon 15, DITTO
		tr_moves TRANSFORM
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
 
+	; replace terminator byte with size byte
+	db _tr_size ; new way to skip trainers
 	; level or magic value for multi level
 	db _tr_lv
```
```diff
 			db _tr_pk{d:p}_species
 		endc
 	endr
-
-	db 0 ; terminator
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
-	and a
-	jr nz, .inner
-	jr .outer
+	add l
+	ld l, a
+	adc h
+	sub l
+	ld h, a
+	jr .nextTrainer
 
 ; if the first byte of trainer data is FF,
 ; - each pokemon has a specific level
```
Now, we edit the party reading code by loading the size in c and decreasing it every time we read a byte from the party and moving the condition to the end of the loop:
```diff
 ; else the first byte is the level of every pokemon on the team
 .IterateTrainer
 	ld a, [hli]
+	ld c, a
+	ld a, [hli]
+	dec c
 	cp $FF ; is the trainer special?
 	jr z, .SpecialTrainer ; if so, check for special moves
 	ld [wCurEnemyLevel], a
 .LoopTrainerData
 	ld a, [hli]
-	and a ; have we reached the end of the trainer data?
-	jr z, .FinishUp
 	ld [wCurPartySpecies], a
 	ld a, ENEMY_PARTY_DATA
 	ld [wMonDataLocation], a
 	push hl
 	call AddPartyMon
 	pop hl
+	dec c ; have we reached the end of the trainer data?
+	jr z, .FinishUp
 	jr .LoopTrainerData
 .SpecialTrainer
 ; if this code is being run:
```
That was for the regular parties, now let's handle the special ones:
```diff
 ;      (as opposed to the whole team being of the same level)
 ; - if [wLoneAttackNo] != 0, one pokemon on the team has a special move
 	ld a, [hli]
-	and a ; have we reached the end of the trainer data?
-	jr z, .AddLoneMove
+	dec c
 	ld [wCurEnemyLevel], a
 	ld a, [hli]
 	ld [wCurPartySpecies], a

```
Let's fall through at the end of the loop instead of jumping from the beginning:
```diff
 	push hl
 	call AddPartyMon
 	pop hl
-	jr .SpecialTrainer
+	dec c ; have we reached the end of the trainer data?
+	jr nz, .SpecialTrainer
 .AddLoneMove
 ; does the trainer have a single monster with a different move?
 	ld a, [wLoneAttackNo] ; Brock is 01, Misty is 02, Erika is 04, etc
```
Notice that in both case, we don't decrement c right after reading the species but after adding the mon to the enemy party. This is to use the decrement as a stop condition.

## 3. Replace the level byte with flags and include a level byte for every mon

Thanks to all the previous changes, we can now include 0s in party data, which is necessary since it's our flags' default value.

Let's update `data/trainers/macros.asm b/data/trainers/macros.asm`, make the level optional in def_trainer:
```diff
 	def _tr_party = 1
 ENDM
 
-; Usage: def_trainer <TRAINER_INDEX>, <PARTY_LEVEL>
+; Usage: def_trainer <TRAINER_INDEX>, [PARTY_LEVEL]
 ; TRAINER_INDEX is 1-based
-; PARTY_LEVEL is the level for the whole party, use TRAINERTYPE_MULTI_LEVELS to set mon levels individually
+; PARTY_LEVEL is the level for the whole party, defaults to TRAINERTYPE_MULTI_LEVELS to set mon levels individually
 MACRO def_trainer
 	; Reset trainer macro state.
 	def _tr_flags = 0
 	def _tr_mons = 0
 	def _tr_nick_lengths = 0
 	assert \1 == _tr_party, "Trainer party ID mismatch"
-	def _tr_lv = \2
+	if _NARG == 2
+		def _tr_lv = \2
+	else
+		def _tr_lv = TRAINERTYPE_MULTI_LEVELS
+	endc
 	def _tr_size = 0
 	def _tr_party += 1
 ENDM
```
Let's replace the level byte with a flags byte and always include the level before the species:
```diff
 MACRO end_trainer
 	; First, write the byte length of the party.
 	; Pokémon data
-	if _tr_lv == TRAINERTYPE_MULTI_LEVELS
-		def _tr_size += 2 ; level, species
-	else
-		def _tr_size += 1 ; species
-	endc
+	def _tr_size += 2 ; level, species
 
 	def _tr_size *= _tr_mons
 
-	; Trainer level
+	; Trainer flags
 	def _tr_size += 1
 
 	; Party size should never exceed 255, but just in case...
```
```diff
 	; replace terminator byte with size byte
 	db _tr_size ; new way to skip trainers
-	; level or magic value for multi level
-	db _tr_lv
+	; party flags
+	db _tr_flags
 
 	; Now for all the mon data.
 	for p, _tr_mons
-		if _tr_lv == TRAINERTYPE_MULTI_LEVELS
-			db _tr_pk{d:p}_level, _tr_pk{d:p}_species
-		else
-			db _tr_pk{d:p}_species
-		endc
+
+		db _tr_pk{d:p}_level, _tr_pk{d:p}_species
 	endr
 ENDM
```

Then let's move the constants inclusion to `includes.asm`:
```diff
 INCLUDE "constants/text_constants.asm"
 INCLUDE "constants/menu_constants.asm"
 
+INCLUDE "constants/trainer_data_constants.asm"
+
 IF DEF(_RED_VC)
 INCLUDE "vc/pokered.constants.asm"
 ENDC
```
`data/trainers/parties.asm`:
```diff
-INCLUDE "constants/trainer_data_constants.asm"
 INCLUDE "data/trainers/macros.asm"
 
 TrainerDataPointers:
```

Let's dedicate a space in `ram/wram.asm` to store the flags:
```diff
 wSerialEnemyDataBlock:: ; ds $1a8
 
-	ds 9
+	ds 8
 
+wEnemyPartyFlags:: db
 wEnemyPartyCount:: db
 wEnemyPartySpecies:: ds PARTY_LENGTH + 1
```

Now we can modify `engine/battle/read_trainer_party.asm` to handle to the new format.
Store the flags in WRAM, delete the .SpecialTrainer handling and make it replace .LoopTrainerData:
```diff
 	ld c, a
 	ld a, [hli]
 	dec c
-	cp $FF ; is the trainer special?
-	jr z, .SpecialTrainer ; if so, check for special moves
-	ld [wCurEnemyLevel], a
+	ld [wEnemyPartyFlags], a
 .LoopTrainerData
-	ld a, [hli]
-	ld [wCurPartySpecies], a
-	ld a, ENEMY_PARTY_DATA
-	ld [wMonDataLocation], a
-	push hl
-	call AddPartyMon
-	pop hl
-	dec c ; have we reached the end of the trainer data?
-	jr z, .FinishUp
-	jr .LoopTrainerData
-.SpecialTrainer
-; if this code is being run:
-; - each pokemon has a specific level
-;      (as opposed to the whole team being of the same level)
 ; - if [wLoneAttackNo] != 0, one pokemon on the team has a special move
 	ld a, [hli]
 	dec c
```
```diff
call AddPartyMon
 	pop hl
 	dec c ; have we reached the end of the trainer data?
-	jr nz, .SpecialTrainer
+	jr nz, .LoopTrainerData
 .AddLoneMove
 ; does the trainer have a single monster with a different move?
 	ld a, [wLoneAttackNo] ; Brock is 01, Misty is 02, Erika is 04, etc
```

We're now ready to add flags but regular trainer parties data grew a lot.

## 4. Make the parties data able to be in different banks and move it to its own section

We don't want to overflow the bank holding the parties data, which has $41a bytes free in vanilla, but only $f0 after applying the previous changes to vanilla. So let's move parties to their own section.

Let's create `data/trainers/parties_pointers.asm`:
```diff
+TrainerDataPointers:
+	table_width 3
+	dba YoungsterData
+	dba BugCatcherData
+	dba LassData
+	dba SailorData
+	dba JrTrainerMData
+	dba JrTrainerFData
+	dba PokemaniacData
+	dba SuperNerdData
+	dba HikerData
+	dba BikerData
+	dba BurglarData
+	dba EngineerData
+	dba UnusedJugglerData
+	dba FisherData
+	dba SwimmerData
+	dba CueBallData
+	dba GamblerData
+	dba BeautyData
+	dba PsychicData
+	dba RockerData
+	dba JugglerData
+	dba TamerData
+	dba BirdKeeperData
+	dba BlackbeltData
+	dba Rival1Data
+	dba ProfOakData
+	dba ChiefData
+	dba ScientistData
+	dba GiovanniData
+	dba RocketData
+	dba CooltrainerMData
+	dba CooltrainerFData
+	dba BrunoData
+	dba BrockData
+	dba MistyData
+	dba LtSurgeData
+	dba ErikaData
+	dba KogaData
+	dba BlaineData
+	dba SabrinaData
+	dba GentlemanData
+	dba Rival2Data
+	dba Rival3Data
+	dba LoreleiData
+	dba ChannelerData
+	dba AgathaData
+	dba LanceData
+	assert_table_length NUM_TRAINERS
```
Let's change `engine/battle/trainer_ai.asm` to include that new file
```diff
 INCLUDE "data/trainers/special_moves.asm"
 
-INCLUDE "data/trainers/parties.asm"
+INCLUDE "data/trainers/parties_pointers.asm"
 
 TrainerAI:
 	and a
```
Let's remove `TrainerDataPointers` from `data/trainers/parties.asm`:
```diff
INCLUDE "data/trainers/macros.asm"
 
-TrainerDataPointers:
-	table_width 2
-	dw YoungsterData
-	dw BugCatcherData
-	dw LassData
-	dw SailorData
-	dw JrTrainerMData
-	dw JrTrainerFData
-	dw PokemaniacData
-	dw SuperNerdData
-	dw HikerData
-	dw BikerData
-	dw BurglarData
-	dw EngineerData
-	dw UnusedJugglerData
-	dw FisherData
-	dw SwimmerData
-	dw CueBallData
-	dw GamblerData
-	dw BeautyData
-	dw PsychicData
-	dw RockerData
-	dw JugglerData
-	dw TamerData
-	dw BirdKeeperData
-	dw BlackbeltData
-	dw Rival1Data
-	dw ProfOakData
-	dw ChiefData
-	dw ScientistData
-	dw GiovanniData
-	dw RocketData
-	dw CooltrainerMData
-	dw CooltrainerFData
-	dw BrunoData
-	dw BrockData
-	dw MistyData
-	dw LtSurgeData
-	dw ErikaData
-	dw KogaData
-	dw BlaineData
-	dw SabrinaData
-	dw GentlemanData
-	dw Rival2Data
-	dw Rival3Data
-	dw LoreleiData
-	dw ChannelerData
-	dw AgathaData
-	dw LanceData
-	assert_table_length NUM_TRAINERS
-
```
Let's include the parties in `main.asm`
```diff
INCLUDE "engine/battle/move_effects/reflect_light_screen.asm"
 
 
+SECTION "Trainer Parties 1", ROMX
+
+INCLUDE "data/trainers/parties.asm"
+
+
 SECTION "Battle Core", ROMX
 
 INCLUDE "engine/battle/core.asm"
```

Now let's steal a routine from gen2 and adapt it to gen1. Add it to `home/copy.asm`:
```diff
	or b
 	jr nz, CopyData
 	ret
+
+; retrieve a single byte from a:hl, and return it in a.
+GetFarByte::
+	; bankswitch to new bank
+	call BankswitchHome
+
+	; get byte from new bank
+	ld a, [hl]
+	ldh [hFarByte], a
+
+	; bankswitch to previous bank
+	call BankswitchBack
+
+	; return retrieved value in a
+	ldh a, [hFarByte]
+	ret
```
Let's define a place to store that hFarByte in `ram/hram.asm`:
```diff
 	ds 1
 ENDU
 
-	ds 4
+	ds 3
+
+hFarByte:: db
 
 hWhoseTurn:: db ; 0 on player's turn, 1 on enemy's turn
 ```

 We need to store the bank that holds the party data in `ram/wram.asm`:
 ```diff
  wSerialEnemyDataBlock:: ; ds $1a8
 
-	ds 8
+	ds 7
 
+wEnemyPartyBank:: db
 wEnemyPartyFlags:: db
 wEnemyPartyCount:: db
```
Now, we can change `engine/battle/read_trainer_party.asm`.
First let's create a helper routine:
```diff
+GetNextTrainerDataByte:
+	ld a, [wEnemyPartyBank]
+	call GetFarByte
+	inc hl
+	ret
+
 ReadTrainer:
 
 ; don't change any moves in a link battle
```
Then handle the new entry size for `TrainerDataPointers`:
```diff
; get the pointer to trainer data for this class
 	ld a, [wCurOpponent]
 	sub OPP_ID_OFFSET + 1 ; convert value from pokemon to trainer
+	ld c, a
 	add a
+	add c
 	ld hl, TrainerDataPointers
 	ld c, a
 	ld b, 0
 	add hl, bc ; hl points to trainer class
 	ld a, [hli]
+	ld [wEnemyPartyBank], a
+	ld a, [hli]
 	ld h, [hl]
 	ld l, a
 	ld a, [wTrainerNo]
```
Then use our helper to fetch the party data:
```diff
.nextTrainer
 	dec b
 	jr z, .IterateTrainer
-	ld a, [hli]
+	call GetNextTrainerDataByte
 	add l
 	ld l, a
 	adc h
```
```diff
 .IterateTrainer
-	ld a, [hli]
+	call GetNextTrainerDataByte
 	ld c, a
-	ld a, [hli]
+	call GetNextTrainerDataByte
 	dec c
 	ld [wEnemyPartyFlags], a
 .LoopTrainerData
; - if [wLoneAttackNo] != 0, one pokemon on the team has a special move
-	ld a, [hli]
+	call GetNextTrainerDataByte
 	dec c
 	ld [wCurEnemyLevel], a
-	ld a, [hli]
+	call GetNextTrainerDataByte
 	ld [wCurPartySpecies], a
 	ld a, ENEMY_PARTY_DATA
 	ld [wMonDataLocation], a
```
Now we're finally ready to add flags to our parties.

## 5. Include mon moves directly into party data and remove the old way of customizing moves

Let's start with the flag for moves.

Let's add it to `constants/trainer_data_constants.asm`:
```diff
+; Trainer party types (see engine/battle/read_trainer_party.asm)
+	const_def
+	shift_const TRAINERTYPE_MOVES     ; bit 0
 ; legacy value that is not simple flags
 DEF TRAINERTYPE_MULTI_LEVELS EQU $FF
```
Let's modify the macros:
```diff
 	; First, reset all stale data from the previous Trainer's mons.
 	def p = _tr_mons
 
+	for i, 1, NUM_MOVES + 1
+		def _tr_pk{d:p}_move{d:i} = NO_MOVE
+	endr
+
 	if _tr_lv == TRAINERTYPE_MULTI_LEVELS
 		assert _NARG == 2, "Trainer party requires a level for each mon"
 		; Then actually define the data. Level is required for multi.
```
```diff
 	def _tr_mons += 1
 ENDM
 
+; Usage: tr_moves <MOVE1>, [MOVE2], [MOVE3], [MOVE4]
+; MOVE* defines a mon's moves. You can specify between 1-4 moves.
+MACRO tr_moves
+	def _tr_flags |= TRAINERTYPE_MOVES
+	if _NARG > NUM_MOVES
+		fail "A mon may only have {d:NUM_MOVES} moves."
+	endc
+	for i, 1, _NARG + 1
+		def _tr_pk{d:p}_move{d:i} = \<i>
+	endr
+ENDM
+
 ; Write out the party data from stored trainer buffer.
 MACRO end_trainer
 	; First, write the byte length of the party.
 	; Pokémon data
 	def _tr_size += 2 ; level, species
 
+	if _tr_flags & TRAINERTYPE_MOVES
+		def _tr_size += NUM_MOVES
+	endc
+
 	def _tr_size *= _tr_mons
 
 	; Trainer flags
```
```diff
	; Now for all the mon data.
	for p, _tr_mons
+		; We can't have implicit moves, for now.
+		if (_tr_flags & TRAINERTYPE_MOVES) && _tr_pk{d:p}_move1 == NO_MOVE
+			fail "Unspecified move list for _tr_pk{d:p}_species"
+		endc
 
 		db _tr_pk{d:p}_level, _tr_pk{d:p}_species
+
+		if _tr_flags & TRAINERTYPE_MOVES
+			for i, 1, NUM_MOVES + 1
+				db _tr_pk{d:p}_move{d:i}
+			endr
+		endc
 	endr
 ENDM
```
Edit the trainer parties to include custom moves on gym leaders, elite 4 and champion:
```diff
; Viridian Gym
 	def_trainer 3, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 45, RHYHORN
+		tr_moves STOMP, TAIL_WHIP, FURY_ATTACK, HORN_DRILL
 	tr_mon 42, DUGTRIO
+		tr_moves GROWL, DIG, SAND_ATTACK, SLASH
 	tr_mon 44, NIDOQUEEN
+		tr_moves SCRATCH, TAIL_WHIP, BODY_SLAM, POISON_STING
 	tr_mon 45, NIDOKING
+		tr_moves TACKLE, HORN_ATTACK, POISON_STING, THRASH
 	tr_mon 50, RHYDON
+		tr_moves STOMP, TAIL_WHIP, FISSURE, HORN_DRILL
 	end_trainer
```
```diff
 	def_trainer_class BRUNO
 	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 53, ONIX
+		tr_moves ROCK_THROW, RAGE, SLAM, HARDEN
 	tr_mon 55, HITMONCHAN
+		tr_moves ICE_PUNCH, THUNDERPUNCH, MEGA_PUNCH, COUNTER
 	tr_mon 55, HITMONLEE
+		tr_moves JUMP_KICK, FOCUS_ENERGY, HI_JUMP_KICK, MEGA_KICK
 	tr_mon 56, ONIX
+		tr_moves ROCK_THROW, RAGE, SLAM, HARDEN
 	tr_mon 58, MACHAMP
+		tr_moves LEER, FOCUS_ENERGY, FISSURE, SUBMISSION
 	end_trainer


 BrockData:
 	def_trainer_class BROCK
 	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 12, GEODUDE
+		tr_moves TACKLE, DEFENSE_CURL
 	tr_mon 14, ONIX
+		tr_moves TACKLE, SCREECH, BIDE
 	end_trainer

 MistyData:
 	def_trainer_class MISTY
 	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 18, STARYU
+		tr_moves TACKLE, WATER_GUN
 	tr_mon 21, STARMIE
+		tr_moves TACKLE, WATER_GUN, BUBBLEBEAM
 	end_trainer


 LtSurgeData:
 	def_trainer_class LT_SURGE
 	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 21, VOLTORB
+		tr_moves TACKLE, SCREECH, SONICBOOM
 	tr_mon 18, PIKACHU
+		tr_moves THUNDERSHOCK, GROWL, THUNDER_WAVE, QUICK_ATTACK
 	tr_mon 24, RAICHU
+		tr_moves THUNDERSHOCK, GROWL, THUNDERBOLT
 	end_trainer
 
 
 ErikaData:
 	def_trainer_class ERIKA
 	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 29, VICTREEBEL
+		tr_moves RAZOR_LEAF, WRAP, POISONPOWDER, SLEEP_POWDER
 	tr_mon 24, TANGELA
+		tr_moves CONSTRICT, BIND
 	tr_mon 29, VILEPLUME
+		tr_moves PETAL_DANCE, POISONPOWDER, MEGA_DRAIN, SLEEP_POWDER
 	end_trainer
 
 
 KogaData:
 	def_trainer_class KOGA
 	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 37, KOFFING
+		tr_moves TACKLE, SMOG, SLUDGE, SMOKESCREEN
 	tr_mon 39, MUK
+		tr_moves DISABLE, POISON_GAS, MINIMIZE, SLUDGE
 	tr_mon 37, KOFFING
+		tr_moves TACKLE, SMOG, SLUDGE, SMOKESCREEN
 	tr_mon 43, WEEZING
+		tr_moves SMOG, SLUDGE, TOXIC, SELFDESTRUCT
 	end_trainer
 
 
 BlaineData:
 	def_trainer_class BLAINE
 	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 42, GROWLITHE
+		tr_moves EMBER, LEER, TAKE_DOWN, AGILITY
 	tr_mon 40, PONYTA
+		tr_moves TAIL_WHIP, STOMP, GROWL, FIRE_SPIN
 	tr_mon 42, RAPIDASH
+		tr_moves TAIL_WHIP, STOMP, GROWL, FIRE_SPIN
 	tr_mon 47, ARCANINE
+		tr_moves ROAR, EMBER, FIRE_BLAST, TAKE_DOWN
 	end_trainer
 
 
 SabrinaData:
 	def_trainer_class SABRINA
 	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 38, KADABRA
+		tr_moves DISABLE, PSYBEAM, RECOVER, PSYCHIC_M
 	tr_mon 37, MR_MIME
+		tr_moves CONFUSION, BARRIER, LIGHT_SCREEN, DOUBLESLAP
 	tr_mon 38, VENOMOTH
+		tr_moves POISONPOWDER, LEECH_LIFE, STUN_SPORE, PSYBEAM
 	tr_mon 43, ALAKAZAM
+		tr_moves PSYBEAM, RECOVER, PSYWAVE, REFLECT
 	end_trainer
```
```diff
 Rival3Data:
 	def_trainer_class RIVAL3
 	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 61, PIDGEOT
+		tr_moves WHIRLWIND, WING_ATTACK, SKY_ATTACK, MIRROR_MOVE
 	tr_mon 59, ALAKAZAM
+		tr_moves PSYBEAM, RECOVER, PSYCHIC_M, REFLECT
 	tr_mon 61, RHYDON
+		tr_moves TAIL_WHIP, FURY_ATTACK, HORN_DRILL, LEER
 	tr_mon 61, ARCANINE
+		tr_moves ROAR, EMBER, LEER, TAKE_DOWN
 	tr_mon 63, EXEGGUTOR
+		tr_moves BARRAGE, HYPNOSIS, STOMP
 	tr_mon 65, BLASTOISE
+		tr_moves BITE, WITHDRAW, BLIZZARD, HYDRO_PUMP
 	end_trainer
 
 	def_trainer 2, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 61, PIDGEOT
+		tr_moves WHIRLWIND, WING_ATTACK, SKY_ATTACK, MIRROR_MOVE
 	tr_mon 59, ALAKAZAM
+		tr_moves PSYBEAM, RECOVER, PSYCHIC_M, REFLECT
 	tr_mon 61, RHYDON
+		tr_moves TAIL_WHIP, FURY_ATTACK, HORN_DRILL, LEER
 	tr_mon 61, GYARADOS
+		tr_moves DRAGON_RAGE, LEER, HYDRO_PUMP, HYPER_BEAM
 	tr_mon 63, ARCANINE
+		tr_moves ROAR, EMBER, LEER, TAKE_DOWN
 	tr_mon 65, VENUSAUR
+		tr_moves RAZOR_LEAF, GROWTH, MEGA_DRAIN, SOLARBEAM
 	end_trainer
 
 	def_trainer 3, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 61, PIDGEOT
+		tr_moves WHIRLWIND, WING_ATTACK, SKY_ATTACK, MIRROR_MOVE
 	tr_mon 59, ALAKAZAM
+		tr_moves PSYBEAM, RECOVER, PSYCHIC_M, REFLECT
 	tr_mon 61, RHYDON
+		tr_moves TAIL_WHIP, FURY_ATTACK, HORN_DRILL, LEER
 	tr_mon 61, EXEGGUTOR
+		tr_moves BARRAGE, HYPNOSIS, STOMP
 	tr_mon 63, GYARADOS
+		tr_moves DRAGON_RAGE, LEER, HYDRO_PUMP, HYPER_BEAM
 	tr_mon 65, CHARIZARD
+		tr_moves RAGE, SLASH, FIRE_BLAST, FIRE_SPIN
 	end_trainer
 
 
 LoreleiData:
 	def_trainer_class LORELEI
 	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 54, DEWGONG
+		tr_moves GROWL, AURORA_BEAM, REST, TAKE_DOWN
 	tr_mon 53, CLOYSTER
+		tr_moves SUPERSONIC, CLAMP, AURORA_BEAM, SPIKE_CANNON
 	tr_mon 54, SLOWBRO
+		tr_moves GROWL, WATER_GUN, WITHDRAW, AMNESIA
 	jr z, .LoopTrainerData
 
 	tr_mon 56, JYNX
+		tr_moves DOUBLESLAP, ICE_PUNCH, BODY_SLAM, THRASH
 	tr_mon 56, LAPRAS
+		tr_moves BODY_SLAM, CONFUSE_RAY, BLIZZARD, HYDRO_PUMP
 	end_trainer
 ```
 ```diff
 AgathaData:
 	def_trainer_class AGATHA
 	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 56, GENGAR
+		tr_moves CONFUSE_RAY, NIGHT_SHADE, HYPNOSIS, DREAM_EATER
 	tr_mon 56, GOLBAT
+		tr_moves SUPERSONIC, CONFUSE_RAY, WING_ATTACK, HAZE
 	tr_mon 55, HAUNTER
+		tr_moves CONFUSE_RAY, NIGHT_SHADE, HYPNOSIS, DREAM_EATER
 	jr z, .LoopTrainerData
 
 	tr_mon 58, ARBOK
+		tr_moves BITE, GLARE, SCREECH, ACID
 	tr_mon 60, GENGAR
+		tr_moves CONFUSE_RAY, NIGHT_SHADE, TOXIC, DREAM_EATER
 	end_trainer
 
 
 LanceData:
 	def_trainer_class LANCE
 	def_trainer 1, TRAINERTYPE_MULTI_LEVELS
 	tr_mon 58, GYARADOS
+		tr_moves DRAGON_RAGE, LEER, HYDRO_PUMP, HYPER_BEAM
 	tr_mon 56, DRAGONAIR
+		tr_moves AGILITY, SLAM, DRAGON_RAGE, HYPER_BEAM
 	tr_mon 56, DRAGONAIR
+		tr_moves AGILITY, SLAM, DRAGON_RAGE, HYPER_BEAM
 	tr_mon 60, AERODACTYL
+		tr_moves SUPERSONIC, BITE, TAKE_DOWN, HYPER_BEAM
 	tr_mon 62, DRAGONITE
+		tr_moves AGILITY, SLAM, BARRIER, HYPER_BEAM
 	end_trainer
```
Now, it's time to edit `engine/battle/read_trainer_party.asm` to load those moves.  
Decrementing c on every read would become too painful so let's use another way to check the end of data:
```diff
 	call GetNextTrainerDataByte
 	dec c
 	ld [wEnemyPartyFlags], a
+	; c is remaining trainer data size
+	; so trainer data ends at hl + c
+	; set c to l + c to stop reading when l == c
+	ld a, l
+	add c
+	ld c, a
+	push bc
 .LoopTrainerData
-; - if [wLoneAttackNo] != 0, one pokemon on the team has a special move
+	pop bc
+	ld a, l
+	sub c ; have we reached the end of the trainer data?
+	jr z, .FinishUp
+	push bc
+
 	call GetNextTrainerDataByte
-	dec c
 	ld [wCurEnemyLevel], a
 	call GetNextTrainerDataByte
 	ld [wCurPartySpecies], a
```
As a bonus it allows us to use bc in the loop body.

Let's also remove the old code that handled custom moves in vanilla:
```diff
 	push hl
 	call AddPartyMon
 	pop hl
-	dec c ; have we reached the end of the trainer data?
-	jr nz, .LoopTrainerData
-.AddLoneMove
-; does the trainer have a single monster with a different move?
-	ld a, [wLoneAttackNo] ; Brock is 01, Misty is 02, Erika is 04, etc
-	and a
-	jr z, .AddTeamMove
-	dec a
-	add a
-	ld c, a
-	ld b, 0
-	ld hl, LoneMoves
-	add hl, bc
-	ld a, [hli]
-	ld d, [hl]
-	ld hl, wEnemyMon1Moves + 2
-	ld bc, wEnemyMon2 - wEnemyMon1
-	call AddNTimes
-	ld [hl], d
-	jr .FinishUp
-.AddTeamMove
-; check if our trainer's team has special moves
 
-; get trainer class number
-	ld a, [wCurOpponent]
-	sub OPP_ID_OFFSET
-	ld b, a
-	ld hl, TeamMoves
+; tr_moves loading
+; flag check
+	ld a, [wEnemyPartyFlags]
+	and TRAINERTYPE_MOVES
+	jr z, .noMoves
 
-; iterate through entries in TeamMoves, checking each for our trainer class
-.IterateTeamMoves
-	ld a, [hli]
-	cp b
-	jr z, .GiveTeamMoves ; is there a match?
-	inc hl ; if not, go to the next entry
-	inc a
-	jr nz, .IterateTeamMoves
+; actual loading
+	ld a, [wEnemyPartyCount]
+	dec a ; last mon in team
 
-; no matches found. is this trainer champion rival?
-	ld a, b
-	cp RIVAL3
-	jr z, .ChampionRival
-	jr .FinishUp ; nope
-.GiveTeamMoves
-	ld a, [hl]
-	ld [wEnemyMon5Moves + 2], a
-	jr .FinishUp
-.ChampionRival ; give moves to his team
+	push hl
+	ld hl, wEnemyMon1Moves
+	ld bc, wEnemyMon2 - wEnemyMon1
+	call AddNTimes
+	ld d, h
+	ld e, l
+	pop hl
 
-; pidgeot
-	ld a, SKY_ATTACK
-	ld [wEnemyMon1Moves + 2], a
+	ld b, NUM_MOVES
+.copyMoves
+	call GetNextTrainerDataByte
+	ld [de], a
+	inc de
+	dec b
+	jr nz, .copyMoves
 
-; starter
-	ld a, [wRivalStarter]
-	cp STARTER3
-	ld b, MEGA_DRAIN
-	jr z, .GiveStarterMove
-	cp STARTER1
-	ld b, FIRE_BLAST
-	jr z, .GiveStarterMove
-	ld b, BLIZZARD ; must be squirtle
-.GiveStarterMove
-	ld a, b
-	ld [wEnemyMon6Moves + 2], a
+.noMoves
+	jr .LoopTrainerData
 .FinishUp
 ; clear wAmountMoneyWon addresses
 	xor a
```

We can now remove the unused data from `engine/battle/trainer_ai.asm`:
```diff
 INCLUDE "engine/battle/read_trainer_party.asm"
 
-INCLUDE "data/trainers/special_moves.asm"
-
 INCLUDE "data/trainers/parties_pointers.asm"
 
 TrainerAI:
```
And now remove `data/trainers/special_moves.asm` that became useless.

## 6. Add support for custom DVs per mon

Trainers all had DVs of 9 in attack and 8 for the rest in gen1, let's change that. Please note that it's not in the scope of that tutorial to support trainer class specific DVs.

Let's start by adding a flag:
```diff
 ; Trainer party types (see engine/battle/read_trainer_party.asm)
 	const_def
 	shift_const TRAINERTYPE_MOVES     ; bit 0
+	shift_const TRAINERTYPE_DVS       ; bit 1
 ; legacy value that is not simple flags
 DEF TRAINERTYPE_MULTI_LEVELS EQU $FF
```
Then let's edit macros.

Add default DVs value:
```diff
 	for i, 1, NUM_MOVES + 1
 		def _tr_pk{d:p}_move{d:i} = NO_MOVE
 	endr
+	redef _tr_pk{d:p}_dvs EQUS "ATKDEFDV_TRAINER, SPDSPCDV_TRAINER"
 
 	if _tr_lv == TRAINERTYPE_MULTI_LEVELS
 		assert _NARG == 2, "Trainer party requires a level for each mon"
```
Add a macro to define DVs:
```diff
 ENDM
 
+; Usage: tr_dvs <ATK_DEF>, <SPD_SPC>
+MACRO tr_dvs
+	if _NARG != 2
+		fail "A mon needs 2 bytes of DVs"
+	endc
+	def _tr_flags |= TRAINERTYPE_DVS
+	; check if a constant was used
+	if STRFIND("\#", "_") != -1
+		redef _tr_pk{d:p}_dvs EQUS "{\#}"
+	else
+		redef _tr_pk{d:p}_dvs EQUS "\#"
+	endc
+ENDM
+
```
Include DVs in size
```diff
 		def _tr_size += NUM_MOVES
 	endc
 
+	if _tr_flags & TRAINERTYPE_DVS
+		def _tr_size += 2
+	endc
+
 	def _tr_size *= _tr_mons
```
Write them in party
```diff
 		endc
+
+		if _tr_flags & TRAINERTYPE_DVS
+			db _tr_pk{d:p}_dvs
+		endc
 	endr
 ENDM
```

Now let's read the data in `engine/battle/read_trainer_party.asm`:
```diff
 	pop bc
 	ld a, l
 	sub c ; have we reached the end of the trainer data?
-	jr z, .FinishUp
+	jp z, .FinishUp
 	push bc
 
 	call GetNextTrainerDataByte
```
```diff
 	jr nz, .copyMoves
 
 .noMoves
-	jr .LoopTrainerData
+
+; tr_dvs loading
+; flag check
+	ld a, [wEnemyPartyFlags]
+	and TRAINERTYPE_DVS
+	jr z, .noDVs
+
+; actual loading
+	ld a, [wEnemyPartyCount]
+	dec a ; last mon in team
+
+	push hl
+	ld hl, wEnemyMon1DVs
+	ld bc, wEnemyMon2 - wEnemyMon1
+	call AddNTimes
+	ld d, h
+	ld e, l
+	pop hl
+
+	call GetNextTrainerDataByte
+	ld [de], a
+	inc de
+	call GetNextTrainerDataByte
+	ld [de], a
+
+.noDVs
+
+	ld a, [wEnemyPartyFlags]
+	and TRAINERTYPE_DVS ; | TRAINERTYPE_STAT_EXP
+	jr z, .LoopTrainerData
+
+	push hl
+
+	ld a, [wEnemyPartyCount]
+	dec a ; last mon in team
+	ld hl, wEnemyMon1MaxHP
+	ld bc, wEnemyMon2 - wEnemyMon1
+	call AddNTimes
+	ld d, h
+	ld e, l
+
+	ld a, [wEnemyPartyCount]
+	dec a ; last mon in team
+	ld hl, wEnemyMon1HPExp - 1
+	call AddNTimes
+
+	ld b, TRUE
+	push de
+	call CalcStats
+
+	ld a, [wEnemyPartyCount]
+	dec a ; last mon in team
+	ld hl, wEnemyMon1HP
+	ld bc, wEnemyMon2 - wEnemyMon1
+	call AddNTimes
+	ld d, h
+	ld e, l
+	pop hl
+
+; copy max HP into HP
+	ld a, [hli]
+	ld [de], a
+	inc de
+	ld a, [hl]
+	ld [de], a
+
+	pop hl
+
+	jp .LoopTrainerData
 .FinishUp
 ; clear wAmountMoneyWon addresses
 	xor a
```

Finally let's modify `engine/battle/core.asm`:
```diff
 	jr nz, .storeDVs
 	ld a, [wIsInBattle]
 	cp $2 ; is it a trainer battle?
-; fixed DVs for trainer mon
-	ld a, ATKDEFDV_TRAINER
-	ld b, SPDSPCDV_TRAINER
-	jr z, .storeDVs
+	jr nz, .randomDVs
+; load DVs from party data instead of using fixed ATKDEFDV_TRAINER and SPDSPCDV_TRAINER DVs
+	ld hl, wEnemyMon1DVs
+	ld a, [wWhichPokemon]
+	ld bc, wEnemyMon2 - wEnemyMon1
+	call AddNTimes
+	ld a, [hli]
+	ld b, [hl]
+	jr .storeDVs
+.randomDVs
 ; random DVs for wild mon
 	call BattleRandom
 	ld b, a
```

## 7. Add support for custom stat exp per mon

Now that we can customize DVs, the next step is to support stat exp.

As usual, let's add a new flag:
```diff
 ; Trainer party types (see engine/battle/read_trainer_party.asm)
 	const_def
 	shift_const TRAINERTYPE_MOVES     ; bit 0
 	shift_const TRAINERTYPE_DVS       ; bit 1
+	shift_const TRAINERTYPE_STAT_EXP  ; bit 2
 ; legacy value that is not simple flags
 DEF TRAINERTYPE_MULTI_LEVELS EQU $FF
```
Now, let's add support for it in macros.

First a default value:
```diff
 		def _tr_pk{d:p}_move{d:i} = NO_MOVE
 	endr
 	redef _tr_pk{d:p}_dvs EQUS "ATKDEFDV_TRAINER, SPDSPCDV_TRAINER"
+	redef _tr_pk{d:p}_stat_exp EQUS "0, 0, 0, 0, 0"
 
 	if _tr_lv == TRAINERTYPE_MULTI_LEVELS
 		assert _NARG == 2, "Trainer party requires a level for each mon"
```
Next a new macro:
```diff
	def _tr_pk{d:p}_dvs_explicit = TRUE
 ENDM
 
+; Usage: tr_stat_exp <HP>, <ATK>, <DEF>, <SPD>, <SPC>
+MACRO tr_stat_exp
+	if _NARG != NUM_STATS
+		fail "A mon needs {d:NUM_STATS} words of stat exp"
+	endc
+	def _tr_flags |= TRAINERTYPE_STAT_EXP
+	; check if a constant was used
+	if STRFIND("\#", "_") != -1
+		redef _tr_pk{d:p}_stat_exp EQUS "{\#}"
+	else
+		redef _tr_pk{d:p}_stat_exp EQUS "\#"
+	endc
+	def _tr_pk{d:p}_stat_exp_explicit = TRUE
+ENDM
+
 ; Write out the party data from stored trainer buffer.
 MACRO end_trainer
 	; First, write the byte length of the party.
```
Let's include it in size:
```diff
 		def _tr_size += 2
 	endc
 
+	if _tr_flags & TRAINERTYPE_STAT_EXP
+		def _tr_size += NUM_STATS * 2
+	endc
+
 	def _tr_size *= _tr_mons
 
 	; Trainer flags
```
Let's include it in data as well:
```diff
 		if _tr_flags & TRAINERTYPE_DVS
 			db _tr_pk{d:p}_dvs
 		endc
+
+		if _tr_flags & TRAINERTYPE_STAT_EXP
+			dw _tr_pk{d:p}_stat_exp
+		endc
 	endr
 ENDM
```

Now, we need to read that data, let's go in `engine/battle/read_trainer_party.asm` for that.
Let's add reading code and recalculate stats when the flag is set:
```diff
 .noDVs
 
+; tr_stat_exp loading
+; flag check
+	ld a, [wEnemyPartyFlags]
+	and TRAINERTYPE_STAT_EXP
+	jr z, .noStatExp
+
+; actual loading
+	ld a, [wEnemyPartyCount]
+	dec a ; last mon in team
+
+	push hl
+	ld hl, wEnemyMon1HPExp
+	ld bc, wEnemyMon2 - wEnemyMon1
+	call AddNTimes
+	ld d, h
+	ld e, l
+	pop hl
+
+	ld b, NUM_STATS * 2
+.copyStatExp
+	call GetNextTrainerDataByte
+	ld [de], a
+	inc de
+	dec b
+	jr nz, .copyStatExp
+
+.noStatExp
+
 	ld a, [wEnemyPartyFlags]
-	and TRAINERTYPE_DVS ; | TRAINERTYPE_STAT_EXP
-	jr z, .LoopTrainerData
+	and TRAINERTYPE_DVS | TRAINERTYPE_STAT_EXP
+	jp z, .LoopTrainerData
 
 	push hl
 
```

Now, we need to load them when a mon is sent. Let's edit `engine/battle/core.asm`:
```diff
 	ld a, [wCurEnemyLevel]
 	ld [de], a
 	inc de
-	ld b, $0
+	ld a, [wIsInBattle]
+	dec a
+	ld b, a ; loads 0 for wild mons, gets discarded otherwise
+	jr z, .wildMonCalcStats
+	ld hl, wEnemyMon1MaxHP
+	ld a, [wWhichPokemon]
+	ld bc, wEnemyMon2 - wEnemyMon1
+	call AddNTimes
+	ld b, wEnemyMonSpecial - wEnemyMonMaxHP + 2
+.copyEnemyMonStats
+	ld a, [hli]
+	ld [de], a
+	inc de
+	dec b
+	jr z, .copyHPAndStatusFromPartyData
+	jr .copyEnemyMonStats
+.wildMonCalcStats
 	ld hl, wEnemyMonHP
 	push hl
 	call CalcStats
 	pop hl
-	ld a, [wIsInBattle]
-	cp $2 ; is it a trainer battle?
-	jr z, .copyHPAndStatusFromPartyData
 	ld a, [wEnemyBattleStatus3]
 	bit TRANSFORMED, a ; is enemy mon transformed?
 	jr nz, .copyTypes ; if transformed, jump
```
## 8. Add support for mon nicknames

Now it's time to add the last flag:
```diff
 ; Trainer party types (see engine/battle/read_trainer_party.asm)
 	const_def
 	shift_const TRAINERTYPE_MOVES     ; bit 0
 	shift_const TRAINERTYPE_DVS       ; bit 1
 	shift_const TRAINERTYPE_STAT_EXP  ; bit 2
+	shift_const TRAINERTYPE_NICKNAMES ; bit 3
 ; legacy value that is not simple flags
 DEF TRAINERTYPE_MULTI_LEVELS EQU $FF
```
Add it to macros.
Default value:
```diff
 	endr
 	redef _tr_pk{d:p}_dvs EQUS "ATKDEFDV_TRAINER, SPDSPCDV_TRAINER"
 	redef _tr_pk{d:p}_stat_exp EQUS "0, 0, 0, 0, 0"
+	redef _tr_pk{d:p}_nickname EQUS ""
 
 	if _tr_lv == TRAINERTYPE_MULTI_LEVELS
 		assert _NARG == 2, "Trainer party requires a level for each mon"
```
New macro:
```diff
 	def _tr_pk{d:p}_stat_exp_explicit = TRUE
 ENDM
 
+; Usage: tr_nick NICKNAME
+; Adds a nickname to current mon
+; NICKNAME is formatted as "TEXT". Terminator ("@") is implicit.
+MACRO tr_nick
+	def _tr_flags |= TRAINERTYPE_NICKNAMES
+	redef _tr_pk{d:p}_nickname EQUS \1
+	def _tr_nick_lengths += CHARLEN(\1)
+ENDM
+
 ; Write out the party data from stored trainer buffer.
 MACRO end_trainer
 	; First, write the byte length of the party.
```
Include it in size:
```diff
 		def _tr_size += NUM_STATS * 2
 	endc
 
+	if _tr_flags & TRAINERTYPE_NICKNAMES
+		def _tr_size += 1 ; terminator bytes
+	endc
+
 	def _tr_size *= _tr_mons
 
+	def _tr_size += _tr_nick_lengths
+
 	; Trainer flags
 	def _tr_size += 1
 
```
Include it in data:
```diff
 		if _tr_flags & TRAINERTYPE_STAT_EXP
 			dw _tr_pk{d:p}_stat_exp
 		endc
+
+		if _tr_flags & TRAINERTYPE_NICKNAMES
+			db "{_tr_pk{d:p}_nickname}@"
+		endc
 	endr
 ENDM
```
Now, let's add code to read it in `engine/battle/read_trainer_party.asm`:
```diff
 .noStatExp
 
+; tr_nick loading
+; flag check
+	ld a, [wEnemyPartyFlags]
+	and TRAINERTYPE_NICKNAMES
+	jr z, .noNicks
+
+; actual loading
+	ld a, [wEnemyPartyCount]
+	dec a ; last mon in team
+
+	push hl
+	ld hl, wEnemyMonNicks
+	ld bc, wEnemyMon2Nick - wEnemyMon1Nick
+	call AddNTimes
+	ld d, h
+	ld e, l
+	pop hl
+
+.nickCopyLoop
+	call GetNextTrainerDataByte
+	ld [de], a
+	inc de
+	cp "@"
+	jr nz, .nickCopyLoop
+
+.noNicks
+
 	ld a, [wEnemyPartyFlags]
 	and TRAINERTYPE_DVS | TRAINERTYPE_STAT_EXP
 	jp z, .LoopTrainerData
```
Now we need to read it when sending the mon in battle. To do so, we'll edit LoadEnemyMonData in `engine/battle/core.asm`:
```diff
 	inc de
 	ld a, [hl]     ; base exp
 	ld [de], a
+; load nick from party data during trainer battle
+	ld a, [wIsInBattle]
+	dec a
+	jr z, .useSpeciesName
+	ld a, [wEnemyPartyFlags]
+	and TRAINERTYPE_NICKNAMES
+	jr z, .useSpeciesName
+	ld a, [wWhichPokemon]
+	ld hl, wEnemyMon1Nick
+	ld bc, wEnemyMon2Nick - wEnemyMon1Nick
+	call AddNTimes
+	ld a, [hl]
+	cp "@" ; use species name when mon has no nickname
+	jr nz, .readyToLoadName
+.useSpeciesName
 	ld a, [wEnemyMonSpecies2]
 	ld [wNamedObjectIndex], a
 	call GetMonName
 	ld hl, wNameBuffer
+.readyToLoadName
 	ld de, wEnemyMonNick
 	ld bc, NAME_LENGTH
 	call CopyData
```

## 9. Add asserts to avoid mistakes when using the macros

Let's make our macros more error proof.

### Prevent defining a new trainer party before finishing the current one:
```diff
 DEF _tr_class = 0
+DEF _tr_def_in_progress = FALSE
 
 ; Usage: def_trainer_class <CLASS_CONSTANT>
 ; CLASS_CONSTANT is defined in trainer_constants.asm
 MACRO def_trainer_class
 	assert \1 == _tr_class, "Trainer class ID mismatch"
+	assert !_tr_def_in_progress, "Can't define a new trainer class before finshing the current trainer with end_trainer"
 	def _tr_class += 1
 	def _tr_party = 1
 ENDM
```
```diff
 ; TRAINER_INDEX is 1-based
 ; PARTY_LEVEL is the level for the whole party, defaults to TRAINERTYPE_MULTI_LEVELS to set mon levels individually
 MACRO def_trainer
+	assert !_tr_def_in_progress, "Can't define a new trainer before finishing the current one with end_trainer"
 	; Reset trainer macro state.
 	def _tr_flags = 0
 	def _tr_mons = 0
```
```diff
 	endc
 	def _tr_size = 0
 	def _tr_party += 1
+	def _tr_def_in_progress = TRUE
 ENDM
 
 ; Usage: tr_mon [LEVEL,] <SPECIES>
```
```diff
 			db "{_tr_pk{d:p}_nickname}@"
 		endc
 	endr
+	def _tr_def_in_progress = FALSE
 ENDM
+
+MACRO end_trainer_parties
+	assert !_tr_def_in_progress, "Can't end trainer parties without finishing the last trainer with end_trainer"
+	assert _tr_class == NUM_TRAINERS + 1, "Can't end trainer parties with a missing trainer class"
+ENDM
```
`data/trainers/parties.asm`:
```diff
 	tr_mon 62, DRAGONITE
 		tr_moves AGILITY, SLAM, BARRIER, HYPER_BEAM
 	end_trainer
+
+end_trainer_parties
```

### Validate nickname length:
```diff
 ; NICKNAME is formatted as "TEXT". Terminator ("@") is implicit.
 MACRO tr_nick
 	def _tr_flags |= TRAINERTYPE_NICKNAMES
+	def _tr_curr_nick_len = CHARLEN(\1)
+	assert _tr_curr_nick_len < NAME_LENGTH, "Nickname is too long, it should be less than {d:NAME_LENGTH} bytes long but is {d:_tr_curr_nick_len} bytes long"
 	redef _tr_pk{d:p}_nickname EQUS \1
-	def _tr_nick_lengths += CHARLEN(\1)
+	def _tr_nick_lengths += _tr_curr_nick_len
 ENDM
 
 ; Write out the party data from stored trainer buffer.
```

## 10. Going further

While not in the scope of this tutorial, it should be easy to implement trainer names via the def_trainer macro by looking at how pokecrystal handles those.

There are probably optimizations to add to my code and to some vanilla code around it.