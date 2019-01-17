`POST /wp-json/kkl/v1/leagues/koeln1/create_season
{
	"name": "Saison 2019",
	"start": "2018-01-29 00:00:00",
	"end": "2018-12-17 00:00:00",
	"days": [
		{"start": "2018-01-29 00:00:00", "end": "2018-02-11 23:59:00"},
		{"start": "2018-02-19 00:00:00", "end": "2018-03-04 23:59:00"},
		{"start": "2018-03-12 00:00:00", "end": "2018-03-25 23:59:00"},
		{"start": "2018-04-03 00:00:00", "end": "2018-04-15 23:59:00"},
		{"start": "2018-04-23 00:00:00", "end": "2018-05-06 23:59:00"},
		{"start": "2018-05-14 00:00:00", "end": "2018-05-27 23:59:00"},
		{"start": "2018-06-04 00:00:00", "end": "2018-06-17 23:59:00"},
		{"start": "2018-07-16 00:00:00", "end": "2018-07-29 23:59:00"},
		{"start": "2018-08-20 00:00:00", "end": "2018-09-02 23:59:00"},
		{"start": "2018-09-10 00:00:00", "end": "2018-09-23 23:59:00"},
		{"start": "2018-10-01 00:00:00", "end": "2018-10-14 23:59:00"},
		{"start": "2018-10-22 00:00:00", "end": "2018-11-04 23:59:00"},
		{"start": "2018-11-12 00:00:00", "end": "2018-11-15 23:59:00"},
		{"start": "2018-12-03 00:00:00", "end": "2018-12-16 23:59:00"}
	]
}

PUT /wp-json/kkl/v1/seasons/70/teams
[
	{
		"name": "TESTTEAM4",
		"shortName": "test4",
	},
	{
		"name": "TESTTEAM5",
		"shortName": "test5",
		"clubId": 81
	}
]

POST /wp-json/kkl/v1/gamedays/866/match
{
	"homeTeamId": 453,
	"awayTeamId": 454
}

POST /wp-json/kkl/v1/seasons/70/schedule
[
	{
		"number": 1,
		"matches": [
			{
				"home": {
					"short_name": "tes2"
				},
				"away": {
					"short_name": "test3"
				}
			}	
		]
	},
	{
		"number": 2,
		"matches": [
			{
				"home": {
					"short_name": "test4"
				},
				"away": {
					"short_name": "test5"
				}
			}	
		]
	}
]`