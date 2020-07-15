# Contest Scoring

A contest can be configured with a dynamic scoring system in which one or more scores are calculated per contender. Each score is calculated based on the current point values for the boulder problems and some additional constraints such are the number of problems to count. A contender placement is calculated for each score within the contenders competition class.

## Problem

A problem holds a point value and an optional flash bonus. Both the point value and the flash bonus can be marked as "shared" meaning that the effective point value will be calculated as the initial value by the number of ascents.

Point values are rounded down to the closest integer but can never go below 1 point.

### Example

A problem is initially worthed 1000 points. When contender X ticks the problem he or she is revarded 1000 points. When contender Y later ticks the same problem he or she is revarded 500 points and 500 points is reduced from contender X's score. When contender Z ticks the problem it will be worthed 333 points.

## Scoring Constraints

A scoring constraint determines if the point value for a problem should be added to the score.

| Constraint | Description |
|------------|-------------|
| `top(x)` | Problem is one of the top x problems ordered by point value. |
| `flash()` | Problem was flashed, i.e. count only flashes. |

## Scoring Properties

Other properties affects the presentation of the scores on the scorecard and the scoreboard.

| Properties | Optional | Description |
|------------|----------|-------------|
| ``description` | No | Short description like "Qualifying" that is rendered on scorecard.
| `qualifyingPlacement` | Yes | Minimum placement for a contender to be included on scoreboard, e.g. 5.
| `scoreboardHeader` | No | Short header to be shown above the contenders on the scoreboard.
| `layoutWeight` | No | Used for sorting scores.

## JSON

The scorings for each contender are retrieved as a list:

```json
[
 {
   "scoringId": 250,
   "placement": 12,
   "score": 150,
   "onScoreboard": false,
 },
 {
    "scoringId": 251,
    "placement": 2,
    "score": 1650,
    "onScoreboard": true,
 }
]
```

Scoring rules are attached to the contest object as a list:

```json
[
 {
   "id": 250,
   "description": "Qualifying",
   "qualifyingPlacement": 5,
   "scoreboardHeader": "Finalists",
   "layoutWeight": 1,
   "constraints": [
      "top(10)"
   ]
  },
  {
   "id": 250,
   "description": "Total",
   "qualifyingPlacement": null,
   "scoreboardHeader": "Total",
   "layoutWeight": 2,
   "constraints": null
  }
]
 
