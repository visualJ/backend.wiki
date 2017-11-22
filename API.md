# API

Hier werden die API Aufrufe beschrieben und dokumentiert.

## GET /route-detail
Query Parameter:
- routeId: die ID der Route die zurückgegeben werden soll

Response Body:
```json
{
    "routeId": 1,
    "points": [[10.1, 17.2], [42.0, 120.3]],
    "startpoint": [10.1, 17.2],
    "endpoint": [42.0, 120.3],
    "distance": 12.3,
    "elevations": [200, 300],
    "duration": 72,
    "startCountry": "Deutschland",
    "endCountry": "Spanien",
    "sponsorPricePerKm": 100
}
```