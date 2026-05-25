# Blog Backend (Express + MongoDB)

Comprehensive documentation for the BlogApp backend. This project implements a simple blogging platform backend with role-based access control, image upload to Cloudinary, JWT authentication, and soft-delete for articles.

**Contents**
- **Description** — What the application does and architecture overview.
- **Features** — High-level feature list.
- **Getting started** — Quick start, environment variables, install and run.
- **API Endpoints** — All available endpoints grouped by router with input/output examples.
- **Middlewares** — Purpose and usage of each custom middleware.
- **Database schema** — Mongoose models and field descriptions.
- **Services** — Business logic utilities (auth, uploads).
- **Error handling** — How errors are surfaced and handled.
- **Notes & next steps** — Suggestions and possible improvements.

## Description

This backend is built with Node.js, Express and MongoDB (Mongoose). It exposes REST APIs for three user roles: `USER`, `AUTHOR`, and `ADMIN`.

- `USER`: can browse articles, comment on articles, and manage their account.
- `AUTHOR`: can register as an author, create/edit/delete (soft) articles, and restore them.
- `ADMIN`: can view all articles and block/unblock users.

Authentication is handled with JWT stored in an HTTP-only cookie named `token`. Profile images are uploaded to Cloudinary using an in-memory `multer` storage and `upload_stream` approach.

## Features

- Role-based access control via `verifyToken` middleware.
- JWT authentication with 1-hour expiry.
- Password hashing with `bcryptjs`.
- Image upload to Cloudinary (JPG/PNG, max 2MB).
- Article soft-delete via `isArticleActive` flag.
- Comments nested under articles with references to users.
- Admin actions: block/unblock users.
- Input validation via Mongoose schema rules and global error handler.

## Getting started

Prerequisites: Node.js (16+ recommended), MongoDB, Cloudinary account.

1. Install dependencies

```bash
npm install
```

2. Create a `.env` file in the project root with the following variables:

- `PORT` — server port (e.g. `4000`)
- `DB_URL` — MongoDB connection string
- `JWT_SECRET` — secret for signing JWTs
- `CLOUD_NAME`, `API_KEY`, `API_SECRET` — Cloudinary credentials

3. Start the server

```bash
node server.js
```

Development note: `server.js` connects to MongoDB using `process.env.DB_URL` and starts the Express server on `process.env.PORT`.

## Authentication

- Login: POST `/common-api/login` — returns user object and sets `token` cookie.
- Protected endpoints require the `token` cookie to be present. `verifyToken(...roles)` is used to restrict roles.

## API Endpoints

Base route prefixes in `server.js`:
- `/user-api` — end points for regular users
- `/author-api` — endpoints for authors
- `/admin-api` — endpoints for admins
- `/common-api` — shared endpoints (login, auth check, fetch single article, logout, change-password)

Note: All request/response bodies are JSON unless file upload is involved (multipart/form-data).

-- Common

- POST `/common-api/login`
    - Body: `{ "email": "string", "password": "string" }`
    - Response: `200` sets `token` cookie and returns `{ message:"login success", payload: user }`

- GET `/common-api/check-auth`
    - Requires `verifyToken("USER","AUTHOR","ADMIN")`
    - Response: `200` with authenticated user object

- GET `/common-api/articles/:articleId`
    - Requires `verifyToken("USER","AUTHOR","ADMIN")`
    - Response: `200` with article (populated author and comment user fields)

- POST `/common-api/logout`
    - Clears the `token` cookie and returns `200`.

- PUT `/common-api/change-password`
    - Requires valid token (middleware enforces authentication)
    - Body: `{ userId, oldPassword, newPassword }`
    - Response: `200` on success

-- User (`/user-api`)

- POST `/user-api/users` (multipart/form-data)
    - Fields: user details (firstName, lastName, email, password, etc.) and optional `profileImageUrl` file
    - Creates a user with role `USER` and stores the uploaded image in Cloudinary

- GET `/user-api/articles`
    - Requires `verifyToken("USER")`
    - Returns all active articles (populated comment user fields)

- PUT `/user-api/articles` (add comment)
    - Requires `verifyToken("USER")`
    - Body: `{ articleId, user, comment }` where `user` must equal `req.user._id`
    - Pushes a comment into `article.comments` and returns updated article

-- Author (`/author-api`)

- POST `/author-api/users` (multipart/form-data)
    - Similar to user registration but role set to `AUTHOR`

- POST `/author-api/articles`
    - Requires `verifyToken("AUTHOR")`
    - Body: article object `{ author, title, category, content }`
    - Creates and returns the article

- GET `/author-api/articles/:authorId`
    - Requires `verifyToken("AUTHOR")`
    - Returns active articles by the specified author

- PUT `/author-api/articles` (edit article)
    - Requires `verifyToken("AUTHOR")`
    - Body: `{ articleId, title, content, category, author }`
    - Only allowed when the `author` matches the requesting author (middleware enforces role; route checks ownership)

- DELETE `/author-api/articles/authorId/:authorId/articleId/:articleId`
    - Requires `verifyToken("AUTHOR")`
    - Soft-deletes article by setting `isArticleActive:false`

- PATCH `/author-api/articles/authorId/:authorId/articleId/:articleId`
    - Requires `verifyToken("AUTHOR")`
    - Restores a soft-deleted article (`isArticleActive:true`)

-- Admin (`/admin-api`)

- GET `/admin-api/articles`
    - Requires `verifyToken()` (admin role must be validated separately) — returns all articles (including inactive)

- PUT `/admin-api/block-user`
    - Requires `verifyToken()` and `checkAdmin` middleware
    - Body: `{ userId, adminId }` — sets `isActive:false` on the target user

- PUT `/admin-api/unblock-user`
    - Requires `verifyToken()` and `checkAdmin`
    - Body: `{ userId, adminId }` — sets `isActive:true`

## Middlewares

- `verifyToken(...allowedRoles)` (middleware/verifyToken.js)
    - Reads JWT from `req.cookies.token`.
    - Verifies token signature with `process.env.JWT_SECRET`.
    - Ensures the decoded role is in `allowedRoles`. If no roles passed, it only verifies token presence.
    - Attaches `req.user = decodedToken`.
    - Handles `TokenExpiredError` and invalid tokens with proper HTTP statuses.

- `verifyAuthor` (middleware/verifyAuthor.js)
    - Validates that the provided author ID exists and has role `AUTHOR` and `isActive:true`.

- `checkAdmin` (middleware/checkAdmin.js)
    - Verifies provided `adminId` exists and has role `ADMIN`.

- `multer` upload (config/multer.js)
    - Uses memory storage, limits file size to 2MB, and only accepts `image/jpeg` and `image/png`.

## Database Schema (Mongoose)

- User (`models/userModel.js`)
    - `firstName` (String, required)
    - `lastName` (String)
    - `email` (String, required, unique)
    - `password` (String, required) — hashed with bcrypt before save in `authService.register`
    - `profileImageUrl` (String) — Cloudinary URL
    - `role` (String, enum: `AUTHOR` | `USER` | `ADMIN`, required)
    - `isActive` (Boolean, default: `true`)
    - timestamps enabled

- Article (`models/articleModel.js`)
    - `author` (ObjectId ref `user`, required)
    - `title` (String, required)
    - `category` (String, required)
    - `content` (String, required)
    - `comments` (Array of `userCommentSchema`)
        - `user` (ObjectId ref `user`)
        - `comment` (String)
    - `isArticleActive` (Boolean, default: `true`)
    - timestamps enabled

## Services

- `authService.register(userObj)`
    - Validates and creates a new `UserTypeModel` document.
    - Hashes password with `bcrypt.hash(..., 12)`.
    - Returns the created user object with the password removed.

- `authService.authenticate({email,password})`
    - Finds user by email, verifies password with `bcrypt.compare`.
    - Throws `401` errors for invalid email/password.
    - Signs a JWT with `{ _id, role, email }` and expiry `1h`.
    - Returns `{ token, user }` where `user` has no password field.

- `config/cloudinaryUpload.uploadToCloudinary(buffer)`
    - Uploads an in-memory buffer using `cloudinary.uploader.upload_stream`.
    - Used by the registration endpoints to upload profile images.

## Error handling

`server.js` includes a global error handler that:

- Translates Mongoose `ValidationError` and `CastError` into `400` responses.
- Handles duplicate key errors (`code === 11000`) and returns `409` with specific field information.
- For custom errors that set `err.status`, returns that status and message.
- Defaults to `500` for unhandled server errors.

## Security considerations

- JWT is stored in an HTTP-only cookie (`httpOnly: true`) to mitigate XSS token theft.
- Cloudinary upload uses server-side credentials and memory uploads to avoid storing files locally.
- Passwords are hashed using bcrypt with salt rounds.
- `multer` enforces file type and size limits.

## Notes & next steps

- Add rate limiting to public endpoints to protect against brute-force attacks.
- Add email verification and password reset flows.
- Add input sanitization and stricter validation (e.g., `express-validator`).
- Add unit/integration tests and CI configuration.
- Add OpenAPI (Swagger) documentation for automated API docs.

---

If you want, I can also:
- generate an OpenAPI spec from the routes,
- add example cURL commands for each endpoint, or
- create a Postman/Insomnia collection.

