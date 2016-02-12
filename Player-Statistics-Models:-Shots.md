This page will display stat summary tables related to Shots.

## Total Shots

Summary statistics of shots taken toward goal and those shots that represented -- in the opinion of the data collector -- a clear opportunity to score.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
ontarget | Integer| Number of shots made into goal face, including successful shots 
offtarget | Integer| Number of shots made that flew away/over goal face or hit posts 
dangerous | Integer| Number of shots that represented clear chances to score 


## Shot Plays

Statistics of shots that ensued from specific events in a match.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
openplay_ontarget | Integer| Number of shots from open play that were on goal 
openplay_offtarget | Integer| Number of shots from open play that were not on goal 
setplay_ontarget | Integer| Number of shots from set plays that were on goal 
setplay_offtarget | Integer| Number of shots from set plays that were not on goal 
freekick_ontarget | Integer| Number of shots from direct free kicks that were on goal 
freekick_offtarget | Integer| Number of shots from direct free kicks that were not on goal 
corners_ontarget | Integer| Number of shots from corner kicks that were on goal 
corners_offtarget | Integer| Number of shots from corner kicks that were not on goal 
throwins_ontarget | Integer| Number of shots from throw-ins that were on goal 
throwins_offtarget | Integer| Number of shots from throw-ins that were not on goal 
other_ontarget | Integer| Number of miscellaneous shots that were on goal 
other_offtarget | Integer| Number of miscellaneous shots that were not on goal 


## Shot Locations

Statistics of shots taken from inside and outside the penalty area.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
insidebox_ontarget | Integer| Number of shots on goal taken from inside penalty box 
insidebox_offtarget | Integer| Number of shots not on goal taken from inside penalty box 
outsidebox_ontarget | Integer| Number of shots on goal taken from outside penalty box 
outsidebox_offtarget | Integer| Number of shots not on goal taken from outside penalty box 


## Shot Body Parts

Statistics of shots taken with various body parts.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
head_ontarget | Integer| Number of shots on goal taken with head 
head_offtarget | Integer| Number of shots not on goal taken with head 
left_ontarget | Integer| Number of shots on goal taken with left foot 
left_offtarget | Integer| Number of shots not on goal taken with left foot 
right_ontarget | Integer| Number of shots on goal taken with right foot 
right_offtarget | Integer| Number of shots not on goal taken with right foot 
