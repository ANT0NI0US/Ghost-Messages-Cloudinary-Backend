# Ghost Messages: API

REST API for **Ghost Messages**, an anonymous messaging app. Share your link, receive messages with no name attached, and if a sender wrote with their account, ask them to talk. They decide whether to accept.

Built with **Node.js, Express 5, MongoDB (Mongoose), Redis and Cloudinary**. Every response, validation error and email is available in **Arabic and English**.

| | |
|---|---|
| Live app | [ghost-messages-cloudinary-frontend.vercel.app](https://ghost-messages-cloudinary-frontend.vercel.app/) |
| API base URL | [ghost-messages-cloudinary.vercel.app](https://ghost-messages-cloudinary.vercel.app/) |
| Web client (React) | [ANT0NI0US/Ghost-Messages-Cloudinary-Frontend](https://github.com/ANT0NI0US/Ghost-Messages-Cloudinary-Frontend) |
| Demo video | [Watch on LinkedIn](https://lnkd.in/p/eFTp7mVX) |

## Features

**Messaging**
- Public profile link: anyone can send a message, with or without an account.
- Anonymous or named messages, with image / PDF attachments.
- The receiver can ask a named sender to chat. The sender accepts or declines.
- Conversations with text and image attachments once a request is accepted.

**Accounts**
- Sign up with email verification by OTP, or sign in with Google.
- Optional two-step login: a code by email at every login.
- Forgot password by code, or by a one-time email link.
- Profile photo and up to 5 cover images, stored on Cloudinary.
- Admin role: list users, archive / restore accounts, delete archived accounts.

**Security**
- JWT access and refresh tokens, separate signatures for users and admins, automatic token rotation.
- Log out on this device or on all devices: revoked tokens are rejected on every request (Redis).
- Login brute-force protection: 5 failed attempts per 5 minutes per IP and route, reset on success.
- Global rate limiting backed by Redis.
- Passwords hashed with Argon2 (bcrypt supported). Phone numbers encrypted with AES-256-CBC.
- OTP codes stored hashed, with expiry, attempt limits and temporary blocking.
- Uploads checked by their real file type, not the extension.
- Request validation with Zod, errors returned per field.
- Helmet, CORS and centralized error handling.

**Platform**
- Bilingual responses: send `accept-language: 0` (Arabic) or `1` (English).
- HTML email templates in both languages (OTP, two-step code, reset link, new-user notification).
- User profiles cached in Redis, refreshed when the profile changes through the API.

## Tech stack

| Area | Tools |
|---|---|
| Runtime | Node.js 24, Express 5, ES modules |
| Database | MongoDB with Mongoose 9 |
| Cache, rate limits, OTP, revoked tokens | Redis |
| Files | Multer, Cloudinary, file-type |
| Auth | jsonwebtoken, google-auth-library, argon2, bcrypt |
| Validation | Zod 4 |
| Email | Nodemailer |
| Security | Helmet, express-rate-limit, CORS |

## Project structure

```
src/
├─ main.js                 app setup, middleware, routes
├─ modules/                one folder per feature: controller · service · validation
│  ├─ auth/
│  ├─ user/
│  ├─ message/
│  ├─ request/
│  └─ conversation/
├─ middleware/             authentication · authorization · validation · language · multer · errors
├─ common/
│  ├─ security/            token · hash · encryption
│  ├─ services/            Redis cache
│  ├─ translate/           ar.json · en.json
│  ├─ events/              email events
│  ├─ enum/
│  ├─ exceptions/
│  └─ utils/               cloudinary · email (templates) · multer · limiter
└─ DB/                     models · repository · connection · redis.connection
config/
├─ config.service.js       reads the environment
└─ .env.example            every variable the app needs
```

## API

### Base URL

```
https://your-api-url.com
```

All paths below are relative to this base URL (e.g. `POST https://your-api-url.com/auth/login`).

### Authentication

Most endpoints require a bearer access token:

```
Authorization: Bearer <accessToken>
```

Obtain a token via **Login**, **Signup with Gmail**, **Confirm Email**, or **Login Confirmation** (2-step) — each of these returns an `access_token` / `refresh_token` pair on success. Send the access token on subsequent requests; when it's close to expiring, exchange it for a new pair with `POST /auth/rotate-token` using the **refresh** token instead.

#### Response envelope

Every response shares one of two shapes:

**Success:**
```json
{
  "status_code": 200,
  "message": "Human-readable message",
  "data": {}
}
```
`data` is omitted for actions that return no payload (e.g. "Logged out successfully").

**Error:**
```json
{
  "status_code": 400,
  "message": "Human-readable message",
  "issues": []
}
```
`issues` is only present on `400` validation errors (powered by Zod), and is an array of `{ "path": [...], "message": "..." }` entries, one per invalid field.

**Rate limiting:** routes protected by a generic rate limiter return a success-shaped `429` body:
```json
{ "status_code": 429, "message": "Too many requests, please try again later" }
```
Some OTP-specific limits (wrong attempts, resend limits) return their own, more specific `429` message instead — see each endpoint below.

---

### Table of Contents

- [Auth](#auth)
- [User](#user)
- [Message](#message)
- [Request](#request)
- [Conversation](#conversation)

---

### Auth

#### POST /auth/signup-with-gmail

Login or signup using a Google ID token (RS256 JWT) obtained from Google Sign-In on the client. If the email already exists it logs the user in (`200`); otherwise it creates a new account (`201`).

**Auth:** None (public)

```json
{
  "idToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6ImFiYzEyMyJ9...<RS256 JWT from Google>...SIGNATURE"
}
```

**Responses**

| Code | Meaning |
|---|---|
| 201 | New account created from the Google token; returns `access_token` / `refresh_token` |
| 200 | Email already registered; logged in, returns `access_token` / `refresh_token` |
| 400 | Validation error — malformed/invalid Google token |
| 403 | Account has been archived |
| 409 | Email already registered with a different sign-in method |

<details>
<summary>Example responses</summary>

`201 Created`
```json
{
  "status_code": 201,
  "message": "User signed up with Gmail successfully",
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

`400 Bad Request`
```json
{
  "status_code": 400,
  "message": "Validation error",
  "issues": [{ "path": ["idToken"], "message": "Invalid Google token" }]
}
```

`403 Forbidden`
```json
{ "status_code": 403, "message": "This account has been archived" }
```

`409 Conflict`
```json
{ "status_code": 409, "message": "This email is registered with a different sign-in method" }
```
</details>

#### POST /auth/signup

Create a new account with email/password. `username` must contain two words (first + last name). `gender`: `0` = male, `1` = female. Sends an email confirmation OTP after signup.

**Auth:** None (public)

```json
{
  "email": "jane.doe@gmail.com",
  "password": "Str0ng!Pass",
  "confirmPassword": "Str0ng!Pass",
  "username": "Jane Doe",
  "phone": "+201234567890",
  "DOB": "1995-05-20",
  "gender": 1
}
```

**Responses**

| Code | Meaning |
|---|---|
| 201 | Account created, verification code emailed |
| 400 | Validation error (e.g. password mismatch, malformed username) |
| 403 | Account has been archived |
| 409 | Email already exists |

<details>
<summary>Example responses</summary>

`201 Created`
```json
{ "status_code": 201, "message": "Account created successfully, a verification code has been sent to your email" }
```

`400 Bad Request`
```json
{
  "status_code": 400,
  "message": "Validation error",
  "issues": [
    { "path": ["confirmPassword"], "message": "Password does not match confirm password" },
    { "path": ["username"], "message": "Username must include 2 parts (first name and last name)" }
  ]
}
```

`403 Forbidden`
```json
{ "status_code": 403, "message": "This account has been archived" }
```

`409 Conflict`
```json
{ "status_code": 409, "message": "Email already exists" }
```
</details>

#### PATCH /auth/confirm-email

Confirm the signup email using the OTP sent to the user's inbox. Returns access/refresh tokens on success.

**Auth:** None (public)

```json
{ "email": "jane.doe@gmail.com", "otp": "482913" }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Email confirmed; returns `access_token` / `refresh_token` |
| 400 | Invalid or expired OTP |
| 429 | Too many wrong OTP attempts — a new code must be requested |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "Email confirmed successfully",
  "data": { "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...", "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." }
}
```

`400 Bad Request`
```json
{ "status_code": 400, "message": "Invalid verification code" }
```

`429 Too Many Requests`
```json
{ "status_code": 429, "message": "Too many wrong attempts, please request a new verification code" }
```
</details>

#### PATCH /auth/resend-confirm-email

Resends the email confirmation OTP. Rate-limited to 5 requests per 15 minutes per IP+route. Always responds with the generic message, even if the email isn't registered, to avoid account enumeration.

**Auth:** None (public)

```json
{ "email": "jane.doe@gmail.com" }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Generic success (account may or may not exist) |
| 409 | A previously-sent OTP is still valid |
| 429 | OTP send limit reached, or the route's own rate limit was hit |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{ "status_code": 200, "message": "If this email is registered, a verification code will be sent to it shortly" }
```

`409 Conflict`
```json
{ "status_code": 409, "message": "A valid verification code already exists, please try again later" }
```

`429 Too Many Requests`
```json
{ "status_code": 429, "message": "You have reached the verification code request limit" }
```
</details>

#### POST /auth/login

Login with email/password. Rate-limited to 5 attempts per 5 minutes per IP+route (successful requests are not counted). If two-step verification is enabled, no tokens are returned and an OTP is emailed instead.

**Auth:** None (public)

```json
{ "email": "jane.doe@gmail.com", "password": "Str0ng!Pass" }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Logged in (returns tokens) — or, if 2-step verification is enabled, an OTP was emailed instead (no tokens) |
| 400 | Validation error |
| 403 | Invalid email or password |
| 429 | Maximum login attempts reached |

<details>
<summary>Example responses</summary>

`200 OK` (logged in)
```json
{
  "status_code": 200,
  "message": "User logged in successfully",
  "data": { "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...", "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." }
}
```

`200 OK` (2-step verification required)
```json
{ "status_code": 200, "message": "Verification code sent successfully" }
```

`400 Bad Request`
```json
{
  "status_code": 400,
  "message": "Validation error",
  "issues": [{ "path": ["password"], "message": "Password must be at least 8 characters" }]
}
```

`403 Forbidden`
```json
{ "status_code": 403, "message": "Invalid email or password" }
```

`429 Too Many Requests`
```json
{ "status_code": 429, "message": "You have reached the maximum number of login attempts" }
```
</details>

#### PATCH /auth/login-confirmation

Confirms the OTP sent during login when two-step verification is enabled, then returns access/refresh tokens.

**Auth:** None (public)

```json
{ "email": "jane.doe@gmail.com", "otp": "482913" }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | OTP confirmed; returns `access_token` / `refresh_token` |
| 400 | Invalid OTP |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "User logged in successfully",
  "data": { "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...", "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." }
}
```

`400 Bad Request`
```json
{ "status_code": 400, "message": "Invalid verification code" }
```
</details>

#### POST /auth/enable-two-step-verification

Sends an OTP to the logged-in user's email to confirm enabling two-step verification.

**Auth:** Bearer access token required

_No request body._

**Responses**

| Code | Meaning |
|---|---|
| 200 | OTP sent |
| 401 | Missing or invalid token |
| 409 | Two-step verification is already enabled |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{ "status_code": 200, "message": "Verification code sent successfully" }
```

`401 Unauthorized`
```json
{ "status_code": 401, "message": "Unauthorized account" }
```

`409 Conflict`
```json
{ "status_code": 409, "message": "Two step verification is already enabled for this account" }
```
</details>

#### PATCH /auth/confirm-two-step-verification

Confirms the OTP and permanently enables two-step verification.

**Auth:** Bearer access token required

```json
{ "otp": "482913" }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Two-step verification enabled |
| 401 | Missing or invalid token |
| 409 | Two-step verification is already enabled |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{ "status_code": 200, "message": "Two-step verification has been enabled successfully" }
```

`401 Unauthorized`
```json
{ "status_code": 401, "message": "Unauthorized account" }
```

`409 Conflict`
```json
{ "status_code": 409, "message": "Two step verification is already enabled for this account" }
```
</details>

#### POST /auth/request-forgot-password-code

Sends an OTP for the forgot-password flow. Rate-limited to 5 requests per 15 minutes per IP+route. Generic response regardless of whether the account exists.

**Auth:** None (public)

```json
{ "email": "jane.doe@gmail.com" }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Generic success (account may or may not exist) |
| 429 | OTP send limit reached |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{ "status_code": 200, "message": "If this email is registered, a verification code will be sent to it shortly" }
```

`429 Too Many Requests`
```json
{ "status_code": 429, "message": "You have reached the verification code request limit" }
```
</details>

#### POST /auth/verify-forgot-password-code

Verifies the forgot-password OTP before allowing the password reset step.

**Auth:** None (public)

```json
{ "email": "jane.doe@gmail.com", "otp": "482913" }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Code confirmed |
| 400 | Invalid OTP |
| 429 | Too many wrong OTP attempts |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{ "status_code": 200, "message": "Verification code confirmed successfully" }
```

`400 Bad Request`
```json
{ "status_code": 400, "message": "Invalid verification code" }
```

`429 Too Many Requests`
```json
{ "status_code": 429, "message": "Too many wrong attempts, please request a new verification code" }
```
</details>

#### PATCH /auth/reset-password

Resets the password after the OTP has been verified. Also revokes all existing sessions.

**Auth:** None (public)

```json
{
  "email": "jane.doe@gmail.com",
  "otp": "482913",
  "password": "N3wStr0ng!Pass",
  "confirmPassword": "N3wStr0ng!Pass"
}
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Password reset successfully |
| 400 | Validation error (password mismatch) or invalid OTP |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{ "status_code": 200, "message": "Password reset successfully" }
```

`400 Bad Request`
```json
{
  "status_code": 400,
  "message": "Validation error",
  "issues": [{ "path": ["confirmPassword"], "message": "Password does not match confirm password" }]
}
```
</details>

#### POST /auth/forgot-password

Alternative to the OTP flow: emails a password-reset link containing a one-time token. Unlike the OTP endpoints, this one **does** reveal if the account doesn't exist (`404`).

**Auth:** None (public)

```json
{ "email": "jane.doe@gmail.com" }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Reset link emailed |
| 404 | No account with this email |
| 409 | A reset link was already sent and is still valid |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{ "status_code": 200, "message": "A reset password link has been sent to your email" }
```

`404 Not Found`
```json
{ "status_code": 404, "message": "Invalid account" }
```

`409 Conflict`
```json
{ "status_code": 409, "message": "A reset password link has already been sent, please check your email or try again later" }
```
</details>

#### PATCH /auth/reset-password/:token

`:token` is the 64-char hex token from the reset-password link emailed by `/auth/forgot-password`.

**Auth:** None (public — the token itself is the credential)

```json
{ "password": "N3wStr0ng!Pass", "confirmPassword": "N3wStr0ng!Pass" }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Password reset successfully |
| 400 | Link invalid/expired, or `:token` fails validation |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{ "status_code": 200, "message": "Password reset successfully" }
```

`400 Bad Request`
```json
{ "status_code": 400, "message": "The reset password link is invalid or has expired" }
```
</details>

#### POST /auth/rotate-token

Requires a valid **refresh** token (not access) in the `Authorization` header. Issues a new access/refresh token pair and revokes the old one. Can only be called once the current access token is close to expiring.

**Auth:** Bearer refresh token required

_No request body._

**Responses**

| Code | Meaning |
|---|---|
| 200 | New token pair issued |
| 401 | Missing or invalid refresh token |
| 409 | Called too early — the current access token is still valid |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "New tokens generated successfully",
  "data": { "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...", "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." }
}
```

`401 Unauthorized`
```json
{ "status_code": 401, "message": "Unauthorized account" }
```

`409 Conflict`
```json
{ "status_code": 409, "message": "Cannot create new login credentials while the current access token is still valid" }
```
</details>

#### POST /auth/logout

Requires authentication (Bearer only, Basic not allowed). `action`: `0` = DEVICE (revoke only the current token, default), `1` = ALL (revoke every device/session).

**Auth:** Bearer access token required

```json
{ "action": 0 }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Logged out successfully |
| 401 | Missing or invalid token |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{ "status_code": 200, "message": "Logged out successfully" }
```

`401 Unauthorized`
```json
{ "status_code": 401, "message": "Unauthorized account" }
```
</details>

---

### User

#### GET /user/profile

Returns the logged-in user's profile (phone is decrypted).

**Auth:** Bearer access token required

**Responses**

| Code | Meaning |
|---|---|
| 200 | Profile retrieved |
| 401 | Missing or invalid token |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "User retrieved successfully",
  "data": {
    "_id": "65412abcdef1234567890ab",
    "firstName": "Jane",
    "lastName": "Doe",
    "email": "jane.doe@gmail.com",
    "phone": "+201234567890",
    "DOB": "1995-05-20T00:00:00.000Z",
    "image": { "public_id": "ghost_messages/users/65412abcdef1234567890ab/abcde", "secure_url": "https://res.cloudinary.com/demo/image/upload/v1700000000/ghost_messages/users/65412abcdef1234567890ab/abcde.jpg" },
    "coverImages": [],
    "gender": 1,
    "role": 0,
    "provider": 0,
    "twoStepVerification": false,
    "status": 1,
    "username": "Jane Doe",
    "createdAt": "2026-01-10T10:00:00.000Z",
    "updatedAt": "2026-01-10T10:00:00.000Z"
  }
}
```

`401 Unauthorized`
```json
{ "status_code": 401, "message": "Unauthorized account" }
```
</details>

#### GET /user/all

Requires authentication + **ADMIN** role. Query params: `page`, `limit`, `type` (`0` = ARCHIVE, `1` = ACTIVE, `2` = ALL, default `2`). Password and phone are excluded from the list.

**Auth:** Bearer access token + ADMIN role

Example: `GET /user/all?page=1&limit=5&type=2`

**Responses**

| Code | Meaning |
|---|---|
| 200 | Paginated user list |
| 401 | Missing or invalid token |
| 403 | Authenticated but not an admin |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "Users retrieved successfully",
  "data": {
    "totalPages": 3,
    "docsCount": 14,
    "currentPage": 1,
    "limit": 5,
    "docs": [
      {
        "_id": "65412abcdef1234567890ab",
        "firstName": "Jane",
        "lastName": "Doe",
        "email": "jane.doe@gmail.com",
        "DOB": "1995-05-20T00:00:00.000Z",
        "image": { "public_id": "ghost_messages/users/65412abcdef1234567890ab/abcde", "secure_url": "https://res.cloudinary.com/demo/image/upload/v1700000000/ghost_messages/users/65412abcdef1234567890ab/abcde.jpg" },
        "coverImages": [],
        "gender": 1,
        "role": 0,
        "provider": 0,
        "twoStepVerification": false,
        "status": 1,
        "username": "Jane Doe",
        "createdAt": "2026-01-10T10:00:00.000Z",
        "updatedAt": "2026-01-10T10:00:00.000Z"
      }
    ],
    "hasNextPage": true,
    "hasPreviousPage": false
  }
}
```

`401 Unauthorized`
```json
{ "status_code": 401, "message": "Unauthorized account" }
```

`403 Forbidden`
```json
{ "status_code": 403, "message": "You do not have permission to access this resource" }
```
</details>

#### PATCH /user/update

Requires authentication. All body fields are optional; only sent fields are updated.

**Auth:** Bearer access token required

```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "phone": "+201234567890",
  "DOB": "1995-05-20",
  "gender": 1
}
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Profile updated, returns full user object |
| 400 | Validation error |
| 401 | Missing or invalid token |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "User updated successfully",
  "data": {
    "_id": "65412abcdef1234567890ab",
    "firstName": "Jane",
    "lastName": "Doe",
    "email": "jane.doe@gmail.com",
    "phone": "+201234567890",
    "DOB": "1995-05-20T00:00:00.000Z",
    "image": { "public_id": "ghost_messages/users/65412abcdef1234567890ab/abcde", "secure_url": "https://res.cloudinary.com/demo/image/upload/v1700000000/ghost_messages/users/65412abcdef1234567890ab/abcde.jpg" },
    "coverImages": [],
    "gender": 1,
    "role": 0,
    "provider": 0,
    "twoStepVerification": false,
    "status": 1,
    "username": "Jane Doe",
    "createdAt": "2026-01-10T10:00:00.000Z",
    "updatedAt": "2026-01-10T10:00:00.000Z"
  }
}
```

`400 Bad Request`
```json
{
  "status_code": 400,
  "message": "Validation error",
  "issues": [{ "path": ["phone"], "message": "Invalid phone number, use international format like +201234567890" }]
}
```

`401 Unauthorized`
```json
{ "status_code": 401, "message": "Unauthorized account" }
```
</details>

#### GET /user/:userId/share-profile

Public endpoint (no authentication). Returns a trimmed-down profile (`firstName`, `lastName`, `image`, `coverImages`, `gender`) for sharing a user's profile link.

**Auth:** None (public)

**Responses**

| Code | Meaning |
|---|---|
| 200 | Trimmed profile returned |
| 400 | `:userId` fails validation |
| 404 | No such user |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "User retrieved successfully",
  "data": {
    "_id": "65412abcdef1234567890ab",
    "firstName": "Jane",
    "lastName": "Doe",
    "image": { "public_id": "ghost_messages/users/65412abcdef1234567890ab/abcde", "secure_url": "https://res.cloudinary.com/demo/image/upload/v1700000000/ghost_messages/users/65412abcdef1234567890ab/abcde.jpg" },
    "coverImages": [],
    "gender": 1
  }
}
```

`400 Bad Request`
```json
{
  "status_code": 400,
  "message": "Validation error",
  "issues": [{ "path": ["userId"], "message": "Invalid user id" }]
}
```

`404 Not Found`
```json
{ "status_code": 404, "message": "Invalid user" }
```
</details>

#### PATCH /user/profile-image

Requires authentication. Uploads a single image to Cloudinary (field name `attachment`, max 5MB). Deletes the previous profile image from Cloudinary if one existed.

**Auth:** Bearer access token required

Request: `multipart/form-data`

| Field | Type | Notes |
|---|---|---|
| `attachment` | file | required, max 5MB |

**Responses**

| Code | Meaning |
|---|---|
| 200 | Image uploaded, returns Cloudinary asset |
| 400 | File too large |
| 401 | Missing or invalid token |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "Profile image updated successfully",
  "data": { "public_id": "ghost_messages/users/65412abcdef1234567890ab/f3a9c1", "secure_url": "https://res.cloudinary.com/demo/image/upload/v1700000000/ghost_messages/users/65412abcdef1234567890ab/f3a9c1.jpg" }
}
```

`400 Bad Request`
```json
{ "status_code": 400, "message": "File is too large" }
```

`401 Unauthorized`
```json
{ "status_code": 401, "message": "Unauthorized account" }
```
</details>

#### PATCH /user/cover-images

Requires authentication. Uploads 1-5 images to Cloudinary (field name `attachments`, max 5MB each). Replaces all previous cover images.

**Auth:** Bearer access token required

Request: `multipart/form-data`

| Field | Type | Notes |
|---|---|---|
| `attachments` | file[] | 1-5 files, max 5MB each |

**Responses**

| Code | Meaning |
|---|---|
| 200 | Cover images replaced |
| 400 | Too many/invalid files |
| 401 | Missing or invalid token |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "Cover images updated successfully",
  "data": [{ "public_id": "ghost_messages/users/65412abcdef1234567890ab/covers/a1b2c3", "secure_url": "https://res.cloudinary.com/demo/image/upload/v1700000000/ghost_messages/users/65412abcdef1234567890ab/covers/a1b2c3.jpg" }]
}
```

`400 Bad Request`
```json
{
  "status_code": 400,
  "message": "Validation error",
  "issues": [{ "path": ["files"], "message": "Invalid value" }]
}
```

`401 Unauthorized`
```json
{ "status_code": 401, "message": "Unauthorized account" }
```
</details>

#### DELETE /user/profile-image

Requires authentication. Removes the profile image (and deletes it from Cloudinary).

**Auth:** Bearer access token required

**Responses**

| Code | Meaning |
|---|---|
| 200 | Profile image deleted |
| 401 | Missing or invalid token |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{ "status_code": 200, "message": "Profile image deleted successfully" }
```

`401 Unauthorized`
```json
{ "status_code": 401, "message": "Unauthorized account" }
```
</details>

#### DELETE /user/:userId

Requires authentication + **ADMIN** role. The target user must already be ARCHIVED. An admin cannot delete another admin or their own account. Also removes the user's Cloudinary folder.

**Auth:** Bearer access token + ADMIN role

**Responses**

| Code | Meaning |
|---|---|
| 200 | User deleted |
| 400 | Attempted to delete own account |
| 403 | Target user is an admin |
| 404 | No such user |
| 409 | Target must be archived before it can be deleted |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{ "status_code": 200, "message": "User deleted successfully" }
```

`400 Bad Request`
```json
{ "status_code": 400, "message": "You can't delete your own account" }
```

`403 Forbidden`
```json
{ "status_code": 403, "message": "You do not have permission to access this resource" }
```

`404 Not Found`
```json
{ "status_code": 404, "message": "Invalid user" }
```

`409 Conflict`
```json
{ "status_code": 409, "message": "The account must be archived before it can be deleted" }
```
</details>

#### PATCH /user/:userId/status

Requires authentication + **ADMIN** role. `status`: `0` = ARCHIVE, `1` = ACTIVE. An admin cannot change their own status or another admin's status.

**Auth:** Bearer access token + ADMIN role

```json
{ "status": 0 }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Status updated |
| 400 | Attempted to change own status |
| 404 | No such user |
| 409 | Account already has this status |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "User status updated successfully",
  "data": { "userId": "65412abcdef1234567890ab", "status": 0, "changeStatusAt": "2026-12-02T10:00:00.000Z" }
}
```

`400 Bad Request`
```json
{ "status_code": 400, "message": "You can't change the status of your own account" }
```

`404 Not Found`
```json
{ "status_code": 404, "message": "Invalid user" }
```

`409 Conflict`
```json
{ "status_code": 409, "message": "The account already has this status" }
```
</details>

---

### Message

#### POST /message

Authentication is **optional**: if an `Authorization: Bearer <token>` header is sent it is used, otherwise the message is created anonymously (no `senderId`). Either `content` or at least one attachment is required. Attachments upload to Cloudinary (field name `attachments`, up to 10 files).

**Auth:** Optional Bearer token (anonymous if omitted)

Request: `multipart/form-data`

| Field | Type | Notes |
|---|---|---|
| `receiverId` | text | required |
| `content` | text | required unless an attachment is sent |
| `attachments` | file[] | up to 10 files |

**Responses**

| Code | Meaning |
|---|---|
| 201 | Message created (anonymously, or with `senderId` if authenticated) |
| 400 | Validation error — no content and no attachment |
| 404 | Receiver does not exist |

<details>
<summary>Example responses</summary>

`201 Created` (anonymous)
```json
{
  "status_code": 201,
  "message": "Message sent successfully",
  "data": {
    "_id": "65498abcdef1234567890cd",
    "content": "Hey, I really liked your profile!",
    "attachments": [],
    "time": "2026-12-02T09:30:00.000Z",
    "senderId": null,
    "receiverId": { "_id": "65499abcdef1234567890ef", "firstName": "Mickey", "lastName": "Mouse" }
  }
}
```

`400 Bad Request`
```json
{
  "status_code": 400,
  "message": "Validation error",
  "issues": [{ "path": ["content"], "message": "Message must include content or at least one attachment" }]
}
```

`404 Not Found`
```json
{ "status_code": 404, "message": "Invalid receiver id" }
```
</details>

#### GET /message/all

Requires authentication. `type`: `0` = RECEIVER (default, messages addressed to me), `1` = SENDER (messages I sent), `2` = ALL.

**Auth:** Bearer access token required

Example: `GET /message/all?type=0&page=1&limit=5`

**Responses**

| Code | Meaning |
|---|---|
| 200 | Paginated message list |
| 401 | Missing or invalid token |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "Messages retrieved successfully",
  "data": {
    "totalPages": 1,
    "docsCount": 2,
    "currentPage": 1,
    "limit": 5,
    "docs": [
      {
        "_id": "65498abcdef1234567890cd",
        "content": "Hey, I really liked your profile!",
        "attachments": [],
        "time": "2026-12-02T09:30:00.000Z",
        "senderId": null,
        "receiverId": { "_id": "65499abcdef1234567890ef", "firstName": "Mickey", "lastName": "Mouse" }
      }
    ],
    "hasNextPage": false,
    "hasPreviousPage": false
  }
}
```

`401 Unauthorized`
```json
{ "status_code": 401, "message": "Unauthorized account" }
```
</details>

#### GET /message/:messageId

Requires authentication. Only the receiver of the message can retrieve it.

**Auth:** Bearer access token required

**Responses**

| Code | Meaning |
|---|---|
| 200 | Message retrieved |
| 404 | No such message (or caller isn't the receiver) |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "Message retrieved successfully",
  "data": {
    "_id": "65498abcdef1234567890cd",
    "content": "Hey, I really liked your profile!",
    "attachments": [],
    "time": "2026-12-02T09:30:00.000Z",
    "senderId": { "_id": "65412abcdef1234567890ab", "firstName": "Jane", "lastName": "Doe" },
    "receiverId": { "_id": "65499abcdef1234567890ef", "firstName": "Mickey", "lastName": "Mouse" }
  }
}
```

`404 Not Found`
```json
{ "status_code": 404, "message": "No message found" }
```
</details>

#### DELETE /message/:messageId

Requires authentication. Only the receiver can delete the message. Also removes any Cloudinary attachments.

**Auth:** Bearer access token required

**Responses**

| Code | Meaning |
|---|---|
| 200 | Message deleted |
| 404 | No such message (or caller isn't the receiver) |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{ "status_code": 200, "message": "Message deleted successfully" }
```

`404 Not Found`
```json
{ "status_code": 404, "message": "No message found" }
```
</details>

---

### Request

Identity-reveal requests: the **receiver** of an anonymous message can ask the anonymous **sender** to reveal who they are. The sender then accepts or rejects.

#### GET /request/all

Requires authentication. Lists identity-reveal requests sent **to** the logged-in user (as the anonymous sender). `type`: `0` = PENDING, `1` = REJECTED, `2` = ACCEPTED, `3` = ALL (default).

**Auth:** Bearer access token required

Example: `GET /request/all?type=0&page=1&limit=5`

**Responses**

| Code | Meaning |
|---|---|
| 200 | Paginated request list |
| 401 | Missing or invalid token |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "Requests retrieved successfully",
  "data": {
    "totalPages": 1,
    "docsCount": 1,
    "currentPage": 1,
    "limit": 5,
    "docs": [
      {
        "_id": "654a1abcdef1234567890gh",
        "status": 0,
        "targetUserId": "65412abcdef1234567890ab",
        "requesterId": { "_id": "65499abcdef1234567890ef", "firstName": "Mickey", "lastName": "Mouse" },
        "messageId": "65498abcdef1234567890cd",
        "createdAt": "2026-12-02T09:45:00.000Z",
        "updatedAt": "2026-12-02T09:45:00.000Z"
      }
    ],
    "hasNextPage": false,
    "hasPreviousPage": false
  }
}
```

`401 Unauthorized`
```json
{ "status_code": 401, "message": "Unauthorized account" }
```
</details>

#### POST /request/action

Requires authentication. Only the request's target user (the anonymous sender being asked to reveal their identity) can act on it. `action`: `1` = REJECTED, `2` = ACCEPTED. Accepting creates a Conversation.

**Auth:** Bearer access token required

```json
{ "action": 2, "requestId": "654a1abcdef1234567890gh" }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Request accepted/rejected |
| 400 | An action was already taken on this request |
| 404 | No such request |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "Request updated successfully",
  "data": {
    "_id": "654a1abcdef1234567890gh",
    "status": 2,
    "targetUserId": "65412abcdef1234567890ab",
    "requesterId": { "_id": "65499abcdef1234567890ef", "firstName": "Mickey", "lastName": "Mouse" },
    "messageId": "65498abcdef1234567890cd",
    "createdAt": "2026-12-02T09:45:00.000Z",
    "updatedAt": "2026-12-02T09:45:00.000Z"
  }
}
```

`400 Bad Request`
```json
{ "status_code": 400, "message": "An action has already been taken on this request" }
```

`404 Not Found`
```json
{ "status_code": 404, "message": "Request not found" }
```
</details>

#### POST /request/create

Requires authentication. Sent by the message **receiver**, asking the anonymous sender to reveal their identity.

**Auth:** Bearer access token required

```json
{ "messageId": "65498abcdef1234567890cd" }
```

**Responses**

| Code | Meaning |
|---|---|
| 200 | Identity request sent |
| 400 | Message was sent anonymously with no sender, or a request for it was already sent |
| 403 | Caller is not the receiver of the message |
| 404 | No such message |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "Identity request sent successfully",
  "data": {
    "_id": "654a1abcdef1234567890gh",
    "status": 0,
    "targetUserId": "65412abcdef1234567890ab",
    "requesterId": { "_id": "65499abcdef1234567890ef", "firstName": "Mickey", "lastName": "Mouse" },
    "messageId": "65498abcdef1234567890cd",
    "createdAt": "2026-12-02T09:45:00.000Z",
    "updatedAt": "2026-12-02T09:45:00.000Z"
  }
}
```

`400 Bad Request`
```json
{ "status_code": 400, "message": "You have already sent a request for this message" }
```

`403 Forbidden`
```json
{ "status_code": 403, "message": "You do not have permission to access this resource" }
```

`404 Not Found`
```json
{ "status_code": 404, "message": "No message found" }
```
</details>

---

### Conversation

Once an identity request is accepted, the original anonymous message and its replies become a regular, two-participant conversation.

#### GET /conversation/all

Requires authentication. `messageId` is the id of the original anonymous message whose accepted identity-request created this conversation. Only the two conversation participants may view it.

**Auth:** Bearer access token required

Example: `GET /conversation/all?messageId=65498abcdef1234567890cd`

**Responses**

| Code | Meaning |
|---|---|
| 200 | Conversation messages returned |
| 403 | Caller is not a participant |
| 404 | No conversation for this `messageId` |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "Conversation messages retrieved successfully",
  "data": [
    {
      "_id": "654b1abcdef1234567890jk",
      "content": "Hi! Thanks for accepting my request.",
      "attachments": [],
      "time": "2026-12-02T10:15:00.000Z",
      "senderId": { "_id": "65499abcdef1234567890ef", "firstName": "Mickey", "lastName": "Mouse" }
    }
  ]
}
```

`403 Forbidden`
```json
{ "status_code": 403, "message": "You do not have permission to access this resource" }
```

`404 Not Found`
```json
{ "status_code": 404, "message": "Conversation not found" }
```
</details>

#### POST /conversation/create

Requires authentication. Adds a new message to the conversation tied to `messageId`. Either `content` or at least one attachment is required. Attachments upload to Cloudinary (field name `attachments`, up to 10 files).

**Auth:** Bearer access token required

Request: `multipart/form-data`

| Field | Type | Notes |
|---|---|---|
| `messageId` | text | required |
| `content` | text | required unless an attachment is sent |
| `attachments` | file[] | up to 10 files |

**Responses**

| Code | Meaning |
|---|---|
| 200 | Message added to conversation |
| 400 | Validation error — no content and no attachment |
| 403 | Caller is not a participant in this conversation |

<details>
<summary>Example responses</summary>

`200 OK`
```json
{
  "status_code": 200,
  "message": "Message sent successfully",
  "data": {
    "_id": "654b1abcdef1234567890jk",
    "content": "Hi! Thanks for accepting my request.",
    "attachments": [],
    "time": "2026-12-02T10:15:00.000Z",
    "senderId": { "_id": "65499abcdef1234567890ef", "firstName": "Mickey", "lastName": "Mouse" },
    "messages": [
      {
        "_id": "654b1abcdef1234567890jk",
        "content": "Hi! Thanks for accepting my request.",
        "attachments": [],
        "time": "2026-12-02T10:15:00.000Z",
        "senderId": { "_id": "65499abcdef1234567890ef", "firstName": "Mickey", "lastName": "Mouse" }
      }
    ]
  }
}
```

`400 Bad Request`
```json
{
  "status_code": 400,
  "message": "Validation error",
  "issues": [{ "path": ["content"], "message": "Message must include content or at least one attachment" }]
}
```

`403 Forbidden`
```json
{ "status_code": 403, "message": "You do not have permission to access this resource" }
```
</details>

## Getting started

Requirements: Node.js 24, a MongoDB database, a Redis instance, a Cloudinary account and an email account for sending (for Gmail, an app password).

```bash
npm install
cp config/.env.example config/.env.development   # then fill in the values
npm run start:dev
```

`app.listen` in `src/DB/connection.db.js` is commented out for the Vercel deployment: uncomment it to run the API locally on `PORT`.

`config/.env.example` lists every variable:

| Group | Variables |
|---|---|
| App | `PORT`, `APPLICATION_NAME`, `WEBSITE_URL`, `FRONTEND_URL`, `ORIGINS` |
| Database | `DB_URL_ATLAS`, `DB_NAME`, `DB_REDIS_URI` |
| Security | `SALT_ROUND`, `ENC_KEY`, `IV_LENGTH` |
| Tokens | `ACCESS_USER_TOKEN_SIGNATURE`, `ACCESS_ADMIN_TOKEN_SIGNATURE`, `REFRESH_USER_TOKEN_SIGNATURE`, `REFRESH_ADMIN_TOKEN_SIGNATURE`, `ACCESS_TOKEN_EXPIRES_IN`, `REFRESH_TOKEN_EXPIRES_IN` |
| Google sign-in | `WEB_CLIENT_IDS` |
| Email | `APP_EMAIL`, `APP_PASSWORD`, `FACEBOOK`, `TWITTER`, `INSTAGRAM` |
| OTP and limits | `OTP_EXPIRES_TIME`, `BLOCK_OTP_TIME`, `MAX_OTP_TRIALS`, `MAX_OTP_ATTEMPTS`, `MAX_INCORRECT_PASSWORD_ATTEMPTS` |
| Reset link | `RESET_PASSWORD_LINK_EXPIRES_TIME` |
| Pagination and cache | `PAGINATION_LIMIT`, `PAGE`, `USER_PROFILE_CACHE_TTL` |
| Cloudinary | `CLOUD_NAME`, `CLOUD_API_KEY`, `CLOUD_API_SECRET` |

Never commit the real `.env` files: `.gitignore` already excludes them.

## Deployment

The app is exported from `src/main.js` and deployed on **Vercel** as a serverless function (`vercel.json` routes every path to it), with MongoDB Atlas and a hosted Redis. Set the same variables in the Vercel project settings:

- `WEBSITE_URL`: the deployed API URL with no port and no trailing `/` (in development it is `http://localhost:` and the app adds the port).
- `FRONTEND_URL`: the deployed web client, so password-reset links open there.
- `WEB_CLIENT_IDS`: the Google client ID the web client uses.

File uploads go to Cloudinary: Vercel's file system doesn't keep files between requests.

For a regular server, uncomment `app.listen` in `src/DB/connection.db.js` and use `npm run start:prod` (PM2 in cluster mode).

## Author

**Antonious Nasr**, backend developer · [antoniousnasr3@gmail.com](mailto:antoniousnasr3@gmail.com)
