Welcome to the **Marcotti** wiki!

Marcotti is the new name of the Football Match Results Database schema. It is a framework created by Soccermetrics 
to create match databases for football (soccer) matches.

Marcotti captures major match events for teams, whether they are clubs or national teams, that participate in 
friendly matches or league, knockout, or hybrid (league+knockout) competitions, as well as summary in-match 
statistics of participating players. 

## Getting Started

* Installation
* Testing

## How to Contribute

To be completed...

## Best Practices

To be completed...

## Data Models

### Common Data Models

* **Overview**: High-level data on the football competition
    * Competitions
    * Countries
    * DomesticCompetitions
    * InternationalCompetitions
    * Seasons
    * Surfaces
    * Timezones
    * VenueHistory
    * Venues
    * Years
* **Personnel**: Participants and officials in the football match
    * Persons
    * Managers
    * Players
    * PlayerHistory
    * Referees
    * Positions
* **Match**: High-level data about the match
    * Match
    * MatchConditions
    * MatchLineups
* **Events**: Main events of the football match
    * Goals
    * Penalties
    * Bookables
    * Substitutions
    * PenaltyShootouts
    * PenaltyShootoutOpeners
* **Statistics**: Summary match statistics of participating players
    * [Touches](/soccermetrics/marcotti/wiki/Summary-Tables:-Touches)
    * [Shots](/soccermetrics/marcotti/wiki/Summary-Tables:-Shots)
    * [Passes](/soccermetrics/marcotti/wiki/Summary-Tables:-Passes)
    * [Crosses](/soccermetrics/marcotti/wiki/Summary-Tables:-Crosses)
    * [Set Pieces](/soccermetrics/marcotti/wiki/Summary-Tables:-Set-Pieces)
    * [Goals](/soccermetrics/marcotti/wiki/Summary-Tables:-Goals)
    * [Fouls](/soccermetrics/marcotti/wiki/Summary-Tables:-Fouls)
    * [Defensive Metrics](/soccermetrics/marcotti/wiki/Summary-Tables:-Defense)
    * [Goalkeeping Metrics](/soccermetrics/marcotti/wiki/Summary-Tables:-Goalkeeper)
        
### Club-Specific Data Models

* Clubs
* ClubFriendlyMatches
* ClubLeagueMatches
* ClubGroupMatches
* ClubKnockoutMatches
* ClubMatchLineups
* ClubGoals
* ClubPenaltyShootoutOpeners
    
### National Team-Specific Data Models

* NationalFriendlyMatches
* NationalGroupMatches
* NationalKnockoutMatches
* NationalMatchLineups
* NationalGoals
* NationalPenaltyShootoutOpeners

### Enumerated Types

* BodypartType
* CardType
* ConfederationType
* FoulEventType
* GroupRoundType
* KnockoutRoundType
* NameOrderType
* PositionType
* ShotEventType
* ShotOutcomeType
* SurfaceType
* WeatherConditionType

## Licensing

Marcotti is created by [Soccermetrics Research, LLC](http://www.soccermetrics.net) and is distributed under the MIT license.
