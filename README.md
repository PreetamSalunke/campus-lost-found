

\# Campus Lost \& Found Portal



A full-stack MERN web application developed as part of the WeIntern Minor Project.



\## Project Information



\- Team ID: MERN-01

\- Domain: MERN + DevOps

\- Project Type: Minor Project

\- Organization: WeIntern

\- Team Size: 5 Members



\## Project Overview



The Campus Lost \& Found Portal provides a centralized platform for students to report lost and found belongings within their college campus.



Students can submit reports, search for items, submit ownership claims, and track their status. Administrators can verify reports, manage claims, manage users and categories, and monitor dashboard statistics.



\## Features



\### Student Module



\- Student registration and login

\- Student dashboard

\- Lost and found item reporting

\- Image uploads

\- Item search and filtering

\- Ownership claim submission

\- Report and claim status tracking

\- Notification interface



\### Admin Module



\- Admin authentication

\- Admin dashboard and statistics

\- Report approval and rejection

\- Ownership claim management

\- User management

\- Category management

\- Analytics and status history

\- Notification management



\## Technology Stack



| Category | Technologies |

|---|---|

| Frontend | React.js, Vite, HTML, CSS, JavaScript |

| Backend | Node.js, Express.js |

| Database | MongoDB, Mongoose |

| API Communication | REST APIs, Axios |

| Authentication | JWT, bcryptjs |

| Image Upload | Multer |

| Testing | Supertest, MongoDB Memory Server |

| Development Tools | Git, GitHub, Nodemon, dotenv |



\## Project Structure



```text

campus-lost-found/

├── frontend/

│   ├── public/

│   ├── src/

│   ├── .env.example

│   └── package.json

├── backend/

│   ├── config/

│   ├── controllers/

│   ├── middleware/

│   ├── models/

│   ├── routes/

│   ├── tests/

│   ├── seedCategories.js

│   ├── seedDemo.js

│   ├── server.js

│   ├── .env.example

│   └── package.json

├── .gitignore

└── README.md

```



\## Prerequisites



Before running the project, install:



\- Node.js and npm

\- MongoDB Community Server

\- Git (optional for ZIP users)



Make sure MongoDB is running locally.



\## Installation and Setup



Download or clone the repository:



```bash

git clone https://github.com/PreetamSalunke/campus-lost-found.git

cd campus-lost-found

```



Alternatively, extract the submitted project ZIP and open the extracted folder.



\### Step 1: Backend Setup



Open a terminal in the backend folder:



```bash

cd backend

npm install

```



Create a `.env` file using the provided `.env.example` file as a reference.



Configure the MongoDB connection, JWT secret, and other required environment variables.



\### Step 2: Generate Demo Data



Run the following commands inside the backend folder:



```bash

node seedCategories.js

npm run seed:demo

```



The demo seeder is provided to populate a local MongoDB database with sample records for project demonstration.



Refer to the backend README for demo account credentials and additional instructions.



Use a local demonstration database rather than a production database.



\### Step 3: Start Backend Server



```bash

npm run dev

```



Default backend URL:



http://localhost:5000



\### Step 4: Frontend Setup



Open a new terminal from the project root:



```bash

cd frontend

npm install

```



Create a `.env` file using `.env.example` as a reference.



Configure the API URL:



```env

VITE\_API\_URL=http://localhost:5000/api

```



Start the frontend:



```bash

npm run dev

```



Default frontend URL:



http://localhost:5173



\## Application Workflow



1\. A student submits a lost or found item report.

2\. The administrator reviews the submitted report.

3\. Approved reports become available for searching.

4\. Another student submits an ownership claim for a found item.

5\. The administrator verifies the ownership details.

6\. The administrator approves or rejects the claim.

7\. The student tracks the updated claim status.



\## Team Members and Contributions



| Team Member | Assigned Responsibility |

|---|---|

| Ragini More | Frontend Development |

| Preetam Salunke | Backend Development |

| Jigar | Database \& Authentication |

| Sanket Satras | Claim \& Admin Modules |

| Amar Thakur | DevOps \& Testing |



\### Individual Contribution - Preetam Salunke



\- Express server configuration

\- Lost and found report APIs

\- Search and filtering APIs

\- Image upload APIs using Multer

\- Backend validation and database integration

\- Frontend-backend API integration

\- Demo data seeder setup



\## Original Team Repository



https://github.com/amar9653/campus-lost-found



This repository is a portfolio copy of the collaborative team project.



\## Security



\- JWT-based authentication

\- Password hashing using bcryptjs

\- Role-based access control

\- Protected API routes

\- Environment variable configuration

\- Input validation



Private credentials and environment files are excluded from the repository.



\## Project Status



Functional academic prototype developed for internship submission and demonstration.



The core report submission, report approval, ownership claim submission, and claim approval workflows have been tested.



Complete handover, automatic notification workflows, demo seeder execution, and deployment require further verification.



\## Future Enhancements



\- Automatic lost and found item matching

\- Real-time notifications

\- Email alerts

\- QR-based item handover verification

\- Cloud deployment

\- Mobile application support



\## Acknowledgements



Developed collaboratively by Team MERN-01 as part of the WeIntern internship program.



