# API

Hier werden die API Aufrufe beschrieben und dokumentiert.

## GET /route-detail
Gibt alle Details zu einer Route zurück

Query Parameter:
- id: die ID der Route die zurückgegeben werden soll

Response Body:
```json
{
  "id": 17,
  "name": "Tolle Route",
  "points": [
    [
      10.1,
      17.2
    ],
    [
      42,
      120.3
    ]
  ],
  "startPoint": [
    10.1,
    17.2
  ],
  "endPoint": [
    42,
    120.3
  ],
  "distance": 12.3,
  "elevations": [
    200,
    300
  ],
  "duration": 72,
  "startCountry": "Deutschland",
  "endCountry": "Spanien",
  "sponsorPricePerKm": 100,
  "pois": [
    {
      "id": 17,
      "name": "Spannendes Monument",
      "desciption": "Dieses Monument sollte jeder gesehen haben",
      "location": [
        102.1,
        31,
        2
      ],
      "image": "s3_bucket_reference_thing"
    }
  ],
  "stories": [
    {
      "id": 1,
      "text": "Das ist der Text",
      "title": "Tolle Story",
      "media": [
        {
          "type": "image",
          "reference": "s3_bucket_reference_thing"
        },
        {
          "type": "video",
          "reference": "s3_bucket_reference_thing2"
        },
        {
          "type": "audio",
          "reference": "s3_bucket_reference_thing3"
        }
      ],
      "point": [
        15.3,
        74.8
      ],
      "creationDate": 1511349112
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

## GET /routes
Gibt eine gefilterte Liste aller Routen zurück.

Query Parameter:
- name (optional): 
- startCountry(optional):
- endCountry(optional):
- minDistance(optional):
- maxDistance(optional):
- minDuration(optional):
- maxDuration(optional):

Response Body (wenn ... mitgegeben wurde):
```json
{
    
}
```