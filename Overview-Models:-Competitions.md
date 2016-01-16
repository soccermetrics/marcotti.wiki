There are two types of competitions modeled in the Marcotti data schemas: domestic competitions, which involve club 
teams in the same FIFA country competing against each other; and international competitions, which involve either 
clubs based in different FIFA countries or national teams.

The **Competitions** data model contains attributes common to domestic and international competitions.

Attribute | Type | Field Parameters | Description
----------|------|---|----------
name | Unicode | 60-char limit | Name of competition (not including sponsorship)
level | Integer | | Level of competition in league pyramid

## [Domestic Competitions](#domestic)

The **DomesticCompetitions** data model is inherited from the **Competitions** model and contains attributes 
specific to domestic competitions.

Attribute | Type | Description
----------|------|-------------
country_id | Integer | Unique ID of FIFA-affiliated country that governs competition
country | Countries | Reference to country object

## [International Competitions](#international)

The **InternationalCompetitions** data model is inherited from the **Competitions** model and contains attributes 
specific to international competitions.

Attribute | Type | Description
----------|------|-------------
confederation | ConfederationType | FIFA-affiliated confederation that governs competition
