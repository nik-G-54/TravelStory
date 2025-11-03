# Postman Testing Guide - Signup API

## ✅ Fixed Issues

1. **Added debugging logs** to see what's being received
2. **Improved validation** with `trim()` to handle whitespace
3. **Enhanced error handling** with detailed error messages
4. **Added `express.urlencoded()`** for form data support

---

## 🧪 Testing in Postman

### Step 1: Check Request Setup

**Method:** `POST`
**URL:** `http://localhost:3000/api/auth/signup`

### Step 2: Headers

Make sure you have this header set:
```
Content-Type: application/json
```

### Step 3: Body

Select **"raw"** and choose **"JSON"** from the dropdown, then paste:

```json
{
  "username": "nikhil",
  "email": "nikhil@example.com",
  "password": "123456"
}
```

### Step 4: Send Request

Click "Send" and check:
1. **Response** - Should be success message or error details
2. **Server console** - Will show debug logs of what was received

---

## 🔍 What to Check if Still Getting 400 Error

### 1. Check Server Console
The server will now log:
```
Signup request received
Request body: { username: '...', email: '...', password: '...' }
Username: nikhil Type: string
Email: nikhil@example.com Type: string
Password: *** Type: string
```

### 2. Common Issues

#### Issue: Request body is empty
**Solution:** 
- Check Content-Type header is `application/json`
- Make sure body is set to "raw" → "JSON"
- Verify JSON syntax (no trailing commas)

#### Issue: Fields are undefined
**Solution:**
- Check spelling: `username`, `email`, `password` (case-sensitive)
- Make sure no extra spaces in JSON keys

#### Issue: Validation fails
**Solution:**
- Check that values are not just whitespace
- Make sure all three fields are present

### 3. Expected Responses

**Success (200):**
```json
"Signup successful"
```

**Error (400):**
```json
{
  "success": false,
  "statusCode": 400,
  "message": "All fields are required"
}
```

**Error (409) - User exists:**
```json
{
  "success": false,
  "statusCode": 409,
  "message": "User already exist with this email!"
}
```

---

## 🐛 Debugging Steps

1. **Restart the server** after code changes
   ```bash
   npm start
   ```

2. **Check server console** for debug logs

3. **Verify MongoDB connection** - Make sure database is connected

4. **Check .env file** - Ensure `MONGO_URI` is set correctly

5. **Test with curl** (alternative to Postman):
   ```bash
   curl -X POST http://localhost:3000/api/auth/signup \
     -H "Content-Type: application/json" \
     -d '{"username":"nikhil","email":"nikhil@example.com","password":"123456"}'
   ```

---

## ✅ Expected Console Output (Success)

```
[2024-01-01T12:00:00.000Z] POST /api/auth/signup
Headers: application/json
Body: { username: 'nikhil', email: 'nikhil@example.com', password: '123456' }

Signup request received
Request body: { username: 'nikhil', email: 'nikhil@example.com', password: '123456' }
Username: nikhil Type: string
Email: nikhil@example.com Type: string
Password: *** Type: string
Database is connected
```

---

## 🔧 If Still Having Issues

1. **Share the server console output** - The debug logs will show exactly what's being received
2. **Share the Postman response** - Include the full error message
3. **Check MongoDB connection** - Verify database is running and `.env` has correct `MONGO_URI`


