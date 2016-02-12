This page will display stat summary tables related to Passes.

## Passes

This table tracks cumulative statistical data related to passing actions by a player.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
total_success | Integer| All passes that are successfully controlled by a teammate 
total_failure | Integer| All passes that are not successfully controlled by a teammate 
total_no_cc_success | Integer| All successful passes, excluding crosses that result from corners 
total_no_cc_failure | Integer| All unsuccessful passes, excluding crosses that result from corners 
longball_success | Integer| All successful long passes (30 meters or more) 
longball_failure | Integer| All unsuccessful long passes 
layoffs_success | Integer| All successful lay-off passes 
layoffs_failure | Integer| All unsuccessful lay-off passes 
throughballs | Integer| All passes between a group of defenders toward a teammate 
important_passes | Integer| All passes deemed important to buildup or team strategy 


## PassDirections

This table tracks the number of passes made in a given direction on the field, assuming that a team will move from its own goal toward its opponent's goal.  Some passes are played forward and toward a flank; in these situations two fields would be updated.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
pass_forward | Integer| Total passes played toward opponent's goal 
pass_backward | Integer| Total passes played toward own goal 
pass_left | Integer| Total passes played toward left touch line 
pass_right | Integer| Total passes played toward right touch line 


## PassLengths

This table tracks the number of successful and unsuccessful passes made of varying lengths.  The threshold between short, long, and flicked-on passes is set by the data collector.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
short_success | Integer|"Short" length passes that reach a teammate
short_failure | Integer|"Short" length passes that do not reach a teammate
long_success | Integer|"Long" length passes that reach a teammate
long_failure | Integer|"Long" length passes that do not reach a teammate
flickon_success | Integer| Re-directed passes that reach a teammate 
flickon_failure | Integer| Re-directed passes that do not reach a teammate  


## PassLocations

This table tracks the number of successful and unsuccessful passes initiated from various sectors of the pitch.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
ownhalf_success | Integer| Passes initiated from own half that reach a teammate 
ownhalf_failure | Integer| Passes initiated from own half that do not reach a teammate  
opphalf_success | Integer| Passes initiated from opposition half that reach a teammate 
opphalf_failure | Integer| Passes initiated from opposition half that do not reach a teammate 
defthird_success | Integer| Passes initiated from defensive third of field that reach a teammate 
defthird_failure | Integer| Passes initiated from defensive third of field that do not reach a teammate 
midthird_success | Integer| Passes initiated from middle third of field that reach a teammate 
midthird_failure | Integer| Passes initiated from middle third of field that do not reach a teammate 
finthird_success | Integer| Passes initiated from final third of field that reach a teammate 
finthird_failure | Integer| Passes initiated from final third of field that do not reach a teammate 
