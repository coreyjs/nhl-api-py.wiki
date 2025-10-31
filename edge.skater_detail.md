```python
detail = client.edge.skater_detail(player_id='8478402', season="20252026")
```

```json
{
  'player': {
    'assists': 11,
    'birthDate': '1997-01-13',
    'firstName': {
      'default': 'Connor'
    },
    'gamesPlayed': 12,
    'goals': 3,
    'headshot': 'https://assets.nhle.com/mugs/nhl/20252026/EDM/8478402.png',
    'id': 8478402,
    'lastName': {
      'default': 'McDavid'
    },
    'points': 14,
    'position': 'C',
    'shootsCatches': 'L',
    'slug': 'connor-mcdavid-8478402',
    'sweaterNumber': 97,
    'team': {
      'abbrev': 'EDM',
      'commonName': {
        'default': 'Oilers'
      },
      'seasonsWithEdgeStats': [
        {
          'gameTypes': [
            2,
            3
          ],
          'id': 20212022
        },
        {
          'gameTypes': [
            2,
            3
          ],
          'id': 20222023
        },
        {
          'gameTypes': [
            2,
            3
          ],
          'id': 20232024
        },
        {
          'gameTypes': [
            2,
            3
          ],
          'id': 20242025
        },
        {
          'gameTypes': [
            2
          ],
          'id': 20252026
        }
      ],
      'skatingSpeed': {
        'burstsOver20': {
          'leagueAvg': {
            'value': 13.9179
          },
          'percentile': 1.0,
          'value': 91
        },
        'speedMax': {
          'imperial': 24.612,
          'leagueAvg': {
            'imperial': 21.7285,
            'metric': 34.9685
          },
          'metric': 39.609,
          'overlay': {
            'awayTeam': {
              'abbrev': 'CGY',
              'score': 4
            },
            'gameDate': '2025-10-08',
            'gameOutcome': {
              'lastPeriodType': 'SO'
            },
            'gameType': 2,
            'homeTeam': {
              'abbrev': 'EDM',
              'score': 3
            },
            'periodDescriptor': {
              'maxRegulationPeriods': 3,
              'number': 2,
              'periodType': 'REG'
            },
            'player': {
              'firstName': {
                'default': 'Connor'
              },
              'lastName': {
                'default': 'McDavid'
              }
            },
            'timeInPeriod': '08:04'
          },
          'percentile': 1.0
        }
      },
      'sogDetails': [
        {
          'area': 'Behind the Net',
          'shots': 1,
          'shotsPercentile': 0.8571
        },
        {
          'area': 'Beyond Red Line',
          'shots': 0,
          'shotsPercentile': 0.0
        },
        {
          'area': 'Center Point',
          'shots': 0,
          'shotsPercentile': 0.0
        },
        {
          'area': 'Crease',
          'shots': 1,
          'shotsPercentile': 0.5693
        },
        {
          'area': 'High Slot',
          'shots': 3,
          'shotsPercentile': 0.7727
        },
        {
          'area': 'L Circle',
          'shots': 2,
          'shotsPercentile': 0.5887
        },
        {
          'area': 'L Corner',
          'shots': 0,
          'shotsPercentile': 0.0
        },
        {
          'area': 'L Net Side'
        },
        'shots'
        :
        5,
        'shotsPercentile'
        :
        1.0
        },
        {
          'area': 'L Point',
          'shots': 0,
          'shotsPercentile': 0.0
        },
        {
          'area': 'Low Slot',
          'shots': 12,
          'shotsPercentile': 0.9199
        },
        {
          'area': 'Offensive Neutral Zone',
          'shots': 1,
          'shotsPercentile': 0.7078
        },
        {
          'area': 'Outside L',
          'shots': 4,
          'shotsPercentile': 0.9502
        },
        {
          'area': 'Outside R',
          'shots': 3,
          'shotsPercentile': 0.9177
        },
        {
          'area': 'R Circle',
          'shots': 3,
          'shotsPercentile': 0.7446
        },
        {
          'area': 'R Corner',
          'shots': 0,
          'shotsPercentile': 0.0
        },
        {
          'area': 'R Net Side',
          'shots': 2,
          'shotsPercentile': 0.8983
        },
        {
          'area': 'R Point',
          'shots': 0,
          'shotsPercentile': 0.0
        }
      ],
      'sogSummary': [
        {
          'goals': 3,
          'goalsLeagueAvg': 2.0756,
          'goalsPercentile': 0.6623,
          'locationCode': 'all',
          'shootingPctg': 0.0811,
          'shootingPctgLeagueAvg': 0.1317,
          'shootingPctgPercentile': 0.2862,
          'shots': 37,
          'shotsLeagueAvg': 15.7559,
          'shotsPercentile': 0.9567
        },
        {
          'goals': 1,
          'goalsLeagueAvg': 1.1447,
          'goalsPercentile': 0.4004,
          'locationCode': 'high',
          'shootingPctg': 0.0769,
          'shootingPctgLeagueAvg': 0.1968,
          'shootingPctgPercentile': 0.2345,
          'shots': 13,
          'shotsLeagueAvg': 5.8164,
          'shotsPercentile': 0.9091
        },
        {
          'goals': 0,
          'goalsLeagueAvg': 0.0497,
          'goalsPercentile': 0.0,
          'locationCode': 'long',
          'shootingPctg': 0.0,
          'shootingPctgLeagueAvg': 0.0322,
          'shootingPctgPercentile': 0.0,
          'shots': 0,
          'shotsLeagueAvg': 1.5443,
          'shotsPercentile': 0.0
        },
        {
          'goals': 0,
          'goalsLeagueAvg': 0.6112,
          'goalsPercentile': 0.0,
          'locationCode': 'mid',
          'shootingPctg': 0.0,
          'shootingPctgLeagueAvg': 0.1274,
          'shootingPctgPercentile': 0.0,
          'shots': 8,
          'shotsLeagueAvg': 4.7991,
          'shotsPercentile': 0.7749
        }
      ],
      'topShotSpeed': {
        'imperial': 76.57,
        'leagueAvg': {
          'imperial': 79.9318,
          'metric': 128.6378
        },
        'metric': 123.2275,
        'overlay': {
          'awayTeam': {
            'abbrev': 'VAN',
            'score': 1
          },
          'gameDate': '2025-10-11',
          'gameOutcome': {
            'lastPeriodType': 'REG'
          },
          'gameType': 2,
          'homeTeam': {
            'abbrev': 'EDM',
            'score': 3
          },
          'periodDescriptor': {
            'maxRegulationPeriods': 3,
            'number': 2,
            'periodType': 'REG'
          },
          'player': {
            'firstName': {
              'default': 'Connor'
            },
            'lastName': {
              'default': 'McDavid'
            }
          },
          'timeInPeriod': '18:32'
        },
        'percentile': 0.267
      },
      'totalDistanceSkated': {
        'imperial': 50.1427,
        'leagueAvg': {
          'imperial': 22.1913,
          'metric': 35.7118
        },
        'metric': 80.6929,
        'percentile': 1.0
      },
      'zoneTimeDetails': {
        'defensiveZoneLeagueAvg': 0.39724367,
        'defensiveZonePctg': 0.36053194,
        'defensiveZonePercentile': 0.885,
        'neutralZoneLeagueAvg': 0.1780433,
        'neutralZonePctg': 0.16722318,
        'neutralZonePercentile': 0.1075,
        'offensiveZoneLeagueAvg': 0.42471303,
        'offensiveZonePctg': 0.47224488,
        'offensiveZonePercentile': 0.9525
      }
    }
```