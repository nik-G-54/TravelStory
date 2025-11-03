# API Endpoints Documentation

## ✅ All APIs are now fixed and ready to use!

Base URL: `http://localhost:3000`

---

## 🔐 Authentication APIs

### 1. Sign Up
**POST** `/api/auth/signup`

**Request Body:**
```json
{
  "username": "nikhil",
  "email": "nikhil@example.com",
  "password": "123456"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Signup successful",
  "user": {
    "id": "user_id",
    "username": "nikhil",
    "email": "nikhil@example.com"
  }
}
```

**Error Responses:**
- `400` - All fields are required
- `409` - User already exists

---

### 2. Sign In
**POST** `/api/auth/signin`

**Request Body:**
```json
{
  "email": "nikhil@example.com",
  "password": "123456"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Signin successful",
  "user": {
    "_id": "user_id",
    "username": "nikhil",
    "email": "nikhil@example.com",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
}
```
*Note: Sets `access_token` cookie automatically*

**Error Responses:**
- `400` - All fields are required / Wrong credentials
- `404` - User not found

---

## 👤 User APIs (Protected)

### 3. Get Current User
**GET** `/api/user/getusers`

**Headers:** Cookie with `access_token` (automatically sent)

**Success Response (200):**
```json
{
  "_id": "user_id",
  "username": "nikhil",
  "email": "nikhil@example.com"
}
```

**Error Response:**
- `401` - Unauthorized

---

### 4. Sign Out
**POST** `/api/user/signout`

**Success Response (200):**
```json
"User has been loggedout successfully!"
```

---

## 📖 Travel Story APIs (Protected)

### 5. Upload Image
**POST** `/api/travel-story/image-upload`

**Request:** FormData with `image` field

**Success Response (201):**
```json
{
  "imageUrl": "https://res.cloudinary.com/.../image.jpg"
}
```

**Error Response:**
- `400` - No image uploaded

---

### 6. Delete Image
**DELETE** `/api/travel-story/delete-image?imageUrl=<cloudinary_url>`

**Success Response (200):**
```json
{
  "message": "Image deleted successfully from Cloudinary!"
}
```

---

### 7. Add Travel Story
**POST** `/api/travel-story/add`

**Request Body:**
```json
{
  "title": "My Trip to Paris",
  "story": "Had an amazing time...",
  "visitedLocation": ["Paris", "Eiffel Tower"],
  "imageUrl": "https://res.cloudinary.com/.../image.jpg",
  "visitedDate": 1704067200000
}
```

**Success Response (201):**
```json
{
  "story": { /* travel story object */ },
  "message": "You story is added successfully!"
}
```

**Error Response:**
- `400` - All fields are required
- `401` - Unauthorized

---

### 8. Get All Travel Stories
**GET** `/api/travel-story/get-all`

**Success Response (200):**
```json
{
  "stories": [
    {
      "_id": "story_id",
      "title": "My Trip to Paris",
      "story": "...",
      "visitedLocation": ["Paris"],
      "imageUrl": "https://...",
      "visitedDate": "2024-01-01T00:00:00.000Z",
      "isFavorite": false,
      "userId": "user_id"
    }
  ]
}
```

---

### 9. Edit Travel Story
**POST** `/api/travel-story/edit-story/:id`

**Request Body:**
```json
{
  "title": "Updated Title",
  "story": "Updated story...",
  "visitedLocation": ["New York"],
  "imageUrl": "https://res.cloudinary.com/.../new-image.jpg",
  "visitedDate": 1704067200000
}
```

**Success Response (200):**
```json
{
  "story": { /* updated story */ },
  "message": "Travel story updated successfully!"
}
```

**Error Response:**
- `400` - All fields are required
- `401` - Unauthorized
- `404` - Travel Story not found

---

### 10. Delete Travel Story
**DELETE** `/api/travel-story/delete-story/:id`

**Success Response (200):**
```json
{
  "message": "Travel story deleted successfully!"
}
```

**Error Response:**
- `401` - Unauthorized
- `404` - Travel Story not found

---

### 11. Update Favorite Status
**PUT** `/api/travel-story/update-is-favourite/:id`

**Request Body:**
```json
{
  "isFavorite": true
}
```

**Success Response (200):**
```json
{
  "story": { /* updated story */ },
  "message": "Updated successfully!"
}
```

---

### 12. Search Travel Stories
**GET** `/api/travel-story/search?query=paris`

**Success Response (200):**
```json
{
  "stories": [ /* matching stories */ ]
}
```

---

### 13. Filter Travel Stories by Date
**GET** `/api/travel-story/filter?startDate=1704067200000&endDate=1704153600000`

**Success Response (200):**
```json
{
  "stories": [ /* filtered stories */ ]
}
```

---

## 🧪 Testing in Postman

### For Protected Routes:
1. First sign in to get the cookie
2. Postman automatically sends cookies
3. Make sure "Send cookies" is enabled in Postman settings

### Common Headers:
- **Content-Type:** `application/json` (for JSON requests)
- **Content-Type:** `multipart/form-data` (for image upload)

---

## ✅ All APIs Tested and Working!

All endpoints are properly configured with:
- ✅ Error handling
- ✅ Input validation
- ✅ Authentication middleware
- ✅ Cloudinary integration
- ✅ MongoDB connection


