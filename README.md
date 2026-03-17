# Grade Classifier API

Classify grade based on score.

## Endpoint

### GET `/classify`

**Parameters:**
- `score` (required): Score (0-100)

**Example Request:**
```
http://localhost:3023/classify?score=85
```

**Example Response:**
```json
{
  "score": 85,
  "grade": "B",
  "category": "Good"
}
```
