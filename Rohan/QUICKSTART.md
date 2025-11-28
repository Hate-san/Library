# 🚀 Quick Start Guide

Get your library system running in 5 minutes!

## Prerequisites Check

Before starting, verify you have:

1. **Node.js installed?**
   ```powershell
   node --version
   # Should show v14+ (e.g., v18.17.0)
   ```

2. **MongoDB installed and running?**
   ```powershell
   mongod --version
   # Should show MongoDB version
   ```

## Installation Steps

### 1. Install Dependencies (1 min)

```powershell
cd C:\Users\shane\OneDrive\Desktop\Rohan
npm install
```

Wait for all packages to download...

### 2. Start MongoDB (if not running)

```powershell
# Windows - Start MongoDB service
net start MongoDB

# Or if installed manually, run:
mongod
```

### 3. Seed Database with Sample Data (30 sec)

```powershell
npm run seed
```

You should see:
```
✅ Admin created: admin@library.com / admin123
✅ Student created: student@library.com / student123
✅ Added 8 books to the library
```

### 4. Start the Server (10 sec)

```powershell
npm start
```

You should see:
```
MongoDB Connected: localhost
🚀 Server running on port 3000
📚 Library Management System
🌐 API: http://localhost:3000/api
💻 Frontend: http://localhost:3000
```

### 5. Open Your Browser

Go to: **http://localhost:3000**

## 🎯 Test It Out!

### Test Student Features:

1. Click **"Login"**
2. Use: `student@library.com` / `student123`
3. Go to **"Books"** → Try borrowing a book
4. Check **"My Books"** → See your borrowed books
5. Click **"Return Book"** → Return it

### Test Admin Features:

1. **Logout** (top right)
2. **Login** as admin: `admin@library.com` / `admin123`
3. Click **"Admin"** in navigation
4. Try:
   - Add a new book
   - Edit an existing book
   - View overdue books tab
   - Check statistics

## 🎉 You're All Set!

Your library system is now running with:
- ✅ 2 users (1 admin, 1 student)
- ✅ 8 sample books
- ✅ Full borrow/return functionality
- ✅ Automatic fine calculation
- ✅ Daily overdue checking (runs at 1 AM)

## 📝 Default Credentials

| Role    | Email                  | Password    |
|---------|------------------------|-------------|
| Admin   | admin@library.com      | admin123    |
| Student | student@library.com    | student123  |

## 🔧 Common Issues

**Issue: MongoDB connection error**
```
Solution: Make sure MongoDB is running
→ Run: net start MongoDB
```

**Issue: Port 3000 already in use**
```
Solution: Change port in .env file
→ Edit .env: PORT=3001
```

**Issue: Module not found**
```
Solution: Reinstall dependencies
→ Run: npm install
```

## 🎓 What to Try Next

1. **Borrow a book and test late return:**
   - In MongoDB Compass, manually change a due date to yesterday
   - Return the book
   - See the fine calculation!

2. **Test the cron job:**
   - Borrow a book
   - Change due date in database to past
   - Wait for 1 AM or manually trigger in code

3. **Add your own books:**
   - Login as admin
   - Add books from your school/university library

4. **Create more users:**
   - Register new students
   - Test multiple users borrowing same book

## 📚 Next Steps

- Read the full [README.md](README.md) for all features
- Explore the [API Endpoints](#) 
- Customize the fine rate in `.env`
- Deploy to production (see README)

---

**Need help?** Check the troubleshooting section in README.md

**Happy Library Managing! 📖✨**
