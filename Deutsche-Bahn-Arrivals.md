Example using Deutsche Bahn public timetable API to show train arrivals:

## Configuration

URL: https://bahnql.herokuapp.com/graphql

## Table with train number and platform

Query:

```
{
  station:stationWithEvaId(evaId: 8000105) {
    timetable {
      nextArrivals {
        Time:time
        trainNumber
        platform
      }
    }
  }
}
```

Data path: `station.timetable.nextArrivals`


## Annotations

Query and datapath same as above
Title: `$field_trainNumber`
Text: `Platform $field_platform`

## Screenshot

![image](https://user-images.githubusercontent.com/1627510/79922239-3c4d0f80-83f9-11ea-96b0-e53c1a30b5f8.png)
