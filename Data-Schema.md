# Data Schema for Pot Lucky

## Organisation

The app Pot Lucky uses for it's persistence layer the database platform Firebase. As Firebase uses JSON to hold data this requires a JSON structured approach to the data schema.  While this JSON object is in reality a series of nested objects for the purposes of this Wiki the child components will be shown separately, organized by functional area.

### Users - User meta data connected the Firebase users by userId

    "userDetails": {
        "userID": {
        "firstName": "Bilbo",
        "lastName": "Baggins"
        }
    },