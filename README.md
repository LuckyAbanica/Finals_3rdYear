# Abanica REST API

A REST API built with Node.js, Express, and Firebase Cloud Firestore. The application provides read-only endpoints for retrieving movie records stored in the Firestore `movies` collection.

> **Implementation note:** The current source code implements two movie retrieval endpoints (`GET /api/movies` and `GET /api/movies/:id`). Create, update, and delete endpoints are not currently implemented.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Installation and Setup](#installation-and-setup)
- [Firebase Configuration](#firebase-configuration)
- [Running the API](#running-the-api)
- [API Base URL](#api-base-url)
- [API Endpoints](#api-endpoints)
- [HTTP Methods and Status Codes](#http-methods-and-status-codes)
- [Authentication and Security](#authentication-and-security)
- [Testing the API](#testing-the-api)
- [Troubleshooting](#troubleshooting)
- [Project Limitations](#project-limitations)
- [Author](#author)

---

## Project Overview

The Abanica REST API is a backend application developed using Express.js. It connects to Firebase Firestore through the Firebase Admin SDK and exposes movie data through HTTP endpoints.

The API separates its responsibilities into different files:

- **Server:** initializes Express, enables middleware, and registers the movie routes.
- **Routes:** define the URLs and connect them to controller functions.
- **Controllers:** handle requests, retrieve movie documents from Firestore, and return JSON responses.
- **Firebase configuration:** initializes Firebase Admin and provides the Firestore database connection.

The API currently supports:

1. Retrieving all movie records.
2. Retrieving one movie record using its Firestore document ID.

---

## Technologies Used

| Technology / Package | Purpose |
| :--- | :--- |
| Node.js | JavaScript runtime used to run the backend application. |
| Express.js | Web framework used to create the REST API and define routes. |
| Firebase Admin SDK | Allows the server to access Firebase services securely. |
| Cloud Firestore | NoSQL cloud database used to store movie records. |
| CORS | Allows requests from permitted browser-based origins. |
| `express.json()` | Middleware that parses incoming JSON request bodies. |

### Main Dependencies

The project's `package.json` lists these dependencies:

- `express`
- `cors`
- `firebase-admin`

---

## Project Structure

```text
Abanica_REST_API/
│
├── configuration/
│   └── firebaseConfig.js
│
├── controllers/
│   └── movieController.js
│
├── credentials/
│   └── serviceAccountKey.json
│
├── routes/
│   └── movieRoutes.js
│
├── node_modules/
│
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── testFirestore.js
```

### File Descriptions

| File / Folder | Description |
| :--- | :--- |
| `configuration/firebaseConfig.js` | Initializes Firebase Admin using a service account credential and exports the Firestore database connection. |
| `controllers/movieController.js` | Contains the functions for retrieving all movies and retrieving a movie by document ID. |
| `routes/movieRoutes.js` | Defines the movie API routes and connects each route to its controller function. |
| `credentials/serviceAccountKey.json` | Firebase service account credential used by the Admin SDK. This file is private and must not be committed to GitHub. |
| `server.js` | Creates the Express application, configures middleware, defines the root route, registers movie routes, and starts the server. |
| `testFirestore.js` | Tests the Firestore connection by attempting to list the database collections. |
| `.gitignore` | Excludes files and folders such as `node_modules`, `.env`, and `credentials` from Git tracking. |
| `package.json` | Contains project metadata and dependency declarations. |
| `package-lock.json` | Records the exact dependency versions installed by npm. |

---

## Requirements

Before setting up the project, install:

1. **Node.js and npm** — npm is included with Node.js.
2. **Firebase project** — a Firebase project with Cloud Firestore enabled.
3. **Firebase service account key** — a private JSON credential generated for the Firebase project.
4. **Code editor** — Visual Studio Code or another editor.
5. **API testing tool** — a browser, Postman, or another HTTP client.

---

## Installation and Setup

### 1. Download or Clone the Project

Open a terminal and navigate to the project directory:

```bash
cd Abanica_REST_API
```

If the project is hosted on GitHub, clone it using the repository URL:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Abanica_REST_API
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with the actual repository URL.

### 2. Install Dependencies

Run:

```bash
npm install
```

This installs the packages listed in `package.json`.

### 3. Configure Firebase Credentials

The current application expects the Firebase service account JSON file at:

`credentials/serviceAccountKey.json`

Place your own service account key at that location. Do not use another person's credential or upload this file to a public repository.

See [Firebase Configuration](#firebase-configuration) for more information.

### 4. Check the Firestore Database

In the Firebase Console:

1. Open your Firebase project.
2. Go to **Build → Firestore Database**.
3. Make sure Firestore has been created and enabled.
4. Create or populate a collection named `movies`.
5. Add movie documents to the collection.

The current API reads the `movies` collection. The source code does not define or enforce a fixed set of movie fields; it returns the fields stored in each Firestore document.

---

## Firebase Configuration

The file `configuration/firebaseConfig.js` performs these tasks:

1. Imports `initializeApp` and `cert` from `firebase-admin/app`.
2. Imports `getFirestore` from `firebase-admin/firestore`.
3. Loads the service account JSON file.
4. Initializes the Firebase Admin application with the credential.
5. Gets the Firestore database instance.
6. Exports the database connection for use by the controllers and test file.

The current implementation loads credentials from a local JSON file. An environment-variable-based credential setup is not implemented in the supplied source code.

> **Security recommendation:** Keep service account credentials outside version control. For deployment, use the hosting platform's secret manager or another secure credential-injection method. If a real service account key was ever committed to a public repository or shared unintentionally, revoke or rotate that key in Google Cloud/Firebase and replace it with a new protected credential.

---

## Running the API

From the project directory, run:

```bash
node server.js
```

The server is configured to listen on port `3000`. When it starts successfully, the terminal displays:

```text
Server running at http://localhost:3000
```

Open the following URL to check the server:

`http://localhost:3000`

Expected response:

```json
{
  "message": "SIA101 REST API Server is running!",
  "status": "Online"
}
```

The supplied `package.json` does not currently define a `start` script. Use `node server.js` unless you add a `start` script to `package.json`.

---

## API Base URL

For local development:

`http://localhost:3000`

Movie API route prefix:

`http://localhost:3000/api/movies`

---

## API Endpoints

### 1. Get All Movies

Retrieves every document from the Firestore `movies` collection.

| Property | Value |
| :--- | :--- |
| Endpoint | `/api/movies` |
| HTTP Method | `GET` |
| Full URL | `http://localhost:3000/api/movies` |
| Request Body | None |
| Authentication | No API authentication middleware is implemented in the supplied code. |
| Success Status | `200 OK` |
| Error Status | `500 Internal Server Error` |

**Sample request**

```http
GET http://localhost:3000/api/movies
```

**Sample successful response**

```json
[
  {
    "id": "firestore-document-id-1",
    "title": "Example Movie",
    "releaseYear": 2024
  },
  {
    "id": "firestore-document-id-2",
    "title": "Another Example",
    "releaseYear": 2023
  }
]
```

The sample movie names and fields above are illustrative only. The actual response depends on the documents saved in the Firestore `movies` collection. Each returned object includes the Firestore document ID as `id`.

**Possible error response**

```json
{
  "message": "Error retrieving movies",
  "error": "Error details"
}
```

### 2. Get a Movie by ID

Retrieves one movie document using its Firestore document ID.

| Property | Value |
| :--- | :--- |
| Endpoint | `/api/movies/:id` |
| HTTP Method | `GET` |
| Full URL | `http://localhost:3000/api/movies/{id}` |
| URL Parameter | `id` — the Firestore document ID |
| Request Body | None |
| Authentication | No API authentication middleware is implemented in the supplied code. |
| Success Status | `200 OK` |
| Not Found Status | `404 Not Found` |
| Error Status | `500 Internal Server Error` |

**Sample request**

Replace `firestore-document-id-1` with an actual document ID from your Firestore database.

```http
GET http://localhost:3000/api/movies/firestore-document-id-1
```

**Sample successful response**

```json
{
  "id": "firestore-document-id-1",
  "title": "Example Movie",
  "releaseYear": 2024
}
```

The sample fields are illustrative. The API returns the fields stored in the requested Firestore document, together with its document ID.

**Movie not found response**

If the requested document ID does not exist, the API returns:

```json
{
  "message": "Movie not found"
}
```

HTTP status: `404 Not Found`.

**Possible server error response**

```json
{
  "message": "Error retrieving movie",
  "error": "Error details"
}
```

### 3. API Root / Server Status

Checks whether the Express server is running.

| Property | Value |
| :--- | :--- |
| Endpoint | `/` |
| HTTP Method | `GET` |
| Full URL | `http://localhost:3000/` |
| Request Body | None |
| Success Status | `200 OK` |

**Sample request**

```http
GET http://localhost:3000/
```

**Sample response**

```json
{
  "message": "SIA101 REST API Server is running!",
  "status": "Online"
}
```

---

## HTTP Methods and Status Codes

### HTTP Methods Used

| Method | Purpose | Current Implementation |
| :--- | :--- | :--- |
| `GET` | Retrieves data from the server. | Implemented for the root route, all movies, and one movie by ID. |
| `POST` | Creates a new resource. | Not implemented. |
| `PUT` | Replaces an existing resource. | Not implemented. |
| `PATCH` | Updates part of an existing resource. | Not implemented. |
| `DELETE` | Removes a resource. | Not implemented. |

### HTTP Status Codes Used

| Status Code | Meaning | When It Is Returned |
| :--- | :--- | :--- |
| `200 OK` | The request was successful. | Server status, all movies, or a specific movie was returned successfully. |
| `404 Not Found` | The requested resource does not exist. | The requested movie document ID was not found. |
| `500 Internal Server Error` | An unexpected server-side error occurred. | An error happened while retrieving movie data from Firestore. |

---

## Authentication and Security

### API Authentication

The supplied API code does not implement client authentication or authorization. There is no login endpoint, API key validation, bearer-token middleware, or Firebase ID-token verification in the provided source files.

The Firebase service account credential is used by the server to connect to Firestore. It is not an authentication mechanism for API clients.

Therefore, the current movie `GET` endpoints do not require clients to provide an authentication token.

### Security Practices

- Never commit `credentials/serviceAccountKey.json` to GitHub.
- Keep `node_modules/` out of the repository; users can recreate it with `npm install`.
- Keep private keys and other secrets out of source code and screenshots.
- Use HTTPS when deploying the API publicly.
- Configure CORS with specific trusted origins before production deployment; the current code enables CORS without an origin restriction.
- Consider adding authentication and authorization before exposing private movie data.
- Return safe error messages in production rather than exposing internal error details.

The `.gitignore` file already lists `node_modules/`, `.env`, `credentials/`, and `serviceAccountKey.json` as ignored paths. Verify that the credential has not already been tracked by Git; `.gitignore` does not automatically remove a file that was committed previously.

---

## Testing the API

You can test the endpoints using a browser or Postman.

### Test 1: Check the Server

1. Start the server using `node server.js`.
2. Open `http://localhost:3000/`.
3. Confirm that the response reports the server as online.

### Test 2: Retrieve All Movies

1. Open Postman.
2. Create a new HTTP request.
3. Select the `GET` method.
4. Enter `http://localhost:3000/api/movies`.
5. Click **Send**.
6. Check that the response contains the movie documents stored in Firestore.

### Test 3: Retrieve One Movie

1. Open the Firestore `movies` collection.
2. Copy the document ID of an existing movie.
3. In Postman, select the `GET` method.
4. Enter `http://localhost:3000/api/movies/YOUR_DOCUMENT_ID`.
5. Replace `YOUR_DOCUMENT_ID` with the copied ID.
6. Click **Send**.
7. Confirm that the matching movie is returned.

### Test 4: Check a Non-Existing Movie

1. Send a `GET` request to `/api/movies/invalid-id`.
2. Confirm that the response status is `404 Not Found` if no document has that ID.
3. Confirm that the response message is `Movie not found`.

### Test 5: Check the Firestore Connection

Run the supplied connection test:

```bash
node testFirestore.js
```

If the connection succeeds, the terminal displays:

```text
Successfully connected to Firestore!
Collections found:
```

It then lists the collection IDs returned by Firestore. If the connection fails, check the service account credential, Firebase project, and Firestore access.

---

## Troubleshooting

| Problem | Possible Cause | Suggested Solution |
| :--- | :--- | :--- |
| Cannot find module | Dependencies have not been installed. | Run `npm install` in the project directory. |
| Firebase credential file not found | The service account JSON file is missing or in the wrong location. | Verify `credentials/serviceAccountKey.json` exists and the path matches the configuration file. |
| Firestore connection failed | The credential is invalid, access is unavailable, or Firestore is not configured. | Check the Firebase project, service account, and Firestore setup. |
| Port 3000 is already in use | Another application is using port 3000. | Stop the other application or change the `PORT` value in `server.js`. |
| 404 Movie not found | The supplied ID does not match a document in the `movies` collection. | Copy the exact document ID from Firestore. |
| Empty movie list | The `movies` collection has no documents. | Add movie documents to the collection in Firebase Console. |

---

## Project Limitations

Based on the supplied source code:

- The API currently supports retrieving movies only.
- No endpoint for creating, editing, or deleting movies is present.
- No client authentication or authorization is implemented.
- The movie document fields are not formally validated by the API.
- The server uses a fixed port of `3000`.
- The `package.json` does not include a `start` script.
- CORS is enabled without an origin allowlist.

These limitations describe the current project and should not be interpreted as completed features.

---
# Parameters and Collections Documentation

## Parameters

### 1. Path Parameters

Path parameters are dynamic segments inside the request URL used to target a specific collection or document ID.

| Parameter | Where It Appears | Type / Format | Description | Example |
| :--- | :--- | :--- | :--- | :--- |
| `:collection` | `/api/:collection` and `/api/:collection/:id` | String (must match an allowed Firestore collection name) | Selects the target Cloud Firestore collection (`movies`, `actors`, `directors`, `genres`, `movieActors`, `reviews`, or `users`). | `GET http://localhost:3000/api/movies` |
| `:id` | `/api/:collection/:id` | String (numeric document ID such as `"1"`, `"2"`, `"3"`) | Targets a specific document inside `:collection` for reading (`GET`), full update (`PUT`), partial update (`PATCH`), or deletion (`DELETE`). | `GET http://localhost:3000/api/movies/1` |

#### Path Parameter Behavior
- **Unsupported `:collection`:** Returns `404 Not Found` if `:collection` is not one of the seven allowed collections.
- **Missing `:id` document:** Returns `404 Not Found` on `GET`, `PUT`, `PATCH`, or `DELETE` if no document with that ID exists in `:collection`.

---

### 2. Query Parameters

Query parameters are optional `key=value` pairs appended after `?` on `GET /api/:collection` requests to filter records.

| Query Parameter | Example URL | Target Collection | Filter Purpose |
| :--- | :--- | :--- | :--- |
| `getOscar` | `GET http://localhost:3000/api/movies?getOscar=true` | `movies` | Filters movies by Oscar status (`true` / `false`) |
| `releaseDate` | `GET http://localhost:3000/api/movies?releaseDate=2024` | `movies` | Filters movies by release year or date |
| `genreId` | `GET http://localhost:3000/api/movies?genreId=1` | `movies` | Filters movies by genre ID |
| `directorId` | `GET http://localhost:3000/api/movies?directorId=1` | `movies` | Filters movies by director ID |
| `movieId` | `GET http://localhost:3000/api/reviews?movieId=1` | `reviews`, `movieActors` | Filters reviews or cast links belonging to a specific movie |
| `actorId` | `GET http://localhost:3000/api/movieActors?actorId=2` | `movieActors` | Filters cast links by actor ID |
| `rating` | `GET http://localhost:3000/api/reviews?rating=5` | `reviews` | Filters reviews by rating score |
| `nationality` | `GET http://localhost:3000/api/actors?nationality=Filipino` | `actors`, `directors` | Filters people by nationality |

---

## Firestore Collections

Cloud Firestore stores data across seven collections using sequential numeric string document IDs (`"1"`, `"2"`, `"3"`, ...).

| Collection | Base Endpoint | Document ID | Key Fields & Types |
| :--- | :--- | :--- | :--- |
| **`movies`** | `/api/movies` | `"1"`, `"2"`, ... | `movieId` (number), `title` (string), `releaseDate` (number \| null), `getOscar` (boolean), `genreId` (any \| null), `directorId` (any \| null), `posterData` (string) |
| **`actors`** | `/api/actors` | `"1"`, `"2"`, ... | `actorId` (number), `firstName` (string), `lastName` (string), `birthyear` (number \| null), `nationality` (string) |
| **`directors`** | `/api/directors` | `"1"`, `"2"`, ... | `directorId` (number), `firstName` (string), `lastName` (string), `birthyear` (number \| null), `nationality` (string) |
| **`genres`** | `/api/genres` | `"1"`, `"2"`, ... | `genreId` (number), `genreName` (string), `description` (string) |
| **`movieActors`** | `/api/movieActors` | `"1"`, `"2"`, ... | `movieActorId` (number), `movieId` (number), `actorId` (number), `characterName` (string) |
| **`reviews`** | `/api/reviews` | `"1"`, `"2"`, ... | `reviewId` (number), `movieId` (number), `reviewerName` (string), `rating` (number), `comment` (string), `reviewDate` (string) |
| **`users`** | `/api/users` | `"1"`, `"2"`, ... | `userId` (number), `uid` (string), `displayName` (string), `email` (string), `authMethod` (string), `updatedAt` (timestamp) |

### Collection Summary
- **`movies`:** Film records, release year, Oscar status, genre/director links, and poster data.
- **`actors`:** Actor profiles including name, birth year, and nationality.
- **`directors`:** Director profiles including name, birth year, and nationality.
- **`genres`:** Genre categories and descriptions.
- **`movieActors`:** Maps `movieId` and `actorId` with `characterName`.
- **`reviews`:** Audience ratings, comments, reviewer names, and review dates linked to `movieId`.
- **`users`:** User profile and authentication metadata with a server timestamp.
- 
## Author

- **Project:** Abanica REST API
- **Course:** SIA101
- **Backend:** Node.js and Express.js
- **Database:** Firebase Cloud Firestore
