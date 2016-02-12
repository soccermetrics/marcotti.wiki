This page will describe stat summary tables for Crosses.

## Crosses

Tracks statistical data on crosses made during a match, excluding crosses resulting from corner kicks.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
air_success | Integer| Total crosses through the air that reach teammate 
air_failure | Integer| Total crosses through the air that miss teammate 
openplay_success | Integer| Total crosses during open play that reach teammate 
openplay_failure | Integer| Total crosses during open play that miss teammate 
left_success | Integer| Total crosses from left flank that reach teammate 
left_failure | Integer| Total crosses from left flank that miss teammate 
right_success | Integer| Total crosses from right flank that reach teammate 
right_failure | Integer| Total crosses from right flank that miss teammate 


## CornerCrosses

Tracks statistical data on crosses that result from corner kicks.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
total_success | Integer| Crossing passes from corners that found a teammate 
total_failure | Integer| Crossing passes from corners that did not find a teammate 
air_success | Integer| Total corner crosses through the air that reach teammate
air_failure | Integer| Total corner crosses through the air that miss teammate
left_success | Integer| Total corner crosses from left flank that reach teammate 
left_failure | Integer| Total corner crosses from left flank that miss teammate
right_success | Integer| Total corner crosses from right flank that reach teammate
right_failure | Integer| Total corner crosses from right flank that miss teammate 

