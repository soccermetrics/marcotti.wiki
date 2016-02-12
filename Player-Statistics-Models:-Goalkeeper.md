This page displays stat summary tables for Goalkeeper actions.

## Allowed Shots

This table tracks statistical data related to shots faced by a goalkeeper.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
insidebox | Integer| Number of shots faced that were taken inside penalty area 
outsidebox | Integer| Number of shots faced that were taken outside penalty area 
dangerous | Integer| Number of shots allowed that represented a clear goalscoring chance 


## Allowed Goals

This table tracks statistical data related to goals allowed by a goalkeeper.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
insidebox | Integer| Number of goals conceded that were taken inside penalty area 
outsidebox | Integer| Number of goals conceded that were taken outside penalty area 
is_cleansheet | Boolean| Clean sheet indicator (i.e. no goal conceded)


## Saves

This table tracks statistical data related to saves made by a goalkeeper.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
insidebox | Integer| Number of saved shots that were taken inside penalty area 
outsidebox | Integer| Number of saved shots that were taken outside penalty area 
penalty | Integer| Number of saved penalty shots 


## Actions

This table tracks statistical data related to in-match actions made by a goalkeeper.

Attribute | Type | Description
----------|------|-------------
lineup_id | Integer | _Foreign Key (MatchLineups)_: Player in match lineup
catches | Integer| Number of balls caught and held by goalkeeper 
punches | Integer| Number of balls punched away by goalkeeper 
drops | Integer| Number of balls allowed to fall to ground by goalkeeper 
crosses_noclaim | Integer| Number of crosses that were not caught or punched by goalkeeper 
distrib_success | Integer| Number of passes by goalkeeper that are controlled by a teammate 
distrib_failure | Integer| Number of passes by goalkeeper that are not controlled by a teammate 
