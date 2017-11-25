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

## GET /sponsors
Gibt eine Liste aller Sponsoren zurück.

Response Body:
```json
[
  {
    "id": 1001,
    "name": "Telekom",
    "desciption": "Die Telekom ist ein führender Hersteller in Kommunikationsbereich.",
    "trackColor": "#FF0000",
    "imageSmall": "s3_bucket_reference_thing",
    "imageLarge": "s3_bucket_reference_thing"
  },
  {
    "id": 1002,
    "name": "Amazon",
    "desciption": "Amazon ist der führender Hersteller im E-Commerce!",
    "trackColor": "#FFFF00",
    "imageSmall": "s3_bucket_reference_thing",
    "imageLarge": "s3_bucket_reference_thing"
  }
]
```