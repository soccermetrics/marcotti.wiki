The **Venues** data model contains data about match venues.
 
Attribute | Type | Field Parameters | Description
----------|------|---|----------
name | Unicode | 60-char limit | Name of the match venue
city | Unicode | 60-char limit | Name of the city/locality where venue resides
region | Unicode | 60-char limit | Name of administrative region (state, province, etc.)
latitude | Numeric | -90.000000 to 90.000000 | Venue latitude in decimal degrees (default 0.000000)
longitude | Numeric | -180.000000 to 180.000000 | Venue longitude in decimal degrees (default 0.000000)
altitude | Integer | -200 to 4500 | Venue altitude in meters (default 0)
country_id | Integer | | Unique ID of country in which venue resides
country | Countries | | Reference to country object
timezone_id | Integer | | Unique ID of timezone in which venue resides
timezone | Timezones | | Reference to timezone object


## [Venue History](#venuehistory)

The **VenueHistory** data model contains data on the seating and field configurations of a match venue over time.

Attribute | Type | Field Parameters | Description
----------|------|------------------|------------
date | Date | | Effective date of venue configuration
length | Integer | 90 to 120 | Length of venue playing surface in meters (default 105)
width | Integer | 45 to 90 | Width of venue playing surface in meters (default 68)
capacity | Integer | >= 0 | Total venue capacity, seated + unseated (default 0)
seats | Integer | >= 0 | Total seats at venue (default 0)
venue_id | Integer | | Unique ID of match venue to which configuration relates
venue | Venues | | Reference to match venue object
surface_id | Integer | | Unique ID of playing surface in match venue
surface | Surfaces | | Reference to playing surface object
