# CodeRower Full Stack Assignment

This repository contains the solution for the **Full-Stack Software Developer Trainee / Fresher Assignment** provided by **CodeRower Software Pvt Ltd**.

The project is divided into two independent parts:

* Backend (Node.js + Express + MongoDB)
* Frontend (React.js)

Both parts communicate using **REST APIs**.

---

## Tech Stack

**Backend**

* Node.js
* Express.js
* MongoDB (MongoDB Atlas)
* Mongoose

**Frontend**

* React.js
* Axios
* React Router DOM

---

## Project Structure

```
CodeRower
│
├── backend
│   ├── .env
│   ├── node_modules
│   ├── package.json
│   ├── server.js
│   ├── models
│   │   └── Configuration.js
│   └── routes
│       └── configurationRoutes.js
│
├── frontend
│   ├── node_modules
│   ├── package.json
│   ├── public
│   └── src
│       ├── pages
│       │   ├── FetchConfig.js
│       │   └── UpdateRemark.js
│       ├── App.js
│       └── index.js
│
└── .gitignore
```

---

## Backend Setup

### 1. Navigate to backend folder

```
cd backend
```

### 2. Install dependencies

```
npm install
```

### 3. Configure environment variables

Create a `.env` file inside the `backend` folder:

```
PORT=8080
MONGO_URI=mongodb+srv://<username>:<password>@<cluster-url>/CodeRower
```

### 4. Start backend server

```
npx nodemon server.js
```

Backend will run on:

```
http://localhost:8080
```

---

## Backend APIs

### GET Configuration

```
GET /api/configurations/:id
```

**Example:**

```
GET http://localhost:8080/api/configurations/qwertyuiop
```

**Response:**

```
[
  ["sym1", "sym2", "sym3"],
  ["sym4", "sym6", "sym8"],
  ["sym5", "sym1", "sym0"]
]
```

---

### Update Remark

```
PUT /api/configurations/:id
```

**Request Body:**

```
{
  "remark": "I am done with task"
}
```

**Response:**

```
{
  "message": "success"
}
```

---

## Frontend Setup

### 1. Navigate to frontend folder

```
cd frontend
```

### 2. Install dependencies

```
npm install
```

### 3. Start frontend server

```
npm start
```

Frontend will run on:

```
http://localhost:3000
```

---

## Frontend Features

### Fetch Configuration Page

* Input field to enter `configId`
* Calls GET API
* Displays the 2D array result

### Update Remark Page

* Input field for `configId`
* Text area for `remark`
* Calls PUT API to update remark

---

## Notes

* `node_modules` and `.env` are excluded using `.gitignore`
* Backend and frontend are kept separate for clean architecture
* REST principles are followed for API design

---

## Author

**Shrey Vichare**

---

## Submission

This project is submitted as part of the CodeRower Full Stack Assignment.
