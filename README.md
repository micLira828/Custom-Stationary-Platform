# ✨ Digital Stationery & E-Card Platform API  
A full-featured backend powering a magical digital stationery marketplace and creative design studio.

---

## 📖 Overview

The Digital Stationery & E-Card Platform API allows users to browse digital products, purchase templates, customize card and planner covers, manage layered designs, download final files, save favorites, and leave reviews.  
Creators can upload assets, publish templates, and sell their products.

This project demonstrates:
- advanced relational database modeling  
- marketplace + creator economy architecture  
- Canva-style customizable designs  
- authenticated CRUD operations  
- multi-table joins and layered design state  
- organized Agile workflow using Trello  

---

## 🗂 Tech Stack

- **Node.js**
- **Express.js**
- **PostgreSQL**
- **JWT Authentication**
- **REST API Architecture**

---

## 🧠 Features

### 🧙‍♀️ User-Facing
- Browse digital products  
- View and purchase templates  
- Create fully custom designs (text, stickers, backgrounds, layers)  
- Duplicate, edit, and delete saved designs  
- Download purchased products  
- Add/remove favorites  
- Leave reviews  

### 🎨 Creator-Facing
- Upload assets (stickers, frames, backgrounds)  
- Publish product templates  
- Tag and categorize products  
- Manage product files  

### 🛒 Marketplace
- Orders + order items  
- Download links  
- Product files library  

---

## 🔄 Kanban Workflow (Trello)

This project uses a Trello Kanban board to track development tasks and workflow.

🔗 **Trello Board:** *(insert link here)*

### 📌 Screenshot  
*(Upload `kanban.png` and uncomment if desired)*  

<!-- ![Kanban Board](./kanban.png) -->

---

## 🏗 Database Schema

Modeled using dbdiagram.io with the following tables:

### Users & Roles  
- **Users** (auth + optional creator role)

### Products & Categories  
- **Products**  
- **ProductTypes**  
- **Categories**  
- **Tags**  
- **Product_Tags**

### Creator Assets  
- **Assets** (stickers, backgrounds, frames)  
- **Templates**  
- **Template_Assets**

### Custom Designs  
- **Designs** (user-customized cover/card)  
- **Design_Elements** (individual layers)

### Marketplace  
- **Product_Files**  
- **Orders**  
- **Order_Items**

### Social Features  
- **Favorites**  
- **Reviews**

### 📌 Screenshot  
*(Upload `schema.png` and uncomment)*  

<!-- ![Database Schema](./schema.png) -->


---

## 🚀 Getting Started

### 1. Clone the repo

### 2. Install dependencies

### 3. Create environment variables
Create `.env`:


### 4. Start development server  


---

# 🧪 API Endpoints

Below is the endpoint list for the Digital Stationery & E-Card Platform API.

---

## 🔐 Authentication

### **POST /auth/signup**  
### **POST /auth/login**  
### **GET /auth/me**  
### **POST /auth/logout**

---

# 🛍 Product Catalog

## **Products**

GET /products
GET /products/:id
POST /products
PUT /products/:id
DELETE /products/:id


## **Filtering**
GET /products?type=planner
GET /products?category=gratitude
GET /products?tag=aesthetic
GET /products?price_max=2


## **Product Types**
GET /product-types
POST /product-types
PUT /product-types/:id
DELETE /product-types/:id


## **Categories**
GET /categories
POST /categories
PUT /categories/:id
DELETE /categories/:id


## **Tags**
GET /tags
POST /tags
PUT /tags/:id
DELETE /tags/:id


## **Product Tags**

GET /assets
POST /assets
GET /assets/:id
DELETE /assets/:id
---

# 🎨 Assets & Templates

## **Assets (Stickers, Backgrounds, Frames…)**

GET /templates
GET /templates/:id
POST /templates
PUT /templates/:id
DELETE /templates/:id


## **Template Assets**
POST /templates/:id/assets/:assetId
DELETE /templates/:id/assets/:assetId


---

# 🧩 Custom Designs (Canva-Style Editor)

## **Designs**
GET /designs
POST /designs
GET /designs/:id
PUT /designs/:id
DELETE /designs/:id
POST /designs/:id/duplicate


## **Design Elements (Layers)**
POST /designs/:id/elements
PUT /design-elements/:elementId
DELETE /design-elements/:elementId


---

# 🛒 Purchases & Downloads

## **Product Files**

## **Orders**
GET /orders
POST /orders
GET /orders/:id


## **Downloads**
GET /orders/:orderId/download/:fileId


---

# ⭐ Favorites & Reviews

## **Favorites**
GET /favorites
POST /favorites/:productId
DELETE /favorites/:productId


## **Reviews**

POST /products/:id/reviews
GET /products/:id/reviews
PUT /reviews/:reviewId
DELETE /reviews/:reviewId


---

## ❌ Error Handling

Consistent JSON format:


{
"error": "Resource not found"
}


---

## 🧩 Planning Files

Included in this repository:

- `schema.dbdiagram.txt`  
- `tasks.csv`  

---

## ✨ Author

**Michelle Liran Gepshtein**  
Digital Alchemist • Full-Stack Developer

---



