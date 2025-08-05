# 📦 Dropbox Clone (On-Prem) -- Detailed Feature Outline

## 🔐 1. User Authentication & Account Management

**What it does:**\
- Allows users to register, log in, and manage their account.

**Implementation:**\
- Use JWT or session-based login. - Store hashed passwords using
bcrypt. - Middleware to protect API routes.

**Bonus Ideas:**\
- Email verification (optional). - Admin panel to manage users.

------------------------------------------------------------------------

## 📁 2. File & Folder Management

**What it does:**\
- Lets users upload, organize, and manage files/folders.

**Implementation:**\
- Create API endpoints to upload, rename, delete files and folders. -
Use `/uploads/{userId}/...` for local storage. - Maintain folder
metadata in DB.

**Bonus Ideas:**\
- Drag-and-drop UI. - Auto-create nested paths.

------------------------------------------------------------------------

## 📥 3. Local File Storage

**What it does:**\
- Saves user files locally.

**Implementation:**\
- Store files in a dedicated `uploads/` folder. - Use `multer` (Node.js)
or `MultipartFile` (Spring Boot).

**Bonus Ideas:**\
- Prevent duplicates via hash check. - Auto-clean on delete.

------------------------------------------------------------------------

## 📊 4. Storage Quotas & Usage Meter

**What it does:**\
- Restrict how much storage a user can consume.

**Implementation:**\
- Track upload sizes. - Enforce limits per user (e.g., 500MB). - Visual
storage usage bar.

**Bonus Ideas:**\
- Admin controls quota per user.

------------------------------------------------------------------------

## 📂 5. Folder Navigation & Tree View

**What it does:**\
- Browse folders easily with breadcrumbs/tree.

**Implementation:**\
- Store folder structure in DB. - Tree UI in frontend (React/Vue).

**Bonus Ideas:**\
- Folder drag/drop. - Collapsible folders.

------------------------------------------------------------------------

## 📄 6. File Preview & Download

**What it does:**\
- Preview images, text, and PDFs.

**Implementation:**\
- Use preview routes and serve files. - Embed with `<iframe>` or
`<img>`.

**Bonus Ideas:**\
- In-browser text editing. - Thumbnails for images.

------------------------------------------------------------------------

## 🔗 7. File Sharing (Internal)

**What it does:**\
- Share files within the LAN via links.

**Implementation:**\
- Generate hashed link (e.g., `/share/:id`). - Add expiry, password
protection.

**Bonus Ideas:**\
- One-time download. - QR code for mobile.

------------------------------------------------------------------------

## 📜 8. Activity Logs

**What it does:**\
- Logs all key file/user actions.

**Implementation:**\
- Save logs to DB or file. - Fields: action, user, file, timestamp.

**Bonus Ideas:**\
- Admin view of logs. - Email alerts.

------------------------------------------------------------------------

## ⚙️ 9. Admin Panel (Optional)

**What it does:**\
- Admin control over system/users.

**Implementation:**\
- Admin routes. - Role-based access.

**Bonus Ideas:**\
- Usage dashboard. - Orphaned file cleanup.

------------------------------------------------------------------------

## 🌐 10. On-Prem Deployment

**What it does:**\
- Runs entirely on local machines or LAN.

**Implementation:**\
- Use college/local server. - Serve via Docker/Nginx/Node.

**Bonus Ideas:**\
- Offline installer. - LAN-only access.

------------------------------------------------------------------------

## 📦 Summary Table

  ---------------------------------------------------------------------------
  Feature                           Must-Have    Optional   Description
  --------------------------------- ------------ ---------- -----------------
  User Auth (JWT/Sessions)          ✅                      Login/Register
                                                            securely

  File Upload/Download              ✅                      Local file system

  Folder Navigation                 ✅                      Tree/breadcrumb
                                                            UI

  Local File Preview                ✅                      Images, PDFs,
                                                            text

  Storage Quotas                    ✅                      Per-user limit

  Shareable Links (local)                        ✅         Internal sharing

  Activity Logs                                  ✅         User/file
                                                            tracking

  Admin Panel                                    ✅         Manage
                                                            users/files

  On-Prem Deployment                ✅                      Local server/LAN
                                                            only
  ---------------------------------------------------------------------------
