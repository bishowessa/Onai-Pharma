# Onai Pharmaceutical Website 💊
A full-stack pharmaceutical e-commerce platform built for **Onai Pharmaceutical**. The system enables customers to browse and order medicines online, while admins can manage products, users, and orders. Developed using the **MEAN stack** with clean architecture and role-based authentication.

---

## 🚀 Features
### User Features
- Browse products with details and images
- Place and manage orders (create, edit, delete)
- Manage user profiles
- Receive email notifications on order placement

### Admin Features
- Add, update, and delete products
- Manage users (including promoting users to admins)
- Full control of inventory, pricing, and product descriptions

### System Features
- Role-based authentication & authorization
- RESTful API architecture
- Scalable backend with MongoDB
- Notification system (email)

---

## 🛠 Tech Stack
- **Frontend:** Angular  
- **Backend:** Node.js, Express  
- **Database:** MongoDB  
- **Other Tools:** JWT, Multer, Nodemailer  

---

## 📂 Repository Structure
This repo acts as an **umbrella** and contains two submodules:

```
Onai-Pharma/
   ├── Front  → [Frontend repo](https://github.com/bishowessa/onai-pharma-frontend)
   └── Back   → [Backend repo](https://github.com/bishowessa/onai-pharma-backend)
```

---

## 🔧 Installation & Setup
### 1. Clone with Submodules
```bash
git clone --recurse-submodules https://github.com/bishowessa/Onai-Pharma.git
cd Onai-Pharma
```
If you cloned without `--recurse-submodules`, run:
```bash
git submodule update --init --recursive
```

### 2. Backend Setup
```bash
cd Back
npm install
# Configure environment variables in a .env file (not included in repo)
npm start
```

### 3. Frontend Setup
```bash
cd Front
npm install
ng serve -o
```

---

## 🌐 Deployment Plan
- **Backend**: Deploy on Render / Railway / DigitalOcean  
- **Frontend**: Deploy on Vercel / Netlify  
- **Domain**: To be hosted publicly so real users can place orders  

---

## 👨‍💻 Author
**Bishoy Maged**  
- [LinkedIn](https://linkedin.com/in/bishoy-maged)  
- [GitHub](https://github.com/bishowessa)
