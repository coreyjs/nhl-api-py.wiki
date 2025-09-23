# NHL API Endpoints and Parameters

Base URL: `https://api-web.nhle.com/`

## Goalie Endpoints

### Goalie Shot Location Detail
- `/v1/edge/goalie-shot-location-detail/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/goalie-shot-location-detail/{player-id}/now`
  - **Parameters:** player-id (int)

### Goalie Shot Location Top 10
- `/v1/edge/goalie-shot-location-top-10/{category}/{sort-by}/now`
  - **Parameters:** category (string), sort-by (string)
- `/v1/edge/goalie-shot-location-top-10/{category}/{sort-by}/{season}/{game-type}`
  - **Parameters:** category (string), sort-by (string), season (int, 8 digits), game-type (int, 1-2 digits)

### Goalie 5v5 Detail
- `/v1/edge/goalie-5v5-detail/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/goalie-5v5-detail/{player-id}/now`
  - **Parameters:** player-id (int)

### Goalie 5v5 Top 10
- `/v1/edge/goalie-5v5-top-10/{sort-by}/now`
  - **Parameters:** sort-by (string)
- `/v1/edge/goalie-5v5-top-10/{sort-by}/{season}/{game-type}`
  - **Parameters:** sort-by (string), season (int, 8 digits), game-type (int, 1-2 digits)

### Goalie Comparison
- `/v1/edge/goalie-comparison/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/goalie-comparison/{player-id}/now`
  - **Parameters:** player-id (int)

### Goalie Detail
- `/v1/edge/goalie-detail/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/goalie-detail/{player-id}/now`
  - **Parameters:** player-id (int)

### Goalie Edge Save Percentage Top 10
- `/v1/edge/goalie-edge-save-pctg-top-10/{sort-by}/now`
  - **Parameters:** sort-by (string)
- `/v1/edge/goalie-edge-save-pctg-top-10/{sort-by}/{season}/{game-type}`
  - **Parameters:** sort-by (string), season (int, 8 digits), game-type (int, 1-2 digits)

### Goalie Landing
- `/v1/edge/goalie-landing/now`
- `/v1/edge/goalie-landing/{season}/{game-type}`
  - **Parameters:** season (int), game-type (int)

### Goalie Save Percentage Detail
- `/v1/edge/goalie-save-percentage-detail/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/goalie-save-percentage-detail/{player-id}/now`
  - **Parameters:** player-id (int)

### CAT Goalie Detail
- `/v1/cat/edge/goalie-detail/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/cat/edge/goalie-detail/{player-id}/now`
  - **Parameters:** player-id (int)

### Goalie Stats Leaders
- `v1/goalie-stats-leaders/current`
  - **Query Parameters:** categories (string), limit (int)
- `v1/goalie-stats-leaders/{season}/{game-type}`
  - **Parameters:** season (int, 8 digits), game-type (int, 1-2 digits)
  - **Query Parameters:** categories (string), limit (int)

## Skater Endpoints

### Skater Shot Speed Detail
- `/v1/edge/skater-shot-speed-detail/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/skater-shot-speed-detail/{player-id}/now`
  - **Parameters:** player-id (int)

### Skater Skating Speed Detail
- `/v1/edge/skater-skating-speed-detail/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/skater-skating-speed-detail/{player-id}/now`
  - **Parameters:** player-id (int)

### Skater Shot Location Detail
- `/v1/edge/skater-shot-location-detail/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/skater-shot-location-detail/{player-id}/now`
  - **Parameters:** player-id (int)

### Skater Skating Distance Detail
- `/v1/edge/skater-skating-distance-detail/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/skater-skating-distance-detail/{player-id}/now`
  - **Parameters:** player-id (int)

### Skater Comparison
- `/v1/edge/skater-comparison/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int), game-type (int)
- `/v1/edge/skater-comparison/{player-id}/now`
  - **Parameters:** player-id (int)

### Skater Detail
- `/v1/edge/skater-detail/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/skater-detail/{player-id}/now`
  - **Parameters:** player-id (int)

### Skater Zone Time
- `/v1/edge/skater-zone-time/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/skater-zone-time/{player-id}/now`
  - **Parameters:** player-id (int)

### Skater Landing
- `/v1/edge/skater-landing/now`
- `/v1/edge/skater-landing/{season}/{game-type}`
  - **Parameters:** season (int), game-type (int)

### CAT Skater Detail
- `/v1/cat/edge/skater-detail/{player-id}/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/cat/edge/skater-detail/{player-id}/now`
  - **Parameters:** player-id (int)

### Skater Distance Top 10
- `/v1/edge/skater-distance-top-10/{positions}/{strength}/{sort-by}/now`
  - **Parameters:** positions (string), strength (string), sort-by (string)
- `/v1/edge/skater-distance-top-10/{positions}/{strength}/{sort-by}/{season}/{game-type}`
  - **Parameters:** positions (string), strength (string), sort-by (string), season (int, 8 digits), game-type (int, 1-2 digits)

### Skater Speed Top 10
- `/v1/edge/skater-speed-top-10/{positions}/{sort-by}/now`
  - **Parameters:** positions (string), sort-by (string)
- `/v1/edge/skater-speed-top-10/{positions}/{sort-by}/{season}/{game-type}`
  - **Parameters:** positions (string), sort-by (string), season (int, 8 digits), game-type (int, 1-2 digits)

### Skater Shot Speed Top 10
- `/v1/edge/skater-shot-speed-top-10/{positions}/{sort-by}/now`
  - **Parameters:** positions (string), sort-by (string)
- `/v1/edge/skater-shot-speed-top-10/{positions}/{sort-by}/{season}/{game-type}`
  - **Parameters:** positions (string), sort-by (string), season (int, 8 digits), game-type (int, 1-2 digits)

### Skater Shot Location Top 10
- `/v1/edge/skater-shot-location-top-10/{position}/{category}/{sort-by}/now`
  - **Parameters:** position (string), category (string), sort-by (string)
- `/v1/edge/skater-shot-location-top-10/{position}/{category}/{sort-by}/{season}/{game-type}`
  - **Parameters:** position (string), category (string), sort-by (string), season (int, 8 digits), game-type (int, 1-2 digits)

### Skater Zone Time Top 10
- `/v1/edge/skater-zone-time-top-10/{positions}/{strength}/{sort-by}/now`
  - **Parameters:** positions (string), strength (string), sort-by (string)
- `/v1/edge/skater-zone-time-top-10/{positions}/{strength}/{sort-by}/{season}/{game-type}`
  - **Parameters:** positions (string), strength (string), sort-by (string), season (int, 8 digits), game-type (int, 1-2 digits)

### Skater Stats Leaders
- `v1/skater-stats-leaders/current`
  - **Query Parameters:** categories (string), limit (int)
- `v1/skater-stats-leaders/{season}/{game-type}`
  - **Parameters:** season (int, 8 digits), game-type (int, 1-2 digits)
  - **Query Parameters:** categories (string), limit (int)

## Team Endpoints

### Team Detail
- `/v1/edge/team-detail/{team-id}/{season}/{game-type}`
  - **Parameters:** team-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/team-detail/{team-id}/now`
  - **Parameters:** team-id (int)

### Team Skating Distance Top 10
- `/v1/edge/team-skating-distance-top-10/{positions}/{strength}/{sort-by}/now`
  - **Parameters:** positions (string), strength (string), sort-by (string)
- `/v1/edge/team-skating-distance-top-10/{positions}/{strength}/{sort-by}/{season}/{game-type}`
  - **Parameters:** positions (string), strength (string), sort-by (string), season (int, 8 digits), game-type (int, 1-2 digits)

### Team Skating Distance Detail
- `/v1/edge/team-skating-distance-detail/{team-id}/{season}/{game-type}`
  - **Parameters:** team-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/team-skating-distance-detail/{team-id}/now`
  - **Parameters:** team-id (int)

### Team Zone Time Top 10
- `/v1/edge/team-zone-time-top-10/{strength}/{sort-by}/now`
  - **Parameters:** strength (string), sort-by (string)
- `/v1/edge/team-zone-time-top-10/{strength}/{sort-by}/{season}/{game-type}`
  - **Parameters:** strength (string), sort-by (string), season (int, 8 digits), game-type (int, 1-2 digits)

### Team Zone Time Details
- `/v1/edge/team-zone-time-details/{team-id}/{season}/{game-type}`
  - **Parameters:** team-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/team-zone-time-details/{team-id}/now`
  - **Parameters:** team-id (int)

### Team Shot Location Top 10
- `/v1/edge/team-shot-location-top-10/{position}/{category}/{sort-by}/now`
  - **Parameters:** position (string), category (string), sort-by (string)
- `/v1/edge/team-shot-location-top-10/{position}/{category}/{sort-by}/{season}/{game-type}`
  - **Parameters:** position (string), category (string), sort-by (string), season (int, 8 digits), game-type (int, 1-2 digits)

### Team Shot Location Detail
- `/v1/edge/team-shot-location-detail/{team-id}/{season}/{game-type}`
  - **Parameters:** team-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/team-shot-location-detail/{team-id}/now`
  - **Parameters:** team-id (int)

### Team Landing
- `/v1/edge/team-landing/now`
- `/v1/edge/team-landing/{season}/{game-type}`
  - **Parameters:** season (int, 8 digits), game-type (int, 1-2 digits)

### Team Shot Speed Detail
- `/v1/edge/team-shot-speed-detail/{team-id}/{season}/{game-type}`
  - **Parameters:** team-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/team-shot-speed-detail/{team-id}/now`
  - **Parameters:** team-id (int)

### Team Skating Speed Top 10
- `/v1/edge/team-skating-speed-top-10/{positions}/{sort-by}/now`
  - **Parameters:** positions (string), sort-by (string)
- `/v1/edge/team-skating-speed-top-10/{positions}/{sort-by}/{season}/{game-type}`
  - **Parameters:** positions (string), sort-by (string), season (int, 8 digits), game-type (int, 1-2 digits)

### Team Skating Speed Detail
- `/v1/edge/team-skating-speed-detail/{team-id}/{season}/{game-type}`
  - **Parameters:** team-id (int), season (int, 8 digits), game-type (int, 1-2 digits)
- `/v1/edge/team-skating-speed-detail/{team-id}/now`
  - **Parameters:** team-id (int)

## Schedule & Games

### Score
- `/v1/score/now`
- `/v1/score/{date}`
  - **Parameters:** date (string, YYYY-MM-DD format)

### Schedule
- `v1/schedule/now`
- `v1/schedule/{date}`
  - **Parameters:** date (string, YYYY-MM-DD format)

### Schedule Calendar
- `v1/schedule-calendar/now`
- `v1/schedule-calendar/{date}`
  - **Parameters:** date (string, YYYY-MM-DD format)

### Club Schedule
- `v1/club-schedule/{team}/month/now`
  - **Parameters:** team (string, 3 characters)
- `v1/club-schedule/{team}/month/{month}`
  - **Parameters:** team (string, 3 characters), month (string, YYYY-MM format)
- `v1/club-schedule/{team}/week/now`
  - **Parameters:** team (string, 3 characters)
- `v1/club-schedule/{team}/week/{date}`
  - **Parameters:** team (string, 3 characters), date (string, YYYY-MM-DD format)

### Club Schedule Season
- `v1/club-schedule-season/{team}/now`
  - **Parameters:** team (string, 3 characters)
- `v1/club-schedule-season/{team}/{season}`
  - **Parameters:** team (string, 3 characters), season (int, 8 digits)

### Playoff Series Schedule
- `/v1/schedule/playoff-series/{season}/{series-letter}`
  - **Parameters:** season (int, 8 digits), series-letter (string, single character)

## Standings

### Standings
- `v1/standings/now`
- `v1/standings/{date}`
  - **Parameters:** date (string, YYYY-MM-DD format)

### Standings Season
- `v1/standings-season`

## Game Center

### Game Center Play-by-Play
- `v1/gamecenter/{game-id}/play-by-play`
  - **Parameters:** game-id (int)

### Game Center Right Rail
- `v1/gamecenter/{game-id}/right-rail`
  - **Parameters:** game-id (int)

### Game Center Landing
- `v1/gamecenter/{game-id}/landing`
  - **Parameters:** game-id (int)

### Game Center Boxscore
- `v1/gamecenter/{game-id}/boxscore`
  - **Parameters:** game-id (int)

## Player Information

### Player Spotlight
- `v1/player-spotlight`

### Player Landing
- `v1/player/{player-id}/landing`
  - **Parameters:** player-id (int)

### Player Game Log
- `v1/player/{player-id}/game-log/now`
  - **Parameters:** player-id (int)
- `v1/player/{player-id}/game-log/{season}/{game-type}`
  - **Parameters:** player-id (int), season (int, 8 digits), game-type (int, 1-2 digits)

## Roster & Club Information

### Roster
- `v1/roster/{team}/current`
  - **Parameters:** team (string, 3 characters)
- `v1/roster/{team}/{season}`
  - **Parameters:** team (string, 3 characters), season (int, 8 digits)

### Roster Season
- `v1/roster-season/{team}`
  - **Parameters:** team (string, 3 characters)

### Club Stats
- `v1/club-stats/{team}/now`
  - **Parameters:** team (string, 3 characters)
- `v1/club-stats/{team}/{season}/{game-type}`
  - **Parameters:** team (string, 3 characters), season (int, 8 digits), game-type (int, 1-2 digits)

### Club Stats Season
- `v1/club-stats-season/{team}`
  - **Parameters:** team (string, 3 characters)

### Prospects
- `v1/prospects/{team}`
  - **Parameters:** team (string, 3 characters)

## Draft Information

### Draft Picks
- `/v1/draft/picks/now`
- `/v1/draft/picks/{year}/all`
  - **Parameters:** year (int, 4 digits)
- `/v1/draft/picks/{year}/{round}`
  - **Parameters:** year (int, 4 digits), round (int, 1-2 digits)

### Draft Rankings
- `/v1/draft/rankings/now`
- `/v1/draft/rankings/{year}/{ranking-category}`
  - **Parameters:** year (int), ranking-category (int)

### Draft Tracker
- `v1/draft-tracker/picks/now`

## Playoffs

### Playoff Bracket
- `v1/playoff-bracket/{year}`
  - **Parameters:** year (int, 4 digits)

### Playoff Series
- `v1/playoff-series/carousel/{season}`
  - **Parameters:** season (int, 8 digits)

## Scoreboard

### Scoreboard
- `v1/scoreboard/now`
- `v1/scoreboard/{date}`
  - **Parameters:** date (string, YYYY-MM-DD format)
- `v1/scoreboard/{team}/now`
  - **Parameters:** team (string, 3 characters)

## Media & Broadcast

### Network TV Schedule
- `v1/network/tv-schedule/now`
- `v1/network/tv-schedule/{date}`
  - **Parameters:** date (string, YYYY-MM-DD format)

### Where to Watch
- `v1/where-to-watch`
  - **Query Parameters:** include (string)

### PPT Replay
- `/v1/ppt-replay/{game-id}/{event-number}`
  - **Parameters:** game-id (int), event-number (int)
- `/v1/ppt-replay/goal/{game-id}/{event-number}`
  - **Parameters:** game-id (int), event-number (int)

### WSC Game Story
- `v1/wsc/game-story/{game-id}`
  - **Parameters:** game-id (int)

### WSC Play-by-Play
- `v1/wsc/play-by-play/{game-id}`
  - **Parameters:** game-id (int)

## Utility Endpoints

### Season
- `v1/season`

### Location
- `v1/location`

### Meta
- `v1/meta`
  - **Query Parameters:** players (string), teams (string), seasonStates (string)
- `v1/meta/playoff-series/{year}/{series-letter}`
  - **Parameters:** year (int), series-letter (string)
- `v1/meta/game/{game-id}`
  - **Parameters:** game-id (int)

### Partner Game
- `/v1/partner-game/{country-code}/now`
  - **Parameters:** country-code (string)

### Postal Lookup
- `/v1/postal-lookup/{postal-code}`
  - **Parameters:** postal-code (string)

### Smart Links
- `/v1/smartlinks`
  - **Query Parameters:** handle (string)

### OpenAPI
- `model/v1/openapi.json`

## Parameter Formats Summary

- **season**: 8-digit integer (e.g., 20242025)
- **game-type**: 1-2 digit integer (likely 2 for regular season, 3 for playoffs)
- **player-id**: Integer
- **team-id**: Integer
- **team**: 3-character string (team abbreviation)
- **date**: YYYY-MM-DD format string
- **month**: YYYY-MM format string
- **year**: 4-digit integer
- **game-id**: Integer
- **positions**: String
- **strength**: String
- **sort-by**: String
- **category**: String
- **country-code**: String
- **postal-code**: String