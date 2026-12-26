<!-- AgriConnect Market | Portfolio README -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:1B5E20,45:388E3C,100:A5D6A7&text=AGRICONNECT%20MARKET&fontColor=FFFFFF&fontSize=38&fontAlignY=38&desc=CONNECTING%20FARMERS%20AND%20BUYERS&descAlignY=62&descSize=14&animation=fadeIn" width="100%" alt="AgriConnect Market banner"/>

### From farm to marketplace. Fresh connections, made simple. 🌱

A full-stack **MERN marketplace** designed to help farmers showcase agricultural products and connect with buyers through a simple online platform.

<br/>

<img src="https://img.shields.io/badge/MERN-STACK-2E7D32?style=for-the-badge" alt="MERN Stack"/>
<img src="https://img.shields.io/badge/REACT-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
<img src="https://img.shields.io/badge/TAILWIND%20CSS-STYLING-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
<img src="https://img.shields.io/badge/DOMAIN-AGRI%20TECH-8BC34A?style=for-the-badge" alt="AgriTech"/>

<br/><br/>

<a href="https://github.com/tandlesanjana/AgriConnect-Market"><img src="https://img.shields.io/badge/⌘%20VIEW-REPOSITORY-2E7D32?style=for-the-badge&logo=github&logoColor=white" alt="View repository"/></a>

</div>

---

## 🌾 About the project

What if farmers could showcase their produce online and buyers could discover it in one place?

**AgriConnect Market** is a full-stack agriculture marketplace built with the MERN stack. It provides separate experiences for farmers and buyers: farmers can create and manage product listings, while buyers can explore available produce, search by product or location, and view farmer details.

The project brings together user authentication, product management, marketplace browsing and direct farmer-buyer communication in one application.

## ✨ Key highlights

<table>
  <tr>
    <td align="center" width="25%">
      <h2>02</h2>
      <b>User roles</b>
      <br/><sub>Farmer & Buyer</sub>
    </td>
    <td align="center" width="25%">
      <h2>04</h2>
      <b>Product categories</b>
      <br/><sub>Vegetables, Fruits, Grains & Dairy</sub>
    </td>
    <td align="center" width="25%">
      <h2>₹</h2>
      <b>INR pricing</b>
      <br/><sub>Product price display</sub>
    </td>
    <td align="center" width="25%">
      <h2>JWT</h2>
      <b>Authentication</b>
      <br/><sub>Token-based access</sub>
    </td>
  </tr>
</table>

## 🖥️ Application preview

<div align="center">

<!-- Add application screenshots to an assets/ folder and embed them here. -->

<sub>Application screenshots can be added here to showcase the home page, marketplace and farmer dashboard.</sub>

</div>

## 🔎 Features

| Feature | What it does |
|---|---|
| 👩‍🌾 **Farmer dashboard** | Allows farmers to add product listings, view their listings and remove products. |
| 🛒 **Marketplace** | Displays available agricultural products for buyers to explore. |
| 🔍 **Search & category filters** | Helps buyers search by product name or location and filter by product category. |
| 👤 **User accounts** | Supports farmer and buyer registration and login. |
| 🔐 **Authentication** | Uses JSON Web Tokens (JWT) for authenticated requests. |
| 💰 **Product information** | Displays product price, quantity, category, location and farmer UPI details. |
| ✉️ **Contact options** | Provides ways for buyers to get in touch with farmers. |

## 🔄 How it works

1. **Create an account** — Register as a farmer or buyer.
2. **List farm products** — Farmers add product details such as title, description, category, price, quantity, location and UPI ID.
3. **Explore the marketplace** — Buyers browse available listings.
4. **Search and filter** — Narrow listings by product name, location or category.
5. **Connect with farmers** — View product and farmer details and use the available contact option.

## 🧰 Tools & technologies

<div align="center">

<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/>
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express"/>
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"/>
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/>
<img src="https://img.shields.io/badge/Axios-5A29E4?style=flat-square" alt="Axios"/>
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT"/>

</div>

| Technology | Purpose |
|---|---|
| **React.js** | Building the user interface |
| **Tailwind CSS** | Styling and responsive layouts |
| **Node.js** | Server-side JavaScript runtime |
| **Express.js** | Backend routes and API development |
| **MongoDB & Mongoose** | Data modelling and database operations |
| **JWT & bcryptjs** | Authentication and password handling |
| **Axios** | Connecting the frontend to backend APIs |
| **Vite** | Frontend development and build tooling |

## ⚙️ Getting started

### Prerequisites

- Node.js and npm
- A code editor such as Visual Studio Code

### 1. Clone the repository

```bash
git clone https://github.com/tandlesanjana/AgriConnect-Market.git
cd AgriConnect-Market
```

### 2. Install dependencies

Run this command from the project root:

```bash
npm run install-all
```

### 3. Configure environment variables

Create a `.env` file inside the `server` directory:

```env
PORT=5000
JWT_SECRET=your_secret_key
```

Use a private, strong value for `JWT_SECRET`. Do not commit your real `.env` file or secrets to GitHub.

### 4. Start the backend

In one terminal, from the project root:

```bash
npm run server
```

### 5. Start the frontend

In a second terminal, from the project root:

```bash
npm run client
```

The frontend is configured to send API requests to `http://localhost:5000/api`.

> **Development note:** The current server configuration starts an in-memory MongoDB instance. Data stored in this development database is temporary and may not persist after the server stops.

## 📂 Repository structure

```text
AgriConnect-Market/
├── client/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── context/
│       ├── pages/
│       └── services/
├── server/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
├── package.json
└── README.md
```

## 🚀 Skills demonstrated

**React.js** · **Node.js** · **Express.js** · **MongoDB** · **REST API Integration** · **JWT Authentication** · **CRUD Operations** · **Tailwind CSS** · **Full-Stack Development** · **Team Collaboration**

## 👥 Project information

- **Project:** AgriConnect Market
- **Project type:** Team project
- **Domain:** Agriculture Technology
- **Architecture:** MERN Stack

---

<div align="center">

### Thanks for visiting! 💚

*Built as a full-stack web development project.*

**[View AgriConnect Market on GitHub](https://github.com/tandlesanjana/AgriConnect-Market)**

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&section=footer&color=0:A5D6A7,50:388E3C,100:1B5E20" width="100%" alt="AgriConnect green footer"/>

</div>
