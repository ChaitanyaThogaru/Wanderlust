# 🌍 Wanderlust — Full-Stack Vacation Rental & Property Marketplace

[![Node.js](https://img.shields.io/badge/Node.js-18.x-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.x-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Mapbox](https://img.shields.io/badge/Mapbox-GL_JS-000000?logo=mapbox&logoColor=white)](https://www.mapbox.com/)

A full-stack accommodation and travel marketplace modeled after Airbnb. Built on the **MVC (Model-View-Controller)** architectural pattern, Wanderlust enables hosts to list properties with geocoded interactive maps and cloud-hosted imagery while allowing travelers to browse, filter, and review stays securely.

🔗 **Live Demo:** [Add Render Deployment Link Here]

---

## ✨ Key Engineering Highlights

* **MVC Architecture & RESTful Routing:** Modular separation of models, controllers, middleware, and EJS views for maintainable CRUD operations across listings, reviews, and user sessions.
* **Authentication & Fine-Grained Authorization:** Implemented stateful session management (`express-session` + `connect-mongo`) and local authentication using **Passport.js**, enforcing route-level ownership checks so only property owners or review authors can edit or delete resources.
* **Geospatial Mapping Integration:** Integrated the **Mapbox Geocoding & GL JS API** to automatically convert user-entered property addresses into GeoJSON coordinates and render interactive pin markers on listing pages.
* **Cloud Media Pipeline:** Configured **Multer** with **Cloudinary** storage adapters to handle multipart image uploads, automatic optimization, and persistent cloud asset hosting.
* **Server-Side & Client-Side Schema Validation:** Built custom middleware powered by **Joi** alongside Bootstrap form validation and centralized asynchronous error-handling wrappers (`wrapAsync`) to prevent malformed payloads and unhandled rejections.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js, Express.js, REST APIs, Joi Validation |
| **Database** | MongoDB, Mongoose ODM, MongoStore (Session Persistence) |
| **Frontend** | EJS (Embedded JavaScript), EJS-Mate, Bootstrap 5, Custom CSS |
| **Auth & Security** | Passport.js (`passport-local-mongoose`), Express-Session, Connect-Flash |
| **Cloud & APIs** | Cloudinary (Image Storage), Mapbox SDK (Geocoding & Maps), Multer |
| **Deployment** | Render, MongoDB Atlas |

---

## 📂 Project Structure

```text
wanderlust/
├── controllers/        # Route handlers for listings, reviews, and users
├── models/             # Mongoose schemas (Listing, Review, User)
├── routes/             # Express routers with modular middleware chains
├── utils/              # Custom ExpressError class & wrapAsync handler
├── views/              # EJS templates, layouts, and flash partials
├── public/             # Static CSS, client-side validation & Mapbox scripts
├── cloudConfig.js      # Cloudinary & Multer storage configuration
├── schema.js           # Joi server-side validation schemas
└── app.js              # Application entry point & middleware pipeline
```

---

## 🚀 Getting Started

### Prerequisites
* Node.js (`v18+`) and npm
* MongoDB Atlas URI
* Cloudinary & Mapbox API credentials

### Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/wanderlust.git
   cd wanderlust
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the root directory:
   ```env
   ATLASDB_URL=your_mongodb_atlas_connection_string
   SECRET=your_session_secret_key
   CLOUD_NAME=your_cloudinary_cloud_name
   CLOUD_API_KEY=your_cloudinary_api_key
   CLOUD_API_SECRET=your_cloudinary_api_secret
   MAP_TOKEN=your_mapbox_public_access_token
   ```

4. **Run the application**
   ```bash
   node app.js
   ```
   Navigate to `http://localhost:8080/listings` in your browser.
