# API

Hier werden die API Aufrufe beschrieben und dokumentiert.

## GET /route-detail
Gibt alle Details zu einer Route zurück

Query Parameter:
- routeId: die ID der Route die zurückgegeben werden soll

Response Body:
```json
{
   "id":1,
  "name": "Tolle Route",
   "points":[
      [
         10.1,
         17.2
      ],
      [
         42.0,
         120.3
      ]
   ],
   "startpoint":[
      10.1,
      17.2
   ],
   "endpoint":[
      42.0,
      120.3
   ],
   "distance":12.3,
   "elevations":[
      200,
      300
   ],
   "duration":72,
   "startCountry":"Deutschland",
   "endCountry":"Spanien",
   "sponsorPricePerKm":100,
   "pois":[
      {
         "id":17,
         "name":"Spannendes Monument",
         "desciption":"Dieses Monument sollte jeder gesehen haben",
         "location":[
            102.1,
            31,
            2
         ],
         "image":"s3_bucket_reference_thing"
      }
   ]
}
```

## GET /poi
Gibt eine Liste aller Points of Interest oder einen bestimmten poi zurück.

Query Parameter:
- poiId (optional): die Id eines zurückzugebenden POIs

Response Body (wenn eine poiId mitgegeben wurde):
```json
{
    "poiId": 17,
    "name": "Spannendes Monument",
    "desciption": "Dieses Monument sollte jeder gesehen haben",
    "location": [102.1, 31,2],
    "image": "s3_bucket_reference_thing"
}

```