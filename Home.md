# **Horse Power Vehicles — Vehicle Marketplace**

A robust backend API built with **Quarkus 3.21.1** and **Java 21** that powers a comprehensive vehicle marketplace for buying, selling, and renting cars, bikes, boats, planes, and more. The system provides complete vehicle lifecycle management, document handling, payment processing, and role-based access control for both customers and administrators.

---

## **📘 About This Documentation**

This WIKI provides a high-level overview of the system architecture, core features, and setup instructions, covering front, back and database information.

---

## **🚀 Getting Started**

### **Prerequisites**

* **Java** 21  
* **Quarkus** 3.21.1  
* **Node.js** 22.14.0  
* **Docker** & Docker Compose

### **Installation & Running**

\# Clone the repository  
git clone https://github.com/Thiago-M-Silva/vehicle-marketplace.git  
cd vehicle-marketplace

\# Configure environment variables  
cp .env.example .env

\# Start the application  
./mvnw quarkus:dev

### **Development URLs**

| Service | URL |
| ----- | ----- |
| Quarkus Dev UI | [http://localhost:8080/q/dev-ui/extensions](http://localhost:8080/q/dev-ui/extensions) |
| Swagger API Docs | [http://localhost:8080/q/swagger-ui/](http://localhost:8080/q/swagger-ui/) |
| Keycloak | [http://localhost:52100](http://localhost:52100/) |
| Frontend (reference) | [http://localhost:5173](http://localhost:5173/) |

---

## **🏗️ Architecture Overview**

The application follows a **monolithic architecture** with a clean layered structure, integrating multiple external services.

### **Technology Stack**

* **PostgreSQL** — Structured relational data  
* **MongoDB** — Document and file storage  
* **Stripe** — Payment processing  
* **Keycloak** — Authentication and role-based access control (RBAC)

### **Application Layers**

Controllers   → HTTP endpoints and request handling  
Services      → Business logic and orchestration  
Repositories  → Data access and persistence  
Models        → Domain objects and entities  
Middlewares   → Request validation and filtering  
Infra         → External service integrations

### **Architecture Diagram**

           ┌──────────────────────────┐  
            │        Frontend          │  
            │  React \+ Vite \+ Shadcn   │  
            │  (User Interface)        │  
            └──────────┬───────────────┘  
                       │ REST / JSON  
            ┌──────────┴───────────────┐  
            │         Backend          │  
            │     Quarkus \+ Java 21    │  
            │  CRUD / Trades           │  
            └────────┬─────────┬───────┘  
                     │         │  
         ┌───────────┘         └──────────┐  
         │                                │  
 ┌──────────────┐                ┌────────────────┐  
 │ PostgreSQL   │                │    MongoDB     │  
 │ Structured   │      UUID──────►│  Files/Docs    │  
 │  Data        │                │  (Binary Data) │  
 └──────────────┘                └────────────────┘

---

## **✨ Core Features**

### **🚗 Vehicle Management**

* Full CRUD operations for vehicles  
* Multi-type support (cars, bikes, boats, planes, etc.)  
* Document upload and management (PDF, JPG, PNG)  
* Advanced search and filtering capabilities  
* Brand and category management

### **👥 User Management**

* Self-service customer registration  
* Admin-controlled seller and admin account creation  
* Personal dashboard with trade history  
* Role-based permissions and access control (Customer, Seller, Admin)

### **💼 Transaction System**

* Vehicle purchase workflows  
* Flexible rental options (daily or custom periods)  
* Stripe-powered secure payment processing  
* Automated email confirmations and invoices  
* Transaction history and billing records

---

## **🧰 Technology Stack**

| Category | Technologies |
| ----- | ----- |
| **Core** | Java 21, Quarkus 3.21.1 |
| **Databases** | PostgreSQL, MongoDB |
| **Payments** | Stripe |
| **Email** | Resend |
| **Authentication** | Keycloak (OIDC) |
| **Infrastructure** | Docker, Docker Compose, NGrok |
| **Documentation** | Swagger (OpenAPI) |
| **Testing** | JUnit, Mockito |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS, Shadcn |

---

## **📂 Project Structure**

VEHICLE-MARKETPLACE/  
├── .dev-data/  
├── .mvn/  
├── .quinoa/  
├── .stripe/  
├── .vscode/  
├── queries/  
└── src/  
    ├── main/  
    │   ├── docker/  
    │   ├── java/org/acme/  
    │   │   ├── abstracts/        \# Abstract base classes  
    │   │   ├── controllers/      \# REST endpoints  
    │   │   ├── db/seeding/       \# Database seeders  
    │   │   ├── dtos/             \# Data transfer objects  
    │   │   ├── enums/            \# Enumerations  
    │   │   ├── exceptions/       \# Custom exceptions  
    │   │   ├── infra/            \# External integrations  
    │   │   ├── interfaces/       \# Contracts and interfaces  
    │   │   ├── middlewares/      \# Request interceptors  
    │   │   ├── model/            \# Domain models  
    │   │   ├── repositories/     \# Data access layer  
    │   │   └── services/         \# Business logic  
    │   └── resources/  
    │       ├── db/               \# Database migrations  
    │       ├── files/            \# Static files  
    │       ├── import/           \# Import data (vehicle\_marketplace\_realm.json)  
    │       ├── webui/  
    │       │   └── Vehicle\_Marketplace\_Front/  
    │       └── application.properties  
    └── test/java/org/acme/       \# Test suite  
        ├── controllers/  
        ├── exceptions/  
        ├── infra/  
        ├── middlewares/  
        └── services/

---

## **🔌 External Integrations**

### **Keycloak**

**OIDC-based authentication and authorization server**

* OIDC-based authentication for secure user sessions  
* Role-based authorization (Customer, Seller, Admin)  
* Automated synchronization with marketplace database  
* Pre-configured realm imported from `vehicle_marketplace_realm.json`

#### **Configuration**

* **Local Dev Server**: [http://localhost:8081](http://localhost:8081/)  
* **Auto-configured**: OIDC Quarkus extension creates Docker image and minimizes configuration  
* **Realm Import**: `src/main/resources/import/vehicle_marketplace_realm.json`

#### **Documentation**

* [Keycloak Documentation](https://www.keycloak.org/documentation)  
* [Java API Docs](https://www.keycloak.org/docs-api/latest/javadocs/index.html)  
* [Admin REST API](https://www.keycloak.org/docs-api/latest/rest-api/index.html)

#### **Usage Recommendations**

* Use Keycloak for role-based operations  
* Use Marketplace API for other user operations  
* Database is linked to marketplace user's table for automatic synchronization

---

### **Stripe**

**Payment processing service**

* Secure payment processing for purchases and rentals  
* Webhook integration for real-time transaction events  
* Multiple payment methods (Card, Boleto, PIX) in test mode  
* Transaction dashboard for monitoring and management

#### **Stripe CLI Docker Commands**

\# Login and generate token  
docker run \-it \-v "${PWD}\\.stripe:/root/.config/stripe" stripe/stripe-cli:latest login

\# Run Stripe CLI for webhook testing  
docker run \-it \-v "${PWD}\\.stripe:/root/.config/stripe" stripe/stripe-cli:latest listen \--forward-to http://host.docker.internal:8080/webhook

\# Test payment success event  
docker run \-it \-v "${PWD}\\.stripe:/root/.config/stripe" stripe/stripe-cli:latest trigger payment\_intent.succeeded

\# Test invoice paid event  
docker run \-it \-v "${PWD}\\.stripe:/root/.config/stripe" stripe/stripe-cli:latest trigger invoice.paid

#### **NGrok for Webhook Testing**

\# Run NGrok instance (requires auth token)  
docker run \--rm \-it \-e NGROK\_AUTHTOKEN=\<your\_ngrok\_auth\_token\> ngrok/ngrok:latest http host.docker.internal:8080

#### **Payment Workflows**

**Single Purchase:**

Purchase Request → Payment Creation → Stripe Processing →   
Webhook Trigger → Database Update → Email Notification

**Rental (Recurring):**

Rent Request → Recurring Payment Setup → Stripe Processing →   
Webhook Trigger → Database Update → Email Notification

**Note**: This is a portfolio project and does not handle real products or logistics.

#### **Documentation**

* [Stripe Documentation](https://docs.stripe.com/)  
* [Stripe API Reference](https://docs.stripe.com/api)  
* [Stripe Java Library](https://github.com/stripe/stripe-java)  
* [Stripe SDKs](https://docs.stripe.com/sdks)

---

### **Resend**

**Email delivery platform**

* Transactional email delivery for confirmations and notifications  
* Automated invoice generation and distribution  
* Purchase and rental status notifications  
* Password recovery (planned feature)

#### **Configuration**

* Implementation: `src/main/java/org/acme/services/EmailService.java`  
* Configuration: `application.properties`

#### **Documentation**

* [Send Emails with Java \- Resend](https://resend.com/docs/send-with-java)

---

## **💾 Database Documentation**

The marketplace uses **PostgreSQL** for structured data persistence and **MongoDB** for file storage. They are related by vehicle and user UUIDs.

### **PostgreSQL Structure**

The PostgreSQL database contains the following main tables:

* **Users** \- User accounts and profiles  
* **Vehicles** \- Vehicle information (cars, bikes, boats, planes)  
* **Transactions** \- Purchase and rental records  
* **Billings** \- Payment information  
* **Categories** \- Vehicle categories  
* **Brands** \- Vehicle brands  
* **Vehicle Documents** \- Metadata for documents stored in MongoDB

### **MongoDB Structure**

MongoDB stores vehicle documents with the following structure:

@Id  
public String id;

@NotNull  
public String vehicleId;

@NotNull  
public String fileName;

@NotNull  
public String contentType;

public Instant uploadDate;  
public Instant updateDate;

@PrePersist  
public void prePersist() {  
    this.uploadDate \= Instant.now();  
    this.updateDate \= Instant.now();  
}

@PreUpdate  
public void preUpdate() {  
    this.updateDate \= Instant.now();  
}

### **Data Dictionary**

#### **Vehicles Table**

| Column | Type | Description | Example |
| ----- | ----- | ----- | ----- |
| id | UUID | Vehicle's unique identifier | uuid code |
| name | VARCHAR(20) | Vehicle's name | Evo X, Titã |
| brand | VARCHAR(15) | Vehicle's brand | Mitsubishi |
| year | INT | Manufacturing year | 2015 |
| model | VARCHAR(15) | Vehicle's model | Lancer |
| horsepower | INT | Engine power | 95 |
| transmissionType | VARCHAR(20) | Transmission type | automatic or manual |
| description | TEXT | Vehicle description | A red 4x4 sedan |
| status | INT (FK) | Vehicle status | 3 |
| owner | UUID (FK) | User who registered the vehicle | uuid code |
| category | INT (FK) | Vehicle category | 1 |
| price | NUMERIC(19,2) | Vehicle price | 2000.00 |
| storage | INT | Available quantity | 3 |
| color | INT (FK) | Vehicle color | 3 |
| fueltype | INT (FK) | Fuel type | 3 |
| createdate | TIMESTAMPTZ | Creation timestamp | 2025-09-05 14:30:00+03 |
| updatedate | TIMESTAMPTZ | Last update timestamp | 2025-09-05 14:30:00+03 |

#### **Users Table**

| Column | Type | Description | Example |
| ----- | ----- | ----- | ----- |
| id | UUID | User's unique identifier | uuid code |
| address | VARCHAR(500) | User's address | Street xxx ... |
| birthdate | DATE | Birth date | 2025-09-05 |
| city | VARCHAR(255) | City | Goiânia |
| country | VARCHAR(11) | Country | Brazil |
| cpf | VARCHAR(11) | Government ID (CPF) | 072400289-22 |
| email | VARCHAR(30) | Email address | name@email.com |
| name | VARCHAR(30) | Full name | Alfredo |
| password | VARCHAR(70) | Hashed password | \*\*\*\*\*\*\*\* |
| phonenumber | VARCHAR(15) | Phone number | 40028922 |
| rg | VARCHAR(15) | State ID (RG) | 987654 |
| state | VARCHAR(20) | State | Goiás |
| usertype | INT (FK) | User role | Admin |
| createDate | TIMESTAMPTZ | Creation timestamp | 2025-09-05 14:30:00+03 |
| updateDate | TIMESTAMPTZ | Last update timestamp | 2025-09-05 14:30:00+03 |

#### **Transactions Table**

| Column | Type | Description | Example |
| ----- | ----- | ----- | ----- |
| id | UUID | Transaction ID | uuid code |
| amount | MONEY | Transaction amount | $23.00 |
| transactionId | INT | Transaction number | 2 |
| paymentmethod | INT (FK) | Payment method used | 1 |
| paymentstatus | INT (FK) | Payment status | 3 |
| client | UUID (FK) | Customer ID | uuid code |
| seller | UUID (FK) | Seller ID | uuid code |
| bike | UUID (FK) | Bike ID (if applicable) | uuid code |
| cars | UUID (FK) | Car ID (if applicable) | uuid code |
| boats | UUID (FK) | Boat ID (if applicable) | uuid code |
| planes | UUID (FK) | Plane ID (if applicable) | uuid code |
| createdate | TIMESTAMPTZ | Creation timestamp | 2025-09-05 14:30:00+03 |
| updatedate | TIMESTAMPTZ | Last update timestamp | 2025-09-05 14:30:00+03 |

#### **Vehicle Documents Table**

| Column | Type | Description | Example |
| ----- | ----- | ----- | ----- |
| id | UUID | Document ID | uuid code |
| filename | VARCHAR(25) | File name | Photo |
| content\_type | VARCHAR(25) | File type | .png |
| uploaded\_at | TIMESTAMPTZ | Upload date | 2025-09-05 14:30:00+03 |
| mongo\_file\_id | VARCHAR(25) | MongoDB file ID |  |
| vehicle\_id | UUID (FK) | Associated vehicle | uuid code |

### **Enum Tables**

The database includes enum tables for validation with ID and Value fields:

#### **ecolors**

(1, 'RED'), (2, 'GREEN'), (3, 'BLUE'), (4, 'YELLOW'),  
(5, 'BLACK'), (6, 'WHITE'), (7, 'ORANGE'), (8, 'PURPLE'),  
(9, 'PINK'), (10, 'GRAY'), (11, 'SILVER'), (12, 'GOLD')

#### **evehiclecategory**

(1, 'HATCH'), (2, 'SEDAN'), (3, 'SUV'), (4, 'CROSSOVER'),  
(5, 'MINIVAN'), (6, 'STATION\_WAGON'), (7, 'COUPÉ'), (8, 'SPORTIVE'),  
(9, 'PICKUP'), (10, 'VAN'), (11, 'TRUCK'), (12, 'CRUISERS'),  
(13, 'SPORTBIKES'), (14, 'STANDARD'), (15, 'ADVENTURE'), (16, 'DIRTBIKES'),  
(17, 'ELECTRIC'), (18, 'CHOPPERS'), (19, 'TOURING'), (20, 'VINTAGE'),  
(21, 'SCOOTER'), (22, 'ELECTRIC\_BIKE'), (23, 'QUADRICYCLE'), (24, 'MONOCYCLE'),  
(25, 'ALUMINIUM'), (26, 'BOW\_RIDER'), (27, 'CONSOLE'), (28, 'DAYCRUISER'),  
(29, 'PILOTHOUSE'), (30, 'SPEEDBOAT'), (31, 'JET\_SKY'), (32, 'JET'),  
(33, 'AMPHIBIOUS'), (34, 'TURBOPROP'), (35, 'SINGLE\_ENGINE'),  
(36, 'TWIN\_ENGINE'), (37, 'HELICOPTER')

#### **efueltype**

(1, 'DIESEL'), (2, 'ELECTRIC'), (3, 'HYBRID'), (4, 'LPG'),  
(5, 'CNG'), (6, 'ETHANOL'), (7, 'BIODIESEL'), (8, 'PROPANE'),  
(9, 'BUTANE'), (10, 'FUEL\_OIL'), (11, 'JET\_FUEL'), (12, 'KEROSENE'),  
(13, 'ALCOHOL'), (14, 'GASOLINE')

#### **epaymentmethods**

(1, 'CASH'), (2, 'CREDIT\_CARD'), (3, 'DEBIT\_CARD'), (4, 'PAYPAL'),  
(5, 'BANK\_TRANSFER'), (6, 'CRYPTOCURRENCY'), (7, 'APPLE\_PAY'),  
(8, 'GOOGLE\_PAY'), (9, 'AMAZON\_PAY'), (10, 'SAMSUNG\_PAY')

#### **epaymentstatus**

(1, 'PENDING'), (2, 'COMPLETED'), (3, 'FAILED')

#### **evehiclestatus**

(1, 'NEW'), (2, 'USED'), (3, 'REFORMED'), (4, 'DAMAGED')

#### **euserrole**

(1, 'ADMIN'), (2, 'CLIENT'), (3, 'TECHNICAL')

---

## **🎨 Frontend Documentation**

### **Pages**

1. Home  
2. Product List  
3. Product Info  
4. Profile  
5. About  
6. Sign In / Sign Up  
7. Purchase Page (Stripe integration)  
8. User List (Keycloak integration)

### **Requirements**

* Responsive design  
* Animations  
* Form validation  
* Stripe integration  
* Keycloak integration

### **Design References**

* [Leilo](https://leilo.com.br/)  
* [BYD Brazil](https://www.byd.com/br)  
* [Webmotors](https://www.webmotors.com.br/)  
* [iCarros](https://www.icarros.com.br/principal/index.jsp)

### **Color Palette**

* **Primary**: \#23234D  
* **Secondary**: \#721E4A

### **Technology Stack**

* **Build Tool**: Vite  
* **Framework**: React  
* **Styling**: Tailwind CSS  
* **Components**: Shadcn UI

---

## **🧪 Testing**

Comprehensive test suite covering:

* Controllers  
* Services  
* Exceptions  
* Infrastructure components  
* Middlewares

### **Test Structure**

src/test/java/org/acme/  
├── controllers/  
│   ├── PaymentControllerTest.java  
│   ├── UsersControllerTest.java  
│   ├── VehicleControllerTest.java  
│   └── VehicleDocumentControllerTest.java  
├── exceptions/  
│   └── GlobalExceptionMapperTest.java  
├── infra/  
│   ├── KeycloakAdminClientTest.java  
│   ├── StripeFallbackFactoryTest.java  
│   └── StripeWebhookResourceTest.java  
├── middlewares/  
│   └── ApiMiddlewareTest.java  
└── services/  
    ├── EmailServiceTest.java  
    ├── StripeServiceTest.java  
    ├── UserServiceTest.java  
    ├── UtilsServiceTest.java  
    └── VehicleServiceTest.java

---

## **📋 Requirements**

### **Functional Requirements**

1. CRUD for customers and admins with authentication  
2. CRUD for different vehicle types  
3. Renting, buying, and selling API with role distinction  
4. Cloud deployment  
5. PDF/Excel report generation  
6. Email notifications for user actions  
7. Exception notifications for owners  
8. Pretty and intuitive interface  
9. Multi-language support (3 languages)  
10. Vehicle document storage and management (PDFs and images)

### **Non-Functional Requirements**

1. Secure data storage  
2. Easy maintenance  
3. Scalable architecture (data and features)  
4. Informational system (does not provide financial advice)  
5. Easy to learn and intuitive to use  
6. User privacy protection  
7. Resilient to failures

### **Business Requirements**

1. Auto-delete vehicles when storage count reaches 0  
2. All registered vehicles are available for trades  
3. Invoice sent via email for completed trades  
4. Transaction information stored in database  
5. Invoice contents: Customer ID, Vehicle ID, Payment Method, Payment Status, Trade Date

---

## **📚 API Documentation**

### **Access Points**

* **Swagger UI**: [http://localhost:8080/q/swagger-ui/](http://localhost:8080/q/swagger-ui/) (requires running project)  
* **Postman Collection**: Available in project repository

---

## **📞 Contact**

For questions and support, please refer to the [Wiki](https://github.com/Thiago-M-Silva/vehicle-marketplace/wiki) or open an issue on GitHub.

## **Images**
<img width="1905" height="1895" alt="vehicle_marketplace_add_vehicle" src="https://github.com/user-attachments/assets/45109533-2f85-4c04-a3db-0a2c2fe135f8" />
<img width="1905" height="1852" alt="vehicle_marketplace_catalog" src="https://github.com/user-attachments/assets/db70ce64-2e60-4474-b1b0-08b45c291f1a" />
<img width="1905" height="3420" alt="vehicle_marketplace_home" src="https://github.com/user-attachments/assets/81a82c5a-7371-4596-881e-8fd78d3ed201" />
<img width="1905" height="1515" alt="vehicle_marketplace_profile_page" src="https://github.com/user-attachments/assets/a372924c-7684-4a27-b03c-0e0925ff2642" />
<img width="1905" height="1515" alt="vehicle_marketplace_register" src="https://github.com/user-attachments/assets/9885a403-30c2-4624-9dbe-d91b813b9c10" />
