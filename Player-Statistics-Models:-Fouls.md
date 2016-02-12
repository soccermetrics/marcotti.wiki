This page displays stat summary tables for Fouls.

## Discipline

A straightforward table, this tracks the number of disciplinary cards that a player receives in a match.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
yellows | Integer| Number of yellow cards received in match 
reds | Integer| Number of red or yellow/red cards received in match 


## FoulWins

This table captures the total number of fouls "won" by a player in a match, and the general areas of the pitch where they occurred.  (Americans might use the term "fouls suffered" or "drawn fouls" to borrow the basketball term.)

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
total | Integer| Total number of fouls won by a player in match 
total_danger | Integer| Total number of fouls won in area close to goal (not penalty) 
total_penalty | Integer| Total number of fouls won that earn a penalty kick 
total_nodanger | Integer| Total number of fouls won in area far from goal 
