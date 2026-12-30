# Product Management Mobile App

A product CRUD application designed for a React Native client and an Express/MongoDB backend. The backend and mobile screenshots are included; the mobile source is a Git reference rather than a normal directory here.

## Features
- Create, list, view, update and delete products
- RESTful backend with separated routes, controllers and models
- MongoDB persistence

## Tech stack
React Native (mobile client), Node.js, Express, MongoDB and Mongoose.

## Backend setup
Start a local MongoDB instance. The current backend uses a local `productDB` database.

```bash
git clone https://github.com/Adityacodes07/Product-Management-Mobile-App.git
cd Product-Management-Mobile-App/backEnd
npm install
node server.js
```

The server listens on port 5000.

| Method | Endpoint |
| --- | --- |
| GET | /api/products |
| GET | /api/products/:id |
| POST | /api/products |
| PUT | /api/products/:id |
| DELETE | /api/products/:id |

## Mobile screenshots
[View screenshots](https://github.com/Adityacodes07/Product-Management-Mobile-App/tree/main/Screenshots). Restore the mobile client source to build the full application.

---
Built by [Aditya Kewat](https://github.com/Adityacodes07).
