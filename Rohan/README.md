# 📚 Student Library Management System

A full-stack web application for managing library operations including book borrowing, returns, fine calculation, and overdue tracking.

![Node.js](https://img.shields.io/badge/Node.js-v18+-green)
![MongoDB](https://img.shields.io/badge/MongoDB-v6+-brightgreen)
![Express](https://img.shields.io/badge/Express-v4.18-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## ✨ Features

### For Students
- 📖 Browse and search books by title, author, or ISBN
- 📚 Borrow available books (14-day default loan period)
- 📅 View borrowed books with due dates
- 📜 Access complete borrowing history
- 💰 Automatic fine calculation for overdue returns
- 🔔 Track overdue status in real-time

### For Admins
- ➕ Add, edit, and delete books
- 📊 View library statistics dashboard
- 🚨 Monitor overdue books and fines
- 👥 Track all borrowing activities
- 📈 Real-time inventory management

### System Features
- 🔐 JWT-based authentication
- 🔒 Role-based access control (Student/Admin)
- ⏰ Automated daily cron jobs for overdue detection
- 📱 Responsive design (mobile & desktop)
- 🎨 Modern, clean UI with Bootstrap 5

## 🛠️ Tech Stack

**Backend:**
- Node.js & Express.js
- MongoDB with Mongoose ODM
- JWT for authentication
- bcryptjs for password hashing
- node-cron for scheduled tasks

**Frontend:**
- Vanilla JavaScript (SPA)
- Bootstrap 5
- HTML5 & CSS3

## 📋 Prerequisites

Before running this project, make sure you have:

- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **MongoDB** (v4.4 or higher) - [Download](https://www.mongodb.com/try/download/community)
- **Git** (optional) - [Download](https://git-scm.com/)

## 🚀 Installation & Setup

### Step 1: Install MongoDB

**Windows:**
1. Download MongoDB Community Server from [mongodb.com](https://www.mongodb.com/try/download/community)
2. Run the installer and follow the setup wizard
3. MongoDB will start automatically as a Windows service

**To verify MongoDB is running:**
```powershell
mongod --version
```

### Step 2: Install Node.js Dependencies

Open PowerShell in the project directory and run:

```powershell
npm install
```

This will install all required dependencies:
- express
- mongoose
- bcryptjs
- jsonwebtoken
- dotenv
- cors
- node-cron
- express-validator

### Step 3: Configure Environment Variables

The `.env` file is already created with default settings:
```
PORT=3000
MONGODB_URI=mongodb://localhost:27017/library_db
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production_12345
FINE_PER_DAY=5
DEFAULT_BORROW_DAYS=14
NODE_ENV=development
```

**⚠️ Important:** Change the `JWT_SECRET` to a random string in production!

### Step 4: Seed the Database

Populate the database with sample books and users:

```powershell
npm run seed
```

This creates:
- **Admin Account:** `admin@library.com` / `admin123`
- **Student Account:** `student@library.com` / `student123`
- **8 Sample Books** (1984, Harry Potter, etc.)

### Step 5: Start the Server

```powershell
npm start
```

For development with auto-restart:
```powershell
npm run dev
```

The server will start at: **http://localhost:3000**

## 📱 Usage Guide

### 1. **Access the Application**
   Open your browser and go to: `http://localhost:3000`

### 2. **Login**
   - Use `student@library.com` / `student123` for student access
   - Use `admin@library.com` / `admin123` for admin access

### 3. **Student Workflow**
   1. Browse books from the catalog
   2. Click "Borrow" on available books
   3. View borrowed books in "My Books"
   4. Return books when done
   5. Check borrowing history

### 4. **Admin Workflow**
   1. View dashboard statistics
   2. Add new books via "Add New Book" button
   3. Edit/Delete existing books
   4. Monitor overdue books and fines

## 🔌 API Endpoints

### Authentication
```
POST   /api/auth/register    - Register new user
POST   /api/auth/login       - Login user
```

### Books
```
GET    /api/books            - Get all books (with search)
GET    /api/books/:id        - Get single book
POST   /api/books            - Add book (admin only)
PUT    /api/books/:id        - Update book (admin only)
DELETE /api/books/:id        - Delete book (admin only)
```

### Borrowing
```
POST   /api/borrow                  - Borrow a book
POST   /api/borrow/return/:id       - Return a book
GET    /api/borrow/my-books         - Get user's borrowed books
GET    /api/borrow/user/:userId     - Get user's history
GET    /api/borrow/overdue          - Get overdue books (admin)
GET    /api/borrow/stats            - Get statistics (admin)
```

## 💰 Fine Calculation Logic

- **Fine Rate:** $5 per day (configurable in `.env`)
- **Calculation:** 
  ```
  Days Overdue = Return Date - Due Date
  Fine = Days Overdue × Fine Per Day
  ```
- **Example:** 
  - Due: Nov 1, 2025
  - Returned: Nov 5, 2025
  - Overdue: 4 days
  - Fine: 4 × $5 = $20

## ⏰ Automated Cron Jobs

### 1. **Overdue Checker** (Daily at 1:00 AM)
   - Scans all borrowed books
   - Marks overdue books with status "overdue"
   - Calculates accumulated fines

### 2. **Due Date Reminders** (Daily at 9:00 AM)
   - Finds books due within 2 days
   - Logs reminder messages
   - Can be extended to send emails

## 📁 Project Structure

```
Rohan/
├── config/
│   ├── database.js       # MongoDB connection
│   └── constants.js      # App constants
├── middleware/
│   ├── auth.js           # JWT authentication
│   └── errorHandler.js   # Error handling
├── models/
│   ├── User.js           # User schema
│   ├── Book.js           # Book schema
│   └── Borrow.js         # Borrow schema
├── routes/
│   ├── auth.js           # Auth routes
│   ├── books.js          # Book routes
│   └── borrow.js         # Borrow routes
├── public/
│   ├── css/
│   │   └── styles.css    # Custom styles
│   ├── js/
│   │   └── app.js        # Frontend application
│   └── index.html        # Main HTML
├── scripts/
│   └── seed.js           # Database seeding
├── utils/
│   └── cronJobs.js       # Scheduled tasks
├── .env                  # Environment variables
├── .env.example          # Environment template
├── .gitignore            # Git ignore file
├── package.json          # Dependencies
├── server.js             # Main server file
└── README.md             # Documentation
```

## 🧪 Testing

### Manual Testing Checklist

**Authentication:**
- [ ] Register new user
- [ ] Login with valid credentials
- [ ] Login with invalid credentials
- [ ] Logout functionality

**Student Operations:**
- [ ] Browse all books
- [ ] Search books by title/author
- [ ] Borrow available book
- [ ] Try borrowing unavailable book
- [ ] View borrowed books
- [ ] Return book on time (no fine)
- [ ] Return book late (with fine)

**Admin Operations:**
- [ ] View dashboard statistics
- [ ] Add new book
- [ ] Edit existing book
- [ ] Delete book
- [ ] View overdue books list

## 🚀 Deployment

### Deploy to Render (Free)

1. **Create MongoDB Atlas Database:**
   - Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
   - Create free cluster
   - Get connection string

2. **Deploy to Render:**
   - Push code to GitHub
   - Connect GitHub repo to Render
   - Add environment variables
   - Deploy!

### Deploy to Railway

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login and deploy
railway login
railway init
railway up
```

### Environment Variables for Production

```
PORT=3000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/library_db
JWT_SECRET=<generate-secure-random-string>
FINE_PER_DAY=5
DEFAULT_BORROW_DAYS=14
NODE_ENV=production
```

## 🔒 Security Best Practices

- ✅ Passwords hashed with bcrypt (salt rounds: 10)
- ✅ JWT tokens with 7-day expiration
- ✅ Input validation on all routes
- ✅ SQL injection prevention (MongoDB)
- ✅ Role-based access control
- ⚠️ **Change JWT_SECRET in production**
- ⚠️ **Use HTTPS in production**
- ⚠️ **Enable rate limiting for production**

## 🐛 Troubleshooting

### MongoDB Connection Error
```
Error: connect ECONNREFUSED 127.0.0.1:27017
```
**Solution:** Make sure MongoDB is running:
```powershell
# Start MongoDB service (Windows)
net start MongoDB
```

### Port Already in Use
```
Error: listen EADDRINUSE: address already in use :::3000
```
**Solution:** Change port in `.env` or kill the process:
```powershell
# Find process on port 3000
netstat -ano | findstr :3000

# Kill process (replace PID)
taskkill /PID <PID> /F
```

### Module Not Found Error
```
Error: Cannot find module 'express'
```
**Solution:** Reinstall dependencies:
```powershell
rm -r node_modules
npm install
```

## 📝 Future Enhancements

- [ ] Email notifications for due dates
- [ ] Book reservations
- [ ] Book categories and tags
- [ ] User profile pictures
- [ ] Book cover images
- [ ] Advanced search filters
- [ ] Export reports (PDF/Excel)
- [ ] Multi-language support
- [ ] Book ratings and reviews
- [ ] Reading recommendations

## 👨‍💻 Development

### Adding New Features

1. **Backend:** Add routes in `routes/` folder
2. **Database:** Define models in `models/` folder
3. **Frontend:** Update `public/js/app.js`
4. **Styling:** Modify `public/css/styles.css`

### Code Style

- Use `const` and `let` (no `var`)
- Async/await over callbacks
- Descriptive variable names
- Comment complex logic

## 📄 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a pull request

## 📧 Support

For questions or issues:
- Open an issue on GitHub
- Check the troubleshooting section
- Review API documentation

## 🎓 Educational Use

This project is perfect for:
- Learning full-stack development
- Understanding CRUD operations
- Practicing REST API design
- MongoDB and Mongoose
- JWT authentication
- Cron jobs and scheduling

---

**Built with ❤️ for students and libraries**

*Happy Coding! 📚✨*
