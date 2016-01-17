The **Events** models capture the major events and actions of the football match.

Contents:

* [Goals](#goals)
* [Penalties](#penalties)
* [Bookables](#bookables)
* [Substitutions](#subs)
* [PenaltyShootouts](#shootouts)


## [Goals](#goals)

The **Goals** common data model contains attributes that describe the goal events in the football match.
 
Attribute | Type | Field Parameter | Description
----------|------|-----------------|-------------
id | Integer | | Unique ID of goal event
time | Integer | 1 to 120 | Match time, in minutes (_required_)
stoppage | Integer | 0 to 19 | Stoppage time at end of period, in minutes (default 0)
bodypart | BodypartType | | Body part used to score goal
event | ShotEventType | | The event that resulted in the shot on goal
lineup_id | Integer | | _Foreign Key (MatchLineups)_: Player in match lineup who scored goal
lineup | MatchLineups | | Reference to MatchLineup object


## [Penalties](#penalties)

The **Penalties** data model tracks all penalty events in the football match, including the foul that resulted in the
penalty and the final outcome of the kick.

Attribute | Type | Field Parameter | Description
----------|------|-----------------|-------------
id | Integer | | Unique ID of penalty event
time | Integer | 1 to 120 | Match time, in minutes (_required_)
stoppage | Integer | 0 to 19 | Stoppage time at end of period, in minutes (default 0)
foul | FoulEventType | | Foul event in penalty area that resulted in penalty decision
outcome | ShotOutcomeType | | Final outcome of penalty kick 
lineup_id | Integer | | _Foreign Key (MatchLineups)_: Player in match lineup who took penalty
lineup | MatchLineups | | Reference to MatchLineup object


## [Bookables](#bookables)

The **Bookables** data model contains all bookings (cautions and ejections) of on-field players in the football match.

Attribute | Type | Field Parameter | Description
----------|------|-----------------|-------------
id | Integer | | Unique ID of bookable offense event
time | Integer | 1 to 120 | Match time, in minutes (_required_)
stoppage | Integer | 0 to 19 | Stoppage time at end of period, in minutes (default 0)
foul | FoulEventType | | Foul event in penalty area that resulted in penalty decision
outcome | ShotOutcomeType | | Final outcome of penalty kick 
lineup_id | Integer | | _Foreign Key (MatchLineups)_: Player in match lineup who received foul
lineup | MatchLineups | | Reference to MatchLineup object


## [Substitutions](#subs)

The **Substitutions** data model tracks all player substitutions and withdrawals during the football match.

Attribute | Type | Field Parameter | Description
----------|------|-----------------|-------------
id | Integer | | Unique ID of player substitution event
time | Integer | 1 to 120 | Match time, in minutes (_required_)
stoppage | Integer | 0 to 19 | Stoppage time at end of period, in minutes (default 0)
lineup_out_id | Integer | | _Foreign Key (MatchLineups)_: Player in match lineup who is leaving match (_required_)
lineup_out | MatchLineups | | Reference to MatchLineup object
lineup_in_id | Integer | | _Foreign Key (MatchLineups)_: Player in match lineup who is entering match (Optional)
lineup_in | MatchLineups | | Reference to MatchLineup object


## [Penalty Shootouts](#shootouts)

The **PenaltyShootouts** data model contains attributes associated with penalty shootouts at the end of the match.

Attribute | Type | Field Parameter | Description
----------|------|-----------------|-------------
id | Integer | | Unique ID of penalty shootout event
round | Integer | | Round of penalty kick shootout
outcome | ShotOutcomeType | | Final outcome of penalty kick 
lineup_id | Integer | | _Foreign Key (MatchLineups)_: Player in match lineup who took penalty
lineup | MatchLineups | | Reference to MatchLineup object
