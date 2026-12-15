# Taste-of-Asia-1.0.0

# Taste of Asia 🛒

**Your Asian Store, Delivered.**

Taste of Asia is an online Asian supermarket based in Portugal, offering a wide range of authentic Asian products with nationwide delivery. Customers can conveniently explore and order Asian food, spices, snacks, beverages, cosmetics, and everyday essentials from the comfort of their homes.

## 🌏 Project Overview

The platform aims to connect Asian product lovers across Portugal with authentic products from different Asian countries, including Bangladesh, India, Pakistan, Thailand, China, Japan, Korea, and more.

## ✨ Key Features

- **Product Catalogue:** Browse products by categories and brands.
- **Online Shopping:** Add products to cart and place orders.
- **User Accounts:** Customer registration, login, and profile management.
- **Product Search:** Search and filter products easily.
- **Shopping Cart:** Manage products and quantities before checkout.
- **Order Management:** Track and manage customer orders.
- **Secure Checkout:** Secure payment integration.
- **Delivery Management:** Nationwide delivery across Portugal.
- **Admin Dashboard:** Manage products, categories, customers, and orders.
- **Responsive Design:** Optimized for desktop, tablet, and mobile devices.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web framework |
| PostgreSQL | Database management |
| HTML5 | Frontend structure |
| CSS3 | Styling |
| JavaScript | Interactive functionality |
| Bootstrap | Responsive UI |

## 📁 Project Structure

```text
taste-of-asia/
│
├── config/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── apps/
│   ├── accounts/
│   ├── products/
│   ├── categories/
│   ├── cart/
│   ├── orders/
│   └── payments/
│
├── templates/
├── static/
├── media/
├── manage.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/taste-of-asia.git
cd taste-of-asia
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root and configure your database and Django settings.

```env
SECRET_KEY=your-secret-key
DEBUG=True

DB_NAME=taste_of_asia
DB_USER=postgres
DB_PASSWORD=your-password
DB_HOST=localhost
DB_PORT=5432
```

### 5. Create PostgreSQL Database

```sql
CREATE DATABASE taste_of_asia;
```

### 6. Run Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Create Superuser

```bash
python manage.py createsuperuser
```

### 8. Start Development Server

```bash
python manage.py runserver
```

Open the application:

http://127.0.0.1:8000/

Admin dashboard:

http://127.0.0.1:8000/admin/

## 🚀 Future Development

- Integration with Portuguese payment gateways.
- Shipping and delivery integration.
- Multilingual support (Portuguese and English).
- Product reviews and ratings.
- Discount coupons and promotional campaigns.
- Email notifications and order confirmations.
- Inventory and stock management.
- SEO optimization.
- Deployment to a production server.

## 🎯 Target Market

Taste of Asia initially targets customers throughout Portugal who are interested in authentic Asian products, including Asian communities, international residents, and local Portuguese customers.

## 📍 Business Location

Portugal 🇵🇹

## 📄 License

This project is currently under development. Licensing details will be added in a future release.

---

**Taste of Asia – Bringing the Flavours of Asia to Your Doorstep!** 🌏
