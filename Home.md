### Welcome to the NHL API (py) wiki!


Examples of Usage

1. Load summary statistics for all players for a given season.

```python
from nhlpy.nhl_client import NHLClient

def load_summary_statistics_for_skaters(season_start, season_end, limit: int = 100):
    """
    season_start/end in format YYYYYYYY, such as 20252026 for 2025-2026
    """
    from nhlpy.api.query.builder import QueryBuilder, QueryContext
    from nhlpy.api.query.filters.season import SeasonQuery
    from nhlpy.api.query.filters.game_type import GameTypeQuery

    filters = [
    SeasonQuery(season_start=season_start, season_end=season_end),
    GameTypeQuery(game_type="2"),
    
    ]
    context: QueryContext = QueryBuilder().build(filters=filters)
    all_data = []
    start = 0

    client = NHLClient(debug=False)

    while True:
        response = client.stats.skater_stats_with_query_context(
            report_type='summary', 
            query_context=context, 
            aggregate=True, 
            limit=limit,
            start=start
        )

        total = response['total']
        batch_data = response['data']
        all_data.extend(batch_data)

        if len(all_data) >= total:
            break

        start += limit

    return all_data

```



