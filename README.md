# 🛒 CMS E-Commerce

**CMS E-Commerce** is a full-stack web application that integrates a content management system (CMS) with e-commerce capabilities. The frontend is built using **React.js**, the backend is powered by **Strapi**, and **Stripe** is used for secure online payments.

---

## 📦 Features

### 🖥️ Frontend
- Built with **React.js**
- Routing handled via `react-router-dom`
- Responsive and modern UI using **Material UI** (`@mui/material`) and **SASS**
- Stripe integration for handling secure payments
- API communication using `axios`

### 🔧 Backend
- Powered by **Strapi** (Headless CMS)
- Supports content types, user roles, and media uploads
- Authentication and internationalization handled via Strapi plugins
- Uses `better-sqlite3` as the local database (can be changed to PostgreSQL or MongoDB)
- Stripe integration on the server-side for managing payments

---

## 🛠️ Tech Stack

| Layer     | Technologies Used |
|-----------|-------------------|
| Frontend  | React.js, Material UI, SASS, Axios, React Router |
| Backend   | Strapi (Node.js-based CMS) |
| Database  | better-sqlite3 (default with Strapi) |
| Payments  | Stripe (`@stripe/stripe-js`, `@stripe/react-stripe-js`, `stripe` npm package) |

---

## 🔐 Environment Variables

Add the following variables in your frontend `.env` file:

```env
REACT_APP_STRIPE_DEV_APP_KEY=your_dev_key
REACT_APP_STRIPE_APP_DEV_URL=http://localhost:3000
REACT_APP_STRIPE_PUBLISHABLE_KEY=your_publishable_key
```

Also configure your backend `.env` file with your **Stripe secret key** and other necessary settings.

---

## 🧪 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/cms-ecommerce.git
cd cms-ecommerce
```

### 2. Start the Backend (Strapi)

```bash
cd backend
npm install
npm run develop
```

- Strapi admin panel will be available at: `http://localhost:1337/admin`

### 3. Start the Frontend (React)

```bash
cd ../frontend
npm install
npm start
```

- Frontend will be available at: `http://localhost:3000`

---

## 💳 Payment Integration

- **Frontend:** Uses Stripe's official libraries to create secure checkout flows.
- **Backend:** Uses the `stripe` Node.js SDK to create and confirm payments securely.
- All API keys are managed through `.env` files and should not be hardcoded.

---

## 📁 Folder Structure

```
cms-ecommerce/
├── assets/    
├── backend/       # Strapi CMS (Node.js)
└── frontend/      # React.js E-Commerce Frontend
```

---

## 🖼️ Screenshots


Here are some screenshots showcasing the features and UI of **CMS E-Commerce**:

### 🏠 Home Page
![Home Page](./assets/home.png)

### 🗂️ Category Page
![Category Page](./assets/category.png)

### 📄 Product Detail Page
![Product Detail](./assets/product-detail.png)

### ⚙️ Strapi CMS – Category Management
![Strapi Category Management](./assets/strapi-category-list.png)

---

## 🧠 Acknowledgments

- [Strapi](https://strapi.io)
- [Stripe](https://stripe.com)
- [Material UI](https://mui.com)
- [React.js](https://reactjs.org)