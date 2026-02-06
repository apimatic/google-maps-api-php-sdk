
# Directions Leg

*This model accepts additional fields of type array.*

## Structure

`DirectionsLeg`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `arrivalTime` | [`?TimeZoneTextValueObject`](../../doc/models/time-zone-text-value-object.md) | Optional | An object containing Unix time, a time zone, and its formatted text representation. | getArrivalTime(): ?TimeZoneTextValueObject | setArrivalTime(?TimeZoneTextValueObject arrivalTime): void |
| `departureTime` | [`?TimeZoneTextValueObject`](../../doc/models/time-zone-text-value-object.md) | Optional | An object containing Unix time, a time zone, and its formatted text representation. | getDepartureTime(): ?TimeZoneTextValueObject | setDepartureTime(?TimeZoneTextValueObject departureTime): void |
| `distance` | [`?TextValueObject`](../../doc/models/text-value-object.md) | Optional | An object containing a numeric value and its formatted text representation. | getDistance(): ?TextValueObject | setDistance(?TextValueObject distance): void |
| `duration` | [`?TextValueObject`](../../doc/models/text-value-object.md) | Optional | An object containing a numeric value and its formatted text representation. | getDuration(): ?TextValueObject | setDuration(?TextValueObject duration): void |
| `durationInTraffic` | [`?TextValueObject`](../../doc/models/text-value-object.md) | Optional | An object containing a numeric value and its formatted text representation. | getDurationInTraffic(): ?TextValueObject | setDurationInTraffic(?TextValueObject durationInTraffic): void |
| `endAddress` | `string` | Required | Contains the human-readable address (typically a street address) from reverse geocoding the `end_location` of this leg. This content is meant to be read as-is. Do not programmatically parse the formatted address. | getEndAddress(): string | setEndAddress(string endAddress): void |
| `endLocation` | [`LatLngLiteral`](../../doc/models/lat-lng-literal.md) | Required | An object describing a specific location with Latitude and Longitude in decimal degrees. | getEndLocation(): LatLngLiteral | setEndLocation(LatLngLiteral endLocation): void |
| `startAddress` | `string` | Required | Contains the human-readable address (typically a street address) resulting from reverse geocoding the `start_location` of this leg. This content is meant to be read as-is. Do not programmatically parse the formatted address. | getStartAddress(): string | setStartAddress(string startAddress): void |
| `startLocation` | [`LatLngLiteral`](../../doc/models/lat-lng-literal.md) | Required | An object describing a specific location with Latitude and Longitude in decimal degrees. | getStartLocation(): LatLngLiteral | setStartLocation(LatLngLiteral startLocation): void |
| `steps` | [`DirectionsStep[]`](../../doc/models/directions-step.md) | Required | An array of steps denoting information about each separate step of the leg of the journey. | getSteps(): array | setSteps(array steps): void |
| `trafficSpeedEntry` | [`DirectionsTrafficSpeedEntry[]`](../../doc/models/directions-traffic-speed-entry.md) | Required | Information about traffic speed along the leg. | getTrafficSpeedEntry(): array | setTrafficSpeedEntry(array trafficSpeedEntry): void |
| `viaWaypoint` | [`DirectionsViaWaypoint[]`](../../doc/models/directions-via-waypoint.md) | Required | The locations of via waypoints along this leg. | getViaWaypoint(): array | setViaWaypoint(array viaWaypoint): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "end_address": "end_address0",
  "end_location": {
    "lat": 207.76,
    "lng": 215.7,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "start_address": "start_address2",
  "start_location": {
    "lat": 108.44,
    "lng": 59.02,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "steps": [
    {
      "duration": {
        "text": "text6",
        "value": 224.48,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "end_location": {
        "lat": 207.76,
        "lng": 215.7,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "html_instructions": "html_instructions6",
      "polyline": {
        "points": "chnwEbderQ?XR@D?@?",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "start_location": {
        "lat": 108.44,
        "lng": 59.02,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "travel_mode": "TRANSIT",
      "distance": {
        "text": "text0",
        "value": 142.22,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "maneuver": "turn-slight-left",
      "transit_details": {
        "arrival_stop": {
          "location": {
            "lat": 205.22,
            "lng": 218.24,
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "name": "name8",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "arrival_time": {
          "text": "text4",
          "value": 165.86,
          "time_zone": "time_zone6",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "departure_stop": {
          "location": {
            "lat": 205.22,
            "lng": 218.24,
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "name": "name4",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "departure_time": {
          "text": "text0",
          "value": 77.12,
          "time_zone": "time_zone2",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "headsign": "headsign6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "steps": {
        "key1": "val1",
        "key2": "val2"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "traffic_speed_entry": [
    {
      "speed_category": "speed_category6",
      "offset_meters": 59.06,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "via_waypoint": [
    {
      "location": {
        "lat": 205.22,
        "lng": 218.24,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "step_index": 140,
      "step_interpolation": 36.54,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "arrival_time": {
    "text": "text4",
    "value": 165.86,
    "time_zone": "time_zone6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "departure_time": {
    "text": "text0",
    "value": 77.12,
    "time_zone": "time_zone2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "distance": {
    "text": "text0",
    "value": 142.22,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "duration": {
    "text": "text6",
    "value": 224.48,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "duration_in_traffic": {
    "text": "text6",
    "value": 178.58,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

