## Railway Modelling Directory

This repo contains the source data for railwaymodellingdirectory.com

### Structure

The top level folders represent the geo that the data is for, initially just UK, but can expand as needed.

Within the geo path, `events.json` is a JSON array of events.

Each item of the array represents a single event and is structured as

```json
  {
    "name": "The event name",
    "organizer": "The event organizer",
    "startDate": "Start date of the event in YYYY-MM-DD format",
    "endDate": "End date of the event in YYYY-MM-DD format",
    "venue": "The venue the event is being held at",
    "address": "The postal address of the event",
    "county": "The county of the event",
    "layouts": "The number of layouts attending, eg 5, or 10+",
    "traders": "The number of traders attending, eg 5, or 10+",
    "features": ["Event features, eg Club Stand, Modelling Demonstrations"],
    "amenities": ["Venue amenities, eg Wheelchair Accessible, Free Parking, Refreshments"],
    "specialFeatures": ["Notable extras for this event, eg demonstrations or attractions beyond layouts and traders"],
    "description": "Description of the event",
    "latLng": "The latlng coordinates of the event, as \"latitude, longitude\"",
    "url": "Webpage for the event",
    "entry": {
      "adult": "Adult admission price, eg \"£10.00\", or null if not known",
      "children": "Child admission price, eg \"£5.00\" or \"Free\", or null if not known",
      "family": "Family ticket price or terms, eg \"£25.00\" or \"Accompanied children under 16: Free\", or null if not known"
    }
  }
```

Fields with no verified value should be left empty (or `null` inside `entry`) rather than guessed.
