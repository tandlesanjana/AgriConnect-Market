<!-- AgriConnect Market | README -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:355E3B,45:6B8E23,100:D6A84F&height=230&section=header&text=AgriConnect%20Market&fontSize=46&fontColor=FFF8E7&fontAlignY=40&desc=Growing%20connections.%20Bringing%20markets%20closer.&descSize=16&descAlignY=62&animation=fadeIn" width="100%" alt="AgriConnect Market — Growing connections, bringing markets closer"/>

### 🌾 From the field to the marketplace.

A MERN-stack agriculture marketplace that helps farmers list their products and gives buyers a simple way to discover products and connect with sellers.

<br/>

<img src="https://img.shields.io/badge/MERN-Full%20Stack-355E3B?style=for-the-badge" alt="MERN full stack"/>
<img src="https://img.shields.io/badge/React-19-557C55?style=for-the-badge&logo=react&logoColor=white" alt="React 19"/>
<img src="https://img.shields.io/badge/Node.js-Backend-6B8E23?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
<img src="https://img.shields.io/badge/MongoDB-Database-8A9A5B?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>

<br/><br/>

<a href="https://github.com/tandlesanjana/AgriConnect-Market"><img src="https://img.shields.io/badge/EXPLORE%20THE%20PROJECT-355E3B?style=for-the-badge&logo=github&logoColor=white" alt="Explore the project"/></a>

</div>

---

## 🌱 About the Project

**AgriConnect Market** is a full-stack marketplace designed to create a convenient digital space where farmers and buyers can find each other.

Farmers and sellers can publish product listings with details such as price, quantity and location. Buyers can explore the marketplace, search for products, apply filters and view seller information to make direct connections.

The platform brings together two sides of the marketplace:

- 👨‍🌾 **Farmers / Sellers** — register, sign in and manage product listings.
- 🛒 **Buyers** — discover products, browse listing details and connect with sellers.

## 🍃 What Can You Do?

<table>
<tr>
<td width="50%" valign="top">

### 👨‍🌾 Seller Corner

- Create an account and sign in
- Add product listings
- Enter product price and quantity
- Add category and location details
- Include available seller and UPI information
- View and manage listed products

</td>
<td width="50%" valign="top">

### 🛍️ Buyer Marketplace

- Browse available products
- Search by product or location
- Filter listings by category
- View product information
- Check price, quantity and seller details
- Find available ways to contact sellers

</td>
</tr>
</table>

## 🚜 How It Works

<div align="center">

| 🌾 STEP 01 | 🧺 STEP 02 | 🔎 STEP 03 | 🤝 STEP 04 |
|:---:|:---:|:---:|:---:|
| **Register** | **List Products** | **Discover** | **Connect** |
| Create a farmer or buyer account | Sellers publish product details | Buyers browse, search and filter | Buyers reach out to sellers |

</div>

1. Users register and sign in with the appropriate account role.
2. Sellers add products with descriptions, category, price, quantity, location and UPI details.
3. Buyers explore the marketplace and discover available listings.
4. Search and category filters help buyers narrow down products.
5. Buyers review listing details and use the available contact information to connect with sellers.

## 🌻 Technology Garden

<div align="center">

<img src="https://skillicons.dev/icons?i=react,tailwind,vite,nodejs,express,mongodb,js,postman&theme=light" alt="Technologies used in AgriConnect Market"/>

</div>

| Technology | How it is used |
|---|---|
| React 19 | Building the frontend interface |
| Tailwind CSS | Styling and responsive layouts |
| Vite | Frontend development and build tooling |
| Node.js | Backend JavaScript runtime |
| Express 5 | Server and REST API routes |
| MongoDB & Mongoose | Data modelling and database operations |
| JWT & bcryptjs | Token-based authentication and password hashing |
| Axios | Frontend-to-backend API requests |

## 🗂️ Project Structure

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

## 🪴 Getting Started

Want to explore the project on your own machine? Follow these steps.

### Prerequisites

- Node.js
- npm

### 1. Clone the repository

```bash
git clone https://github.com/tandlesanjana/AgriConnect-Market.git
cd AgriConnect-Market
```

### 2. Install dependencies

Run this from the project root:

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

From the project root:

```bash
npm run server
```

### 5. Start the frontend

Open a second terminal at the project root:

```bash
npm run client
```

The frontend is configured to send API requests to `http://localhost:5000/api`.

> **Development note:** The current server starts an in-memory MongoDB instance using `mongodb-memory-server`. Data stored in this database is temporary and is not intended for persistent production storage.

## 🌿 Project Snapshot

| | |
|---|---|
| **Project** | AgriConnect Market |
| **Project type** | Academic team project |
| **Application** | Full-stack marketplace |
| **Domain** | Agriculture & product discovery |
| **Architecture** | MERN stack |
| **Repository** | [tandlesanjana/AgriConnect-Market](https://github.com/tandlesanjana/AgriConnect-Market) |

## 🌼 My Contribution

Contributed to the project as part of the team through:

- Testing key user workflows, including registration, login and marketplace interactions.
- Identifying issues and sharing observations during testing.
- Suggesting user-interface improvements to make the application easier to navigate.
- Participating in team discussions and project reviews.

## 🌾 Concepts Explored

React.js · Node.js · Express.js · MongoDB · REST API integration · JWT authentication · CRUD workflows · Tailwind CSS · Application testing · UI feedback · Team collaboration

---

<div align="center">

### 🌱 Better connections make stronger marketplaces.

**AgriConnect Market** — bringing product discovery and people together.

<a href="https://github.com/tandlesanjana/AgriConnect-Market"><img src="https://img.shields.io/badge/VIEW%20ON%20GITHUB-355E3B?style=for-the-badge&logo=github&logoColor=white" alt="View on GitHub"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:355E3B,50:6B8E23,100:D6A84F&height=120&section=footer" width="100%" alt="Green and golden decorative footer"/>

</div>
