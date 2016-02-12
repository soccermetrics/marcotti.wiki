This page will describe stat summary tables related to Goals.

## Total Goals

This table tracks total goals scored by a player in a match.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
is_firstgoal | Integer| Did player score the opening goal? 1=yes, 0=no 
is_winner | Integer| Did player score the winner? 1=yes, 0=no 
freekick | Integer| Goals scored direct from free kick 
openplay | Integer| Goals scored from open play 
corners | Integer| Goals scored as result of corner 
throwins | Integer| Goals scored as result of throw-in 
penalties | Integer| Goals scored by penalty 
substitute | Integer| Goals scored as substitute 
other | Integer| Other goals scored 


## Goal Body Parts

This table tracks the number of goals scored by a specific body part.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
headed | Integer| Goals scored by header 
left_foot | Integer| Goals scored with left foot 
right_foot | Integer| Goals scored with right foot 


## Goal Locations

This table tracks the number of goals scored from regions of the pitch.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
insidebox | Integer| Goals scored in penalty area 
outsidebox | Integer| Goals scored outside penalty area 


## Penalty Actions

This table tracks the number of penalty involvements of a player in a match.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
taken | Integer| Number of penalties taken by player 
saved | Integer| Number of penalties saved by goalkeeper 
offtarget | Integer| Number of penalties put on target 
ontarget | Integer| Number of penalties put off target 


## Assists

This table tracks the number of goal assists made by a player in a match and the manner in which they occurred.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
totals | Integer| Total number of assists 
corners | Integer| Assists directly from a corner kick
freekicks | Integer| Assists directly from a free kick 
throwins | Integer| Assists directly from a throw-in 
goalkicks | Integer| Assists directly from a goal kick 
setpieces | Integer | Assists directly from a set-piece 
