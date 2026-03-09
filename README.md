# UOM

Step 1 — Install dependencies

Open terminal in VS Code.

Then run: npm install

Step 2 — Check package.json

Open package.json and check if there is something like:

"scripts": {
  "start": "node server.js"
}

If yes, run: 

npm start   OR  node server.js

Server should start like this -
Server running on http://localhost:8080
Connected to SQLite database

Step 4 — Test the API

test using: Postman (**UoM Development**)

In Postman try these:

Get all products
GET [http://localhost:3000/products](http://localhost:8080/api/products/)

Add product
POST [http://localhost:3000/products](http://localhost:8080/api/products)

Update product
PUT [http://localhost:3000/products/1](http://localhost:8080/api/products/)

Delete product
DELETE [http://localhost:3000/products/1](http://localhost:8080/api/products/delete/4)
