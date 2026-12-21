# SmartCart

Smart Card is a responsive full-stack web application that allows users to manage shopping lists, organize items, track quantities and prices, and monitor their estimated shopping expenses.

![alt text](<Screenshot 2026-12-21 at 11.29.17 PM.png>)

## Key Features

### Authentication and account management

- User registration with full name, email address, and password.
- Email verification link sent after registration.
- Sign-in using email and password.
- JWT-based authentication.
- Password hashing with bcrypt.
- Forgot-password flow: users request a reset link by entering their
  email address.
- Password reset through the emailed link.
- Settings sidebar displaying the signed-in user's name and email
  address.
- Home navigation, password-reset navigation, and sign-out actions.

![alt text](<Screenshot 2026-12-21 at 11.31.20 PM.png>)  ![alt text](<Screenshot 2026-12-21 at 11.31.35 PM.png>) 
![alt text](<Screenshot 2026-12-21 at 11.31.52 PM.png>) 

### Shopping list management

- Create a shopping item with a name, quantity, and price.
- Edit existing items.
- Delete items.
- Mark items as completed using a checkbox.
- Filter items using All, Pending, and Completed tabs.
- View item counts for the different list filters.
- Calculate and display the total shopping cost.

### User experience

- Responsive layout for desktop and smaller screens.
- Modal form for adding a new item.
- Slide-in settings sidebar.
- Password visibility toggle on authentication forms.
- Loading indicator while sign-in data is being processed.
- Toast notifications for user feedback.

![alt text](<Screenshot 2026-12-21 at 11.40.53 PM.png>)

## Tech Stack

Frontend: React, TypeScript, Tailwind CSS, Axios, React Router DOM, Lucide React, React Hot Toast.

Backend: Node.js, Express.js, TypeScript, MongoDB, Mongoose, JWT, bcrypt, Nodemailer, Crypto, CORS, dotenv.

## How authentication works

1. A new user submits their name, email, and password through the
   registration form.
2. The backend creates the account and sends an email verification
   link.
3. The user follows the link to verify their email address.
4. The verified user signs in.
5. The user creates shopping items and provides each item's quantity
   and price.
6. The dashboard displays the items and calculates the total cost.
7. The user can edit, delete, or complete an item. The tabs filter
   items by their status.
8. If the user forgets their password, they request a reset link by
   email and use it to set a new password.

### Prerequisites

- Node.js and npm
- A MongoDB database (local or Atlas)
- A Gmail account with an [App Password](https://support.google.com/accounts/answer/185833) for sending emails

### Installation
 
```bash
git clone <your-repository-url>
cd <your-project-folder>
 
# Backend
cd server
npm install
 
# Frontend
cd ../client
npm install
```

### Environment variables
 
Create a `.env` file in `server/`:
 
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_gmail_app_password
CLIENT_URL=http://localhost:5173
```

### Run the app
 
Start each part in its own terminal, from the project root:
 
```bash
cd backend && npm start server
```
 
```bash
cd frontend && npm run dev
```