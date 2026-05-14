# 🏰 Royal Villa API

A production-ready **RESTful API** built with **ASP.NET Core 9** following N-Tier architecture principles. The system manages villa listings and their amenities, with advanced authentication, file handling, smart data querying, and a full MVC client.

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/.NET-9.0-512BD4?style=flat-square&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/ASP.NET_Core_Web_API-9.0-0ea5e9?style=flat-square&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/ASP.NET_Core_MVC-9.0-7c3aed?style=flat-square&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/Entity_Framework_Core-9.0.14-6B46C1?style=flat-square&logo=.net&logoColor=white" />
  <img src="https://img.shields.io/badge/ASP.NET_Identity-Auth-111827?style=flat-square" />
  <img src="https://img.shields.io/badge/JWT_Bearer-Security-black?style=flat-square" />
  <img src="https://img.shields.io/badge/AutoMapper-16.1.1-10b981?style=flat-square" />
  <img src="https://img.shields.io/badge/API_Versioning-Asp.Versioning-6366f1?style=flat-square" />
  <img src="https://img.shields.io/badge/Scalar_API_Docs-2.9.0-22c55e?style=flat-square" />
  <img src="https://img.shields.io/badge/Swagger_OpenAPI-6.5.0-16a34a?style=flat-square&logo=swagger&logoColor=white" />
</p>

---

## 🚀 Features

### 🔐 Security & Authentication
- **Advanced JWT Authentication** via ASP.NET Core Identity — role-based access control with `[Authorize]` on protected endpoints
- **Secure Refresh Token** — stateless access tokens paired with long-lived refresh tokens for seamless session management
- **Password hashing & user management** handled entirely by Identity framework

### 📁 File Handling
- **Image & file upload** with server-side validation (type, size, format)
- Uploaded files served via static files middleware from `wwwroot/images/`
- Dedicated `IImageService` abstraction for clean upload logic

### 🔍 Data Querying
- **Filtering** — query villas by name, occupancy, price range, and more
- **Sorting** — order results by any supported field (asc/desc)
- **Pagination** — configurable page size with total count metadata in responses

### 🏗️ Architecture & Code Quality
- **Dynamic Base Services** — generic service layer reduces boilerplate across all resources
- **Service Interface Pattern** — `IAuthService`, `ITokenService`, `IImageService` for clean DI and testability
- **AutoMapper** — decoupled DTO ↔ Model mapping with a dedicated `RoyalVilla.DTO` project
- **Exception Handling** — global exception middleware + action filters for consistent error responses

### 🌐 API & Documentation
- **API Versioning** — multi-version support (`v1`, `v2`) via `Asp.Versioning`
- **Scalar UI** — interactive API docs with JWT auth support at `/scalar`
- **OpenAPI / Swashbuckle** — spec generated per version
- **CORS** — configured for cross-origin client access

### 💻 MVC Client
- Full **ASP.NET Core MVC** web application consuming all API features
- Demonstrates real-world integration of auth flows, file uploads, pagination, and filtering

---

## 🏗️ Project Structure

```
RoyalVilla/
├── Controllers/        # API endpoints (Villas, VillaAmenities, Auth)
├── Data/               # ApplicationDbContext & EF Core config
├── Migrations/         # EF Core database migrations
├── Models/             # Domain models (Villa, VillaAmenities, ApplicationUser)
├── Services/           # Business logic (AuthService, ImageService, TokenService)
│   └── IServices/      # Service interfaces (IAuthService, ITokenService, IImageService)
├── wwwroot/images/     # Static image storage
├── Program.cs          # App configuration & startup pipeline
└── appsettings.json    # App configuration

RoyalVilla.DTO/         # Shared DTO project (VillaDTO, UserDTO, VillaAmentiesDTO, ...)
RoyalVilla.MVC/         # MVC client consuming the API
```

---

## 🔐 Authentication Flow

The API uses a **JWT + Refresh Token** strategy:

1. **Register** → `POST /api/v{version}/auth/register`
2. **Login** → `POST /api/v{version}/auth/login` — returns `accessToken` + `refreshToken`
3. **Use access token** → add `Authorization: Bearer <accessToken>` header
4. **Refresh** → `POST /api/v{version}/auth/refresh` — exchange expired token for a new pair

---

## 📦 API Endpoints

### Auth
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `POST` | `/api/v{version}/auth/register` | Register a new user | ❌ |
| `POST` | `/api/v{version}/auth/login` | Login, returns JWT + refresh token | ❌ |
| `POST` | `/api/v{version}/auth/refresh` | Refresh access token | ❌ |

### Villas
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `GET` | `/api/v{version}/villas` | Get villas (filter / sort / paginate) | ❌ |
| `GET` | `/api/v{version}/villas/{id}` | Get villa by ID | ❌ |
| `POST` | `/api/v{version}/villas` | Create villa (with image upload) | ✅ |
| `PUT` | `/api/v{version}/villas/{id}` | Update villa | ✅ |
| `DELETE` | `/api/v{version}/villas/{id}` | Delete villa | ✅ |

> **Filtering & Pagination example:**
> ```
> GET /api/v1/villas?search=pool&sortBy=price&sortOrder=asc&pageNumber=1&pageSize=10
> ```

### Villa Amenities
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `GET` | `/api/v{version}/villaamenities` | Get all amenities | ❌ |
| `GET` | `/api/v{version}/villaamenities/{id}` | Get amenity by ID | ❌ |
| `POST` | `/api/v{version}/villaamenities` | Add amenity | ✅ |
| `PUT` | `/api/v{version}/villaamenities/{id}` | Update amenity | ✅ |
| `DELETE` | `/api/v{version}/villaamenities/{id}` | Delete amenity | ✅ |

---

<p align="center">
  <img src="https://github.com/user-attachments/assets/5440ae6b-e26b-440d-98f6-f9e99861c4ce" width="800"/>
</p>

<p align="center" style="margin-top: -250px;">
  <img src="https://github.com/user-attachments/assets/f4790540-04ac-421e-bef5-7c2d30ffbdde" width="800"/>
</p>
