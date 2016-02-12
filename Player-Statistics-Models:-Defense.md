This page displays stat summary tables for Defensive actions.

## Clearances

Tracks the number of balls that are cleared away from a player's defensive area in a match.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
total | Integer| Total ball clearances by a player
headed | Integer| Balls cleared away from defensive area with head
other | Integer| Balls cleared away from defensive area (not goal line, not headed)
goalline | Integer| Balls cleared off goal line


## Defensives

Track summary statistical data of defensive actions by player.  Principal actions include conceded fouls and errors, but also blocks and interceptions.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
blocks | Integer| Number of balls blocked by player
intercepts | Integer| Number of balls intercepted by player
recovers | Integer| Number of balls recovered after initial loss of possession
corners | Integer| Number of ball touches by player that resulted in corner kick by opposition 
fouls | Integer| Number of fouls committed by player 
challenges_lost | Integer| Number of lost tackles, duels, or other ball challenges 
handballs | Integer| Number of handball fouls committed by player 
penalties | Integer| Number of fouls committed by player resulting in penalties 
errs_goals | Integer| Number of errant actions that resulted in goal by opposing team 
errs_shots | Integer| Number of errant actions that resulted in shot (no goal) by opposing team 


## ShotBlocks

Track statistical data related to blocked shots by a player.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
freekick | Integer| Number of direct free kicks blocked 
insidebox | Integer| Number of blocked shots that were made inside penalty area 
outsidebox | Integer| Number of blocked shots that were made outside penalty area 
headed | Integer| Number of blocked shots that were taken with the head 
leftfoot | Integer| Number of blocked shots that were taken with left foot 
rightfoot | Integer| Number of blocked shots that were taken with right foot 
other | Integer| Number of blocked shots made or taken under other scenarios 
total | Integer| Total number of blocked shots 


## Goal Line Clearances

Track statistical data related to goal line clearances by a player.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
insidebox | Integer| Number of shots from inside penalty area that are cleared off goal line 
outsidebox | Integer| Number of shots from outside penalty area that are cleared off goal line 
totalshots | Integer| Total number of shots cleared off goal line 


## Tackles

Track statistical data related to tackling plays.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
won | Integer| Number of successful tackles attempts by player 
lost | Integer| Number of unsuccessful tackle attempts 
lastman | Integer| Number of successful last-man tackles 
