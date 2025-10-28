# 📚 Welcome to the MERN-PH Wiki (MILESTONE10/MODULE53)!

This wiki documents my progress through the **Programming Hero Full Stack Web Development course**.

---

## ✅ Milestone 9 Complete: Dragon News Portal

**Modules 37 - 52** are complete. The entire client-side application is built and secured using **React Router** and **Firebase Authentication**.

---

## 💻 Current Focus: Backend & API Integration (Milestone 10)

I have successfully initiated the backend with **Node.js** and **Express.js**. The project is split into two folders: `user-management-server` and `users-management-client`, establishing a true **full-stack environment**. 

### 🎯 Module 53: Getting Started with Node, Express & REST API

The goal was to create a functioning **RESTful API** and handle basic data exchange between the React client and the Express server.

#### Key Achievements & Takeaways:

* **Server Initialization:** Set up a basic Node/Express server (`index.js`) running on port `3000`. Used **Nodemon** for live development (automatic restarts).
* **CORS Handling:** Used the **`cors`** middleware to resolve **Cross-Origin Resource Sharing** issues, allowing the client (e.g., `localhost:5173`) to make requests to the server (`localhost:3000`). This is crucial when the client and server run on different ports.
* **Data Serialization (The JSON Bridge):** Implemented **`app.use(express.json())`** as middleware. This is essential for the Express server to automatically parse the incoming **JSON payload** from a POST request, converting it into a usable JavaScript object attached to `req.body`.
* **CRUD Implementation (Read & Create):**
    * **GET /users:** Fetched the initial list of users using the React **`use()` hook** in `App.jsx`, which streamlines data loading and is ideal for Vite projects.
    * **POST /users:** This endpoint successfully handles the creation of a new user. On the server, the new user is assigned a unique temporary ID (`users.length + 1`) before being pushed to the in-memory array.
* **Client-Server Synchronization:** After a successful POST request, the server returns the new user object, which is then used on the client (`Users.jsx`) to update the React state using the spread operator (`[...users, data]`). This provides a seamless, dynamic UI update without a full page reload.

#### Core Code Logic (Client-Side POST Request)

The client-side `fetch` request is crucial for sending data correctly with the necessary headers, explicitly defining the payload format:

```javascript
// Client-side POST request in Users.jsx
fetch('http://localhost:3000/users', {
    method: 'POST',
    headers: {
        // ESSENTIAL: Tells the server the data type being sent
        'content-type': 'application/json' 
    },
    // ESSENTIAL: Converts the JavaScript object to a JSON string
    body: JSON.stringify(newUser) 
})
// ... then handle the response