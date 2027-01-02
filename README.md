<!-- AgriConnect Market | Project README -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=190&color=0:0B1220,55:1E293B,100:0F766E&text=AGRICONNECT%20MARKET&fontColor=FFFFFF&fontSize=38&fontAlignY=42&desc=A%20FULL-STACK%20MARKETPLACE%20PLATFORM&descAlignY=66&descSize=13&animation=fadeIn" width="100%" alt="AgriConnect Market banner"/>

### A direct digital connection between producers and buyers.

A MERN-stack marketplace where sellers can manage product listings and buyers can discover available products, compare details and connect with sellers.

<br/>

<img src="https://img.shields.io/badge/STACK-MERN-0F766E?style=for-the-badge" alt="MERN stack"/>
<img src="https://img.shields.io/badge/FRONTEND-REACT_19-334155?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19"/>
<img src="https://img.shields.io/badge/BACKEND-NODE.JS-334155?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E" alt="Node.js"/>
<img src="https://img.shields.io/badge/DATABASE-MONGODB-334155?style=for-the-badge&logo=mongodb&logoColor=47A248" alt="MongoDB"/>

<br/><br/>

<a href="https://github.com/tandlesanjana/AgriConnect-Market"><img src="https://img.shields.io/badge/VIEW_REPOSITORY-0F766E?style=for-the-badge&logo=github&logoColor=white" alt="View repository"/></a>

</div>

---

## Overview

**AgriConnect Market** is a full-stack marketplace application built to make product discovery and seller-buyer communication more accessible through a single platform.

The application supports two user roles:

- **Farmers / Sellers** can register, create product listings and manage the products they have added.
- **Buyers** can browse available listings, search and filter products, review listing details and find seller contact information.

The project brings together authentication, product management and marketplace browsing in a single MERN application.

## Core capabilities

| Module | Functionality |
|---|---|
| User accounts | Registration and login for farmer and buyer roles |
| Seller dashboard | Add, view and remove product listings |
| Product marketplace | Browse available product listings |
| Search and filters | Find products by name, location and category |
| Listing details | View price, quantity, category, location and seller information |
| Seller contact | View available contact options and UPI details |
| Authentication | Token-based authentication using JWT |

## User flow

<div align="center">

<table>
<tr>
<td align="center" width="25%"><strong>01</strong><br/>Create an account</td>
<td align="center" width="25%"><strong>02</strong><br/>Publish a listing</td>
<td align="center" width="25%"><strong>03</strong><br/>Discover products</td>
<td align="center" width="25%"><strong>04</strong><br/>Connect with sellers</td>
</tr>
</table>

</div>

1. Register and sign in as a farmer or buyer.
2. Sellers add product information, including description, category, price, quantity, location and UPI ID.
3. Buyers explore the marketplace and browse available listings.
4. Buyers use search and category filters to narrow their results.
5. Buyers review listing information and use the available contact option to connect with sellers.

## Technology stack

<div align="center">

<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
<img src="https://img.shields.io/badge/Node.js-20232A?style=flat-square&logo=nodedotjs&logoColor=5FA04E" alt="Node.js"/>
<img src="https://img.shields.io/badge/Express-20232A?style=flat-square&logo=express&logoColor=white" alt="Express"/>
<img src="https://img.shields.io/badge/MongoDB-20232A?style=flat-square&logo=mongodb&logoColor=47A248" alt="MongoDB"/>
<img src="https://img.shields.io/badge/Tailwind_CSS-20232A?style=flat-square&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS"/>
<img src="https://img.shields.io/badge/Vite-20232A?style=flat-square&logo=vite&logoColor=646CFF" alt="Vite"/>
<img src="https://img.shields.io/badge/Axios-20232A?style=flat-square&logo=axios&logoColor=5A29E4" alt="Axios"/>
<img src="https://img.shields.io/badge/JWT-20232A?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT"/>

</div>

| Technology | Role |
|---|---|
| React 19 | Frontend user interface |
| Tailwind CSS | Styling and responsive layouts |
| Node.js | Backend JavaScript runtime |
| Express 5 | Server and REST API routes |
| MongoDB & Mongoose | Data modelling and database operations |
| JWT & bcryptjs | Authentication and password hashing |
| Axios | Frontend-to-backend API requests |
| Vite | Frontend development and build tooling |

## Project structure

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

## Run locally

### Prerequisites

- Node.js
- npm

### 1. Clone the repository

```bash
git clone https://github.com/tandlesanjana/AgriConnect-Market.git
cd AgriConnect-Market
```

### 2. Install dependencies

Run from the project root:

```bash
npm run install-all
```

### 3. Configure environment variables

Create a `.env` file inside the `server` directory:

```env
PORT=5000
JWT_SECRET=your_secret_key
```

Use a strong private value for `JWT_SECRET`. Do not commit real credentials or environment files to the repository.

### 4. Start the backend

Open a terminal at the project root:

```bash
npm run server
```

### 5. Start the frontend

Open a second terminal at the project root:

```bash
npm run client
```

The frontend is configured to send API requests to `http://localhost:5000/api`.

> **Development environment:** The current server starts an in-memory MongoDB instance using `mongodb-memory-server`. Data stored in this database is temporary and is not intended for persistent production storage.

## Project details

| | |
|---|---|
| Project | AgriConnect Market |
| Type | Academic team project |
| Architecture | MERN stack |
| Domain | Agriculture marketplace |
| Repository | [tandlesanjana/AgriConnect-Market](https://github.com/tandlesanjana/AgriConnect-Market) |

## Skills and concepts

React.js · Node.js · Express.js · MongoDB · REST API integration · JWT authentication · CRUD operations · Tailwind CSS · Full-stack application development · Team collaboration

---

<div align="center">

**AgriConnect Market**

*A marketplace experience built around product discovery and direct connections.*

[Explore the repository](https://github.com/tandlesanjana/AgriConnect-Market)

<img src="https://capsule-render.vercel.app/api?type=rect&height=70&section=footer&color=0:0F766E,100:0B1220" width="100%" alt="Dark teal footer"/>

</div>
