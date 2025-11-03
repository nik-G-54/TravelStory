# Cloudinary Integration Setup

## ✅ Cloudinary Integration Complete!

All image uploads are now handled through Cloudinary instead of local file storage.

---

## 📦 Changes Made

### 1. **Dependencies**
- ✅ Installed `cloudinary` package
- ✅ Updated `multer` to use memory storage (streams directly to Cloudinary)

### 2. **New Files Created**
- ✅ `config/cloudinary.js` - Cloudinary configuration
- ✅ `utils/cloudinaryUpload.js` - Upload/delete helper functions

### 3. **Files Modified**
- ✅ `multer.js` - Changed to memory storage
- ✅ `controllers/travelStory.controller.js` - Updated to use Cloudinary
  - `imageUpload()` - Uploads to Cloudinary
  - `deleteImage()` - Deletes from Cloudinary
  - `deleteTravelStory()` - Deletes image from Cloudinary when story is deleted

### 4. **File Structure**
```
TravelBackend/
├── config/
│   └── cloudinary.js          ← Cloudinary configuration
├── utils/
│   └── cloudinaryUpload.js    ← Upload/delete utilities
├── controllers/
│   └── travelStory.controller.js  ← Updated for Cloudinary
├── multer.js                  ← Updated for memory storage
└── .env                       ← Needs Cloudinary credentials
```

---

## 🔧 Setup Instructions

### Step 1: Get Cloudinary Credentials

1. Go to [cloudinary.com](https://cloudinary.com) and sign up (free tier available)
2. Go to Dashboard → Settings
3. Copy your credentials:
   - **Cloud Name**
   - **API Key**
   - **API Secret**

### Step 2: Update `.env` File

Add Cloudinary credentials to your `.env` file:

```env
# Cloudinary Configuration
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Other existing variables
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
PORT=3000
```

### Step 3: Restart Server

```bash
npm start
```

---

## 🔄 How It Works

### Image Upload Flow:
1. **Frontend** → Sends image file via `FormData`
2. **Backend** → Receives file in memory via Multer
3. **Cloudinary** → Uploads image and returns secure URL
4. **Database** → Stores Cloudinary URL in `imageUrl` field

### Image Deletion Flow:
1. **User deletes story** → Backend extracts Cloudinary URL
2. **Cloudinary** → Deletes image using public_id
3. **Database** → Removes story record

---

## 📝 API Endpoints (Unchanged)

The API endpoints remain the same:

- `POST /api/travel-story/image-upload` - Uploads to Cloudinary
- `DELETE /api/travel-story/delete-image?imageUrl=...` - Deletes from Cloudinary

### Response Format

**Upload Success:**
```json
{
  "imageUrl": "https://res.cloudinary.com/your-cloud/image/upload/v1234567890/travel-stories/filename.jpg"
}
```

---

## 🎯 Features

### ✅ Automatic Image Optimization
- Images are automatically optimized for web
- Max dimensions: 1000x1000px (auto-cropped)
- Auto quality and format selection

### ✅ Secure URLs
- Cloudinary provides secure HTTPS URLs
- CDN delivery for fast loading
- No local storage required

### ✅ Organized Storage
- Images stored in `travel-stories/` folder on Cloudinary
- Easy to manage and organize

### ✅ Error Handling
- Graceful error handling for upload failures
- Logs errors without crashing the server

---

## 🔒 Security Notes

1. **Keep API Secret Secure**: Never commit `.env` file to version control
2. **Cloudinary Dashboard**: Set upload restrictions in Cloudinary dashboard
3. **File Size Limit**: Currently set to 5MB (configurable in `multer.js`)

---

## 🐛 Troubleshooting

### Error: "Invalid API Key"
- Check `.env` file has correct Cloudinary credentials
- Ensure no extra spaces in credentials

### Error: "Upload failed"
- Check internet connection
- Verify Cloudinary account is active
- Check file size (max 5MB)

### Images not displaying
- Verify Cloudinary URL is being saved correctly
- Check CORS settings if accessing from different domain

---

## 📊 Benefits Over Local Storage

| Feature | Local Storage | Cloudinary |
|---------|--------------|------------|
| Storage Space | Limited | Unlimited (with plan) |
| CDN Delivery | No | Yes |
| Auto Optimization | Manual | Automatic |
| Scalability | Limited | Highly scalable |
| Backup | Manual | Automatic |
| File Management | Manual | Built-in dashboard |

---

## 🚀 Ready to Use!

Your backend is now configured to use Cloudinary. Just add your credentials to `.env` and start uploading!


