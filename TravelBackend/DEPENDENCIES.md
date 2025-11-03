# Travel Backend - Dependency Analysis & Installation Guide

## 📦 Required Dependencies Analysis

### Currently Installed ✅
1. **express** ^5.1.0 - Web framework
2. **mongoose** ^8.19.2 - MongoDB ODM
3. **mongodb** ^6.20.0 - MongoDB driver
4. **cors** ^2.8.5 - CORS middleware

### Missing Dependencies ⚠️ **REQUIRE INSTALLATION**

Based on code analysis, the following packages are used but **NOT installed**:

1. **dotenv** - Environment variables
   - Used in: `index.js` (line 3: `import dotenv from "dotenv"`)
   - Required for: Loading `.env` file with `MONGO_URI`, `JWT_SECRET`, etc.

2. **cookie-parser** - Cookie parsing middleware
   - Used in: `index.js` (line 4: `import cookieParser from "cookie-parser"`)
   - Required for: Parsing cookies (especially `access_token` for JWT)

3. **multer** - File upload middleware
   - Used in: `multer.js`, `controllers/auth.controller.js`, `routes/travelStory.model.js`
   - Required for: Image uploads (travel story images)

4. **bcryptjs** - Password hashing
   - Used in: `controllers/auth.controller.js` (line 9: `import bcryptjs from "bcryptjs"`)
   - Required for: Hashing and comparing passwords securely

5. **jsonwebtoken** - JWT authentication
   - Used in: `controllers/auth.controller.js` (line 12), `utils/verifyUser.js`
   - Required for: Creating and verifying JWT tokens for authentication

### Node.js Built-in Modules ✅ (No installation needed)
- `path` - File path utilities
- `fs` - File system operations
- `url` - URL handling (fileURLToPath)

---

## 🔧 Configuration Issues Found

### Issue 1: Package.json Type Mismatch ⚠️
- **Current**: `"type": "commonjs"` 
- **Code uses**: ES6 `import/export` syntax
- **Fix needed**: Change to `"type": "module"` OR convert all imports to require()

### Issue 2: Bug in travelStory.controller.js ⚠️
- Line 169: Uses `file.existsSync` instead of `fs.existsSync`
- This will cause a runtime error

---

## 🚀 Installation Instructions

### Step 1: Install Missing Dependencies

Run this command in the `TravelBackend` directory:

```bash
npm install dotenv cookie-parser multer bcryptjs jsonwebtoken
```

### Step 2: Fix Package.json Type

Update `package.json` to use ES modules:

```json
{
  "type": "module"
}
```

### Step 3: Verify Installation

```bash
npm list --depth=0
```

---

## 📋 Complete Dependency List

### Production Dependencies (9 total)

1. ✅ `express` ^5.1.0 - Web framework
2. ✅ `mongoose` ^8.19.2 - MongoDB ODM
3. ✅ `mongodb` ^6.20.0 - MongoDB driver  
4. ✅ `cors` ^2.8.5 - CORS middleware
5. ⚠️ `dotenv` - Environment variables **NEEDS INSTALLATION**
6. ⚠️ `cookie-parser` - Cookie parsing **NEEDS INSTALLATION**
7. ⚠️ `multer` - File uploads **NEEDS INSTALLATION**
8. ⚠️ `bcryptjs` - Password hashing **NEEDS INSTALLATION**
9. ⚠️ `jsonwebtoken` - JWT tokens **NEEDS INSTALLATION**

---

## 🔍 Dependency Usage Map

### Core Server
- `express` → Main server framework
- `cors` → Enable cross-origin requests
- `dotenv` → Load environment variables
- `cookie-parser` → Parse cookies for JWT

### Database
- `mongoose` → MongoDB object modeling
- `mongodb` → MongoDB native driver

### Authentication & Security
- `bcryptjs` → Hash/compare passwords
- `jsonwebtoken` → Create/verify JWT tokens
- `cookie-parser` → Access JWT from cookies

### File Handling
- `multer` → Handle multipart/form-data (image uploads)
- `fs` (built-in) → File system operations
- `path` (built-in) → File path utilities

---

## ⚡ Quick Install Command

```bash
npm install dotenv cookie-parser multer bcryptjs jsonwebtoken
```

---

## 🔐 Environment Variables Required

Create a `.env` file in the TravelBackend root with:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
PORT=3000
```

---

## 📁 Project Structure

```
TravelBackend/
├── controllers/
│   ├── auth.controller.js      → Uses: bcryptjs, jwt, multer
│   ├── travelStory.controller.js → Uses: fs, path
│   └── user.controller.js
├── models/
│   ├── user.model.js           → Uses: mongoose
│   └── travelStory.model.js    → Uses: mongoose
├── routes/
│   ├── auth.route.js           → Uses: express
│   ├── user.route.js           → Uses: express
│   └── travelStory.model.js    → Uses: express, multer
├── utils/
│   ├── error.js
│   └── verifyUser.js           → Uses: jwt
├── multer.js                   → Uses: multer, path
└── index.js                    → Uses: express, mongoose, dotenv, cookie-parser, cors
```

---

## ✅ After Installation Checklist

1. ✅ Install all missing dependencies
2. ✅ Fix `package.json` type to `"module"`
3. ✅ Create `.env` file with required variables
4. ✅ Fix bug in `travelStory.controller.js` (line 169)
5. ✅ Create `uploads/` directory for file storage
6. ✅ Create `assets/` directory for static files
7. ✅ Start MongoDB service
8. ✅ Run server: `node index.js` or `npm start`

---

## 🐛 Bugs to Fix

### Bug 1: Incorrect fs reference
**File**: `controllers/travelStory.controller.js`
**Line**: 169
**Current**: `if (file.existsSync(filePath))`
**Should be**: `if (fs.existsSync(filePath))`

---

## 📝 Notes

- All imports use ES6 syntax (`import/export`)
- Package.json must have `"type": "module"` for ES6 imports to work
- MongoDB connection string format: `mongodb://localhost:27017/traveladvisor` or MongoDB Atlas connection string
- JWT_SECRET should be a long, random string for production


