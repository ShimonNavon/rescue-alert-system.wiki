Overview

The Rescue Alert API is designed to manage users, locations, and group-based coordination for emergency response scenarios.

It enables:

* Real-time user location tracking
* Group organization of responders
* Retrieval of users and groups for dispatching

Base URL
http://<your-server>/api/
Authentication

(Define this later if not implemented yet — JWT / Token / None for now)

Endpoints
👤 User Endpoints
1. Update User Location
Method: POST
Path: /user
Description: Updates the current location of a user.

Request Body Example

{
  "user_id": 1,
  "latitude": 31.7683,
  "longitude": 35.2137
}

Response

{
  "status": "success",
  "message": "Location updated"
}

2. Get All Users Locations******
Method: GET
Path: /user/all
Description: Retrieves the current location of all users.

Response

[
  {
    "user_id": 1,
    "latitude": 31.7683,
    "longitude": 35.2137
  }
]
👥 Group Endpoints

3. Get All Groups
Method: GET
Path: /group
Description: Returns a list of all user groups.

Response

[
  {
    "group_id": 1,
    "name": "Medical Team"
  }
]

4. Get Users in a Specific Group
Method: GET
Path: /group
Description: Retrieves users belonging to a specific group.

⚠️ Note: This endpoint likely needs a query parameter (not defined yet).

Suggested Format

GET /group?group_id=1

Response

[
  {
    "user_id": 1,
    "name": "John Doe"
  }
]

5. Add User to Group
Method: POST
Path: /group
Description: Adds a user to a group.

Request Body

{
  "user_id": 1,
  "group_id": 2
}

Response

{
  "status": "success",
  "message": "User added to group"
}


--------------------------------------------------------------

⚠️ Design Notes (Important for Next Iteration)

This is where we tighten things professionally:

❗ /group is overloaded (GET all vs GET specific vs POST)

Better structure:

GET    /groups
GET    /groups/{id}
POST   /groups/{id}/users

❗ /user should probably be:

POST /users/location
GET  /users
Add:
Authentication (critical for production)
Rate limiting (security)
Validation (lat/lng bounds, user existence)