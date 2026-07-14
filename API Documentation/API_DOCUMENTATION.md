# Printer Automation Backend - API Documentation

## Overview
The Printer Automation Backend is a comprehensive system designed to assist office workers in managing and executing print jobs remotely without requiring connection to the office LAN. This API provides endpoints for managing users, printers, print jobs, files, and administrative functions.

## Base URL
```
http://localhost:{PORT}/api
```

## Authentication
All endpoints (except login/register) require authentication. Include the auth token in the request headers:
```
Authorization: Bearer {token}
```

---

## API Endpoints

### 1. USER ROUTES (`/api/users`)

#### 1.1 Register User
- **Endpoint:** `POST /users/register`
- **Description:** Create a new user account
- **Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "firstName": "John",
  "lastName": "Doe",
  "department": "Marketing"
}
```
- **Response (201):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "userId": "user_id_123",
  "token": "jwt_token_here"
}
```
- **Error (400):**
```json
{
  "success": false,
  "message": "User already exists"
}
```

#### 1.2 Login User
- **Endpoint:** `POST /users/login`
- **Description:** Authenticate user and get JWT token
- **Request Body:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```
- **Response (200):**
```json
{
  "success": true,
  "token": "jwt_token_here",
  "user": {
    "userId": "user_id_123",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe"
  }
}
```

#### 1.3 Get User Profile
- **Endpoint:** `GET /users/profile`
- **Description:** Retrieve authenticated user's profile
- **Headers:** Requires Authorization token
- **Response (200):**
```json
{
  "success": true,
  "user": {
    "userId": "user_id_123",
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "department": "Marketing",
    "createdAt": "2026-07-12T10:00:00Z"
  }
}
```

#### 1.4 Update User Profile
- **Endpoint:** `PUT /users/profile`
- **Description:** Update user profile information
- **Headers:** Requires Authorization token
- **Request Body:**
```json
{
  "firstName": "Jane",
  "lastName": "Smith",
  "department": "Operations"
}
```
- **Response (200):**
```json
{
  "success": true,
  "message": "Profile updated successfully",
  "user": { /* updated user object */ }
}
```

#### 1.5 Change Password
- **Endpoint:** `POST /users/change-password`
- **Description:** Change user password
- **Headers:** Requires Authorization token
- **Request Body:**
```json
{
  "oldPassword": "oldPassword123",
  "newPassword": "newPassword456"
}
```
- **Response (200):**
```json
{
  "success": true,
  "message": "Password changed successfully"
}
```

---

### 2. PRINTER ROUTES (`/api/printers`)

#### 2.1 Get All Available Printers
- **Endpoint:** `GET /printers`
- **Description:** List all printers available in the system
- **Headers:** Requires Authorization token
- **Query Parameters:**
  - `status`: Filter by status (active, inactive, offline)
  - `location`: Filter by location
- **Response (200):**
```json
{
  "success": true,
  "count": 5,
  "printers": [
    {
      "printerId": "printer_001",
      "name": "HP LaserJet Pro",
      "model": "M404n",
      "location": "Floor 2 - East Wing",
      "status": "active",
      "ipAddress": "192.168.1.100",
      "supportedFormats": ["PDF", "DOCX", "PNG", "JPG"],
      "maxPages": 100,
      "currentQueue": 3
    }
  ]
}
```

#### 2.2 Get Printer Details
- **Endpoint:** `GET /printers/:printerId`
- **Description:** Get detailed information about a specific printer
- **Headers:** Requires Authorization token
- **Response (200):**
```json
{
  "success": true,
  "printer": {
    "printerId": "printer_001",
    "name": "HP LaserJet Pro",
    "model": "M404n",
    "location": "Floor 2 - East Wing",
    "status": "active",
    "ipAddress": "192.168.1.100",
    "supportedFormats": ["PDF", "DOCX", "PNG", "JPG"],
    "maxPages": 100,
    "currentQueue": 3,
    "tonerLevel": 75,
    "paperTray": "Full",
    "lastMaintenance": "2026-06-15T08:00:00Z",
    "nextMaintenance": "2026-09-15T08:00:00Z"
  }
}
```

#### 2.3 Add New Printer (Admin Only)
- **Endpoint:** `POST /printers`
- **Description:** Register a new printer in the system
- **Headers:** Requires Authorization token with admin role
- **Request Body:**
```json
{
  "name": "Canon imagePRESS",
  "model": "C165",
  "location": "Floor 3 - Conference Room",
  "ipAddress": "192.168.1.101",
  "supportedFormats": ["PDF", "DOCX", "PNG", "JPG", "TIFF"],
  "maxPages": 500
}
```
- **Response (201):**
```json
{
  "success": true,
  "message": "Printer added successfully",
  "printerId": "printer_002"
}
```

#### 2.4 Update Printer Status
- **Endpoint:** `PATCH /printers/:printerId/status`
- **Description:** Update printer status (active, inactive, offline, maintenance)
- **Headers:** Requires Authorization token
- **Request Body:**
```json
{
  "status": "maintenance",
  "reason": "Toner replacement"
}
```
- **Response (200):**
```json
{
  "success": true,
  "message": "Printer status updated"
}
```

---

### 3. PRINT JOB ROUTES (`/api/print-jobs`)

#### 3.1 Create Print Job
- **Endpoint:** `POST /print-jobs`
- **Description:** Submit a new print job
- **Headers:** Requires Authorization token
- **Request Body:**
```json
{
  "printerId": "printer_001",
  "fileId": "file_123",
  "copies": 2,
  "colorMode": "color",
  "pageRange": "1-10",
  "paperSize": "A4",
  "orientation": "portrait",
  "priority": "normal",
  "doubleSided": true,
  "notes": "For Board Meeting"
}
```
- **Response (201):**
```json
{
  "success": true,
  "message": "Print job created successfully",
  "jobId": "job_001",
  "estimatedTime": "5 minutes",
  "status": "queued"
}
```

#### 3.2 Get All Print Jobs
- **Endpoint:** `GET /print-jobs`
- **Description:** List all print jobs for the authenticated user
- **Headers:** Requires Authorization token
- **Query Parameters:**
  - `status`: Filter by status (queued, printing, completed, failed, cancelled)
  - `printer`: Filter by printer ID
  - `startDate`: Filter by start date (ISO format)
  - `endDate`: Filter by end date (ISO format)
- **Response (200):**
```json
{
  "success": true,
  "count": 10,
  "jobs": [
    {
      "jobId": "job_001",
      "userId": "user_123",
      "printerId": "printer_001",
      "printerName": "HP LaserJet Pro",
      "fileName": "report.pdf",
      "status": "completed",
      "copies": 2,
      "colorMode": "color",
      "pageRange": "1-10",
      "startTime": "2026-07-14T10:30:00Z",
      "endTime": "2026-07-14T10:35:00Z",
      "pagesPrinted": 20
    }
  ]
}
```

#### 3.3 Get Print Job Details
- **Endpoint:** `GET /print-jobs/:jobId`
- **Description:** Get detailed information about a specific print job
- **Headers:** Requires Authorization token
- **Response (200):**
```json
{
  "success": true,
  "job": {
    "jobId": "job_001",
    "userId": "user_123",
    "printerId": "printer_001",
    "fileId": "file_123",
    "status": "printing",
    "copies": 2,
    "colorMode": "color",
    "pageRange": "1-10",
    "totalPages": 10,
    "pagesPrinted": 5,
    "startTime": "2026-07-14T10:30:00Z",
    "estimatedEndTime": "2026-07-14T10:35:00Z",
    "priority": "normal",
    "quality": "high",
    "doubleSided": true,
    "paperSize": "A4",
    "orientation": "portrait",
    "notes": "For Board Meeting"
  }
}
```

#### 3.4 Cancel Print Job
- **Endpoint:** `DELETE /print-jobs/:jobId`
- **Description:** Cancel a print job (only if not already printing)
- **Headers:** Requires Authorization token
- **Response (200):**
```json
{
  "success": true,
  "message": "Print job cancelled successfully"
}
```

#### 3.5 Pause Print Job
- **Endpoint:** `PATCH /print-jobs/:jobId/pause`
- **Description:** Pause a print job
- **Headers:** Requires Authorization token
- **Response (200):**
```json
{
  "success": true,
  "message": "Print job paused"
}
```

#### 3.6 Resume Print Job
- **Endpoint:** `PATCH /print-jobs/:jobId/resume`
- **Description:** Resume a paused print job
- **Headers:** Requires Authorization token
- **Response (200):**
```json
{
  "success": true,
  "message": "Print job resumed"
}
```

---

### 4. FILE ROUTES (`/api/files`)

#### 4.1 Upload File
- **Endpoint:** `POST /files/upload`
- **Description:** Upload a file for printing
- **Headers:** 
  - Requires Authorization token
  - Content-Type: multipart/form-data
- **Request Body:**
  - Field: `file` (file to upload)
- **Supported Formats:** PDF, DOCX, PPTX, PNG, JPG, TIFF, XLS, XLSX
- **Response (201):**
```json
{
  "success": true,
  "message": "File uploaded successfully",
  "fileId": "file_123",
  "fileName": "report.pdf",
  "fileSize": 2048576,
  "uploadedAt": "2026-07-14T10:00:00Z",
  "fileUrl": "/files/view/file_123"
}
```

#### 4.2 Get File List
- **Endpoint:** `GET /files`
- **Description:** List all files uploaded by the authenticated user
- **Headers:** Requires Authorization token
- **Query Parameters:**
  - `sort`: Sort by (uploadedAt, fileName, fileSize)
  - `limit`: Number of files to return (default: 20)
  - `offset`: Pagination offset
- **Response (200):**
```json
{
  "success": true,
  "count": 5,
  "files": [
    {
      "fileId": "file_123",
      "fileName": "report.pdf",
      "fileSize": 2048576,
      "fileType": "application/pdf",
      "uploadedAt": "2026-07-14T10:00:00Z",
      "printCount": 3
    }
  ]
}
```

#### 4.3 Get File Details
- **Endpoint:** `GET /files/:fileId`
- **Description:** Get details about a specific file
- **Headers:** Requires Authorization token
- **Response (200):**
```json
{
  "success": true,
  "file": {
    "fileId": "file_123",
    "fileName": "report.pdf",
    "fileSize": 2048576,
    "fileType": "application/pdf",
    "pages": 15,
    "uploadedAt": "2026-07-14T10:00:00Z",
    "printCount": 3,
    "printJobs": ["job_001", "job_002"]
  }
}
```

#### 4.4 Delete File
- **Endpoint:** `DELETE /files/:fileId`
- **Description:** Delete a file from the system
- **Headers:** Requires Authorization token
- **Response (200):**
```json
{
  "success": true,
  "message": "File deleted successfully"
}
```

#### 4.5 Download File
- **Endpoint:** `GET /files/download/:fileId`
- **Description:** Download the original file
- **Headers:** Requires Authorization token
- **Response:** File binary stream

---

### 5. ADMIN ROUTES (`/api/admin`)

#### 5.1 Get Dashboard Statistics (Admin Only)
- **Endpoint:** `GET /admin/dashboard`
- **Description:** Get overall system statistics
- **Headers:** Requires Authorization token with admin role
- **Response (200):**
```json
{
  "success": true,
  "statistics": {
    "totalUsers": 150,
    "activeUsers": 45,
    "totalPrinters": 12,
    "activePrinters": 10,
    "totalPrintJobs": 5432,
    "jobsToday": 234,
    "jobsInQueue": 8,
    "averagePrintTime": "4.5 minutes",
    "successRate": "98.5%",
    "totalPagesPrinted": 125432
  }
}
```

#### 5.2 Get All Users (Admin Only)
- **Endpoint:** `GET /admin/users`
- **Description:** List all users in the system
- **Headers:** Requires Authorization token with admin role
- **Query Parameters:**
  - `department`: Filter by department
  - `status`: Filter by status (active, inactive)
  - `limit`: Number of users to return
- **Response (200):**
```json
{
  "success": true,
  "count": 150,
  "users": [
    {
      "userId": "user_123",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "department": "Marketing",
      "status": "active",
      "createdAt": "2026-06-01T10:00:00Z"
    }
  ]
}
```

#### 5.3 Deactivate User (Admin Only)
- **Endpoint:** `PATCH /admin/users/:userId/deactivate`
- **Description:** Deactivate a user account
- **Headers:** Requires Authorization token with admin role
- **Request Body:**
```json
{
  "reason": "User left company"
}
```
- **Response (200):**
```json
{
  "success": true,
  "message": "User deactivated successfully"
}
```

#### 5.4 Get Print Job Reports (Admin Only)
- **Endpoint:** `GET /admin/reports/print-jobs`
- **Description:** Get comprehensive print job reports
- **Headers:** Requires Authorization token with admin role
- **Query Parameters:**
  - `startDate`: Start date (ISO format)
  - `endDate`: End date (ISO format)
  - `printer`: Filter by printer ID
- **Response (200):**
```json
{
  "success": true,
  "report": {
    "period": "2026-07-01 to 2026-07-14",
    "totalJobs": 1234,
    "successfulJobs": 1215,
    "failedJobs": 19,
    "totalPagesPrinted": 45678,
    "averagePrintTime": "4.2 minutes",
    "costPerPage": 0.05,
    "totalCost": 2283.90,
    "topUsers": [
      {
        "userId": "user_001",
        "name": "John Doe",
        "jobsSubmitted": 45,
        "pagesPrinted": 234
      }
    ],
    "printerUsage": [
      {
        "printerId": "printer_001",
        "name": "HP LaserJet Pro",
        "jobsProcessed": 234,
        "pagesPrinted": 5678
      }
    ]
  }
}
```

#### 5.5 System Settings (Admin Only)
- **Endpoint:** `GET /admin/settings`
- **Description:** Get system configuration settings
- **Headers:** Requires Authorization token with admin role
- **Response (200):**
```json
{
  "success": true,
  "settings": {
    "maxFileSize": 104857600,
    "maxPrintJobsPerUser": 100,
    "defaultPageCost": 0.05,
    "colorPageCost": 0.10,
    "maintenanceMode": false,
    "autoDeleteDays": 30,
    "queueTimeout": 3600
  }
}
```

#### 5.6 Update System Settings (Admin Only)
- **Endpoint:** `PUT /admin/settings`
- **Description:** Update system configuration
- **Headers:** Requires Authorization token with admin role
- **Request Body:**
```json
{
  "maxFileSize": 104857600,
  "defaultPageCost": 0.05,
  "maintenanceMode": false
}
```
- **Response (200):**
```json
{
  "success": true,
  "message": "Settings updated successfully"
}
```

---

## Error Handling

All error responses follow this format:

```json
{
  "success": false,
  "message": "Error description",
  "errorCode": "ERROR_CODE",
  "details": { /* additional error information */ }
}
```

### Common HTTP Status Codes
- `200 OK` - Request successful
- `201 Created` - Resource created successfully
- `400 Bad Request` - Invalid request parameters
- `401 Unauthorized` - Missing or invalid authentication token
- `403 Forbidden` - User lacks permission for this action
- `404 Not Found` - Resource not found
- `409 Conflict` - Resource conflict (e.g., user already exists)
- `500 Internal Server Error` - Server error

---

## Rate Limiting
- General endpoints: 100 requests per minute per user
- File upload: 10 requests per minute per user
- Admin endpoints: 50 requests per minute per admin user

---

## Webhooks (Optional)
The system can send webhooks for:
- Print job status changes
- Printer status changes
- File upload completion
- Print job completion

Configure webhooks in admin settings.

---

## Best Practices
1. Always include error handling for network failures
2. Implement request timeouts (recommended: 30 seconds)
3. Use exponential backoff for retries
4. Cache printer list client-side to reduce API calls
5. Implement polling for print job status (recommended: every 5 seconds while printing)
6. Store authentication tokens securely
7. Validate file types before upload
8. Implement proper logging for debugging

---

## Version
API Version: 1.0.0
Last Updated: July 2026
