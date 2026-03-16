# JWT Authentication with Custom User Model in Django

A complete step-by-step guide to building a JWT authentication system from scratch.

---

## What is JWT?

A JWT (JSON Web Token) has 3 parts separated by `.`:

```
eyJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxfQ.SflKxwRJSMeKKF2QT4fw
        ↑                      ↑                      ↑
     Header                 Payload               Signature
  (algorithm)            (your data)          (tamper proof)
```

**Header** — algorithm used:
```json
{
    "alg": "HS256",
    "typ": "JWT"
}
```

**Payload** — data stored inside token:
```json
{
    "user_id": 1,
    "exp": 1741234567,
    "iat": 1741230967
}
```

**Signature** — prevents tampering:
```
HMAC_SHA256(base64(header) + "." + base64(payload), SECRET_KEY)
```

> Practice decoding your tokens at [jwt.io](https://jwt.io)

---

## Token Lifecycle

```
User logs in
      │
      ▼
access_token  ──▶ expires in 1 hour   ──▶ use for every API request
refresh_token ──▶ expires in 7 days   ──▶ use to get new access_token
      │
      ▼
access_token expires
      │
      ▼
send refresh_token ──▶ get new access_token + new refresh_token
      │
      ▼
refresh_token expires
      │
      ▼
user must login again
```

---

## Naming Conventions

Following consistent naming conventions is critical for professional Django projects.

---

### Python General Rules

| Type | Convention | Example |
|------|-----------|---------|
| Variables | `snake_case` | `user_id`, `access_token` |
| Functions | `snake_case` | `create_user()`, `validate_email()` |
| Classes | `PascalCase` | `UserManager`, `RegisterSerializer` |
| Constants | `UPPER_SNAKE_CASE` | `VALID_SORT_FIELDS`, `MAX_PAGE_SIZE` |
| Private methods | `_leading_underscore` | `_extract_message()` |
| Files | `snake_case` | `managers.py`, `serializers.py` |

---

### Django Specific Rules

| Type | Convention | Example |
|------|-----------|---------|
| Models | `PascalCase` singular | `User`, `Todo` (not `Users`, `Todos`) |
| Model fields | `snake_case` | `created_at`, `is_active` |
| Managers | `PascalCase` + Manager | `UserManager`, `TodoManager` |
| Serializers | `PascalCase` + Serializer | `RegisterSerializer`, `LoginSerializer` |
| Views | `PascalCase` + View | `RegisterView`, `LoginView` |
| URL names | `kebab-case` | `todo-list-create`, `todo-detail` |
| App names | `snake_case` plural | `users`, `todos` |
| DB table names | `snake_case` plural | `users`, `todos` |

---

### File Naming Rules

```
apps/users/
├── models.py        # always singular snake_case
├── managers.py      # always plural snake_case
├── serializers.py   # always plural snake_case
├── views.py         # always plural snake_case
├── urls.py          # always plural snake_case
├── admin.py         # always singular snake_case
├── apps.py          # always singular snake_case
└── tests.py         # always plural snake_case
```

---

### Variable Naming Examples

```python
# ✅ Good — clear and descriptive
user_id = 1
access_token = "eyJ..."
refresh_token = "eyJ..."
is_active = True
created_at = datetime.now()

# ❌ Bad — unclear abbreviations
uid = 1
at = "eyJ..."
rt = "eyJ..."
active = True
ca = datetime.now()
```

---

### Class Naming Examples

```python
# ✅ Good
class UserManager(BaseUserManager): ...        # Manager
class User(AbstractBaseUser): ...              # Model
class RegisterSerializer(ModelSerializer): ... # Serializer
class LoginView(APIView): ...                  # View
class TodoFilter(FilterSet): ...               # Filter

# ❌ Bad
class Mgr(BaseUserManager): ...               # too short
class user_manager(BaseUserManager): ...      # should be PascalCase
class Register(ModelSerializer): ...          # missing Serializer suffix
class login(APIView): ...                     # should be PascalCase
```

---

## URL Naming Convention

This is one of the most important conventions — it allows you to reference URLs by name instead of hardcoding paths.

---

### URL Structure

```python
# apps/users/urls.py
from django.urls import path
from .views import RegisterView, LoginView

# app_name creates a namespace — groups all URLs under "users:"
app_name = "users"

urlpatterns = [
    # path("url/", View.as_view(), name="url-name")
    #        ↑           ↑               ↑
    #    URL path    View class      URL name (used in reverse())
    path("register/", RegisterView.as_view(), name="register"),
    path("login/",    LoginView.as_view(),    name="login"),
]
```

```python
# config/urls.py
from django.urls import include, path

urlpatterns = [
    # include("app.urls", namespace="namespace")
    #              ↑                   ↑
    #        where to find URLs    namespace prefix
    path("api/v1/auth/", include("apps.users.urls", namespace="users")),
    path("api/v1/todos/", include("apps.todos.urls", namespace="todos")),
]
```

---

### What `app_name` and `namespace` do internally

```python
# Without namespace — URL name is global:
name="register"
# referenced as: reverse("register")

# With namespace — URL name is scoped:
app_name = "users"      # in urls.py
namespace = "users"     # in include()
name = "register"       # in path()

# referenced as: reverse("users:register")
#                           ↑        ↑
#                       namespace   name
```

---

### How to use named URLs

```python
# In views — redirect to a named URL
from django.urls import reverse
url = reverse("users:register")
# returns: "/api/v1/auth/register/"

# In tests — reference URL by name instead of hardcoding
response = client.post(reverse("users:register"), data={...})
response = client.post(reverse("users:login"), data={...})
response = client.get(reverse("todos:todo-list-create"))
response = client.get(reverse("todos:todo-detail", kwargs={"pk": 1}))
```

---

### Why named URLs are better than hardcoded paths

```python
# ❌ Bad — hardcoded path
response = client.post("/api/v1/auth/register/", data={...})
# If you change the URL path, all tests break 💥

# ✅ Good — named URL
response = client.post(reverse("users:register"), data={...})
# If you change the URL path, nothing breaks ✅
# reverse() always returns the correct current path
```

---

### URL naming patterns

```python
# Standard REST naming pattern:
urlpatterns = [
    # List + Create → plural name
    path("",          TodoListCreateView.as_view(),           name="todo-list-create"),

    # Retrieve + Update + Delete → singular name with pk
    path("<int:pk>/", TodoRetrieveUpdateDestroyView.as_view(), name="todo-detail"),
]

# Auth naming pattern:
urlpatterns = [
    path("register/", RegisterView.as_view(), name="register"),
    path("login/",    LoginView.as_view(),    name="login"),
    path("logout/",   LogoutView.as_view(),   name="logout"),
]
```

---

### Full URL naming example

```python
# apps/todos/urls.py
from django.urls import path
from .views import TodoListCreateView, TodoRetrieveUpdateDestroyView

app_name = "todos"   # namespace for all todo URLs

urlpatterns = [
    path("",          TodoListCreateView.as_view(),           name="todo-list-create"),
    path("<int:pk>/", TodoRetrieveUpdateDestroyView.as_view(), name="todo-detail"),
]

# Usage in tests:
reverse("todos:todo-list-create")                    # → "/api/v1/todos/"
reverse("todos:todo-detail", kwargs={"pk": 1})       # → "/api/v1/todos/1/"
```

---

## Step 1 — Install Packages

```bash
pip install django djangorestframework djangorestframework-simplejwt psycopg2-binary
pip freeze > requirements.txt
```

---

## Step 2 — Project Structure

```
myproject/
├── config/
│   ├── __init__.py
│   ├── settings.py       # Django configuration
│   ├── urls.py           # Root URL config
│   └── wsgi.py           # WSGI entry point
├── apps/
│   ├── __init__.py
│   └── users/
│       ├── __init__.py
│       ├── models.py     # User model (database structure)
│       ├── managers.py   # UserManager (how to create users)
│       ├── serializers.py # Request validation and transformation
│       ├── views.py      # Request handling and response
│       ├── urls.py       # URL routing
│       └── apps.py       # App configuration
├── manage.py
└── requirements.txt
```

---

## Step 3 — Create Custom User Manager

**`apps/users/managers.py`**
```python
from django.contrib.auth.models import BaseUserManager


class UserManager(BaseUserManager):
    """
    Custom manager for User model.
    Handles user creation with email instead of username.
    """

    def create_user(self, email: str, password: str, **extra_fields):
        """
        Create and return a regular user.
        Called by: RegisterSerializer.create()

        extra_fields receives any additional model fields like name, phone etc.
        Type of extra_fields: dict
        Example: {"name": "John", "phone": "017xxxxxxxx"}
        """
        if not email:
            raise ValueError("Email is required.")

        # normalize_email() lowercases domain only: Test@GMAIL.COM → Test@gmail.com
        # .lower() lowercases full email: Test@gmail.com → test@gmail.com
        email = self.normalize_email(email).lower()

        # self.model refers to the User model this manager is attached to
        # Creates User instance in memory — NOT saved to DB yet
        user = self.model(email=email, **extra_fields)

        # set_password() hashes the password — NEVER store raw passwords
        # raw: "john1234" → hashed: "pbkdf2_sha256$720000$salt$hash"
        user.set_password(password)

        # save() writes to database
        # using=self._db ensures correct DB connection (important for multi-DB setups)
        user.save(using=self._db)

        return user  # returns User instance

    def create_superuser(self, email: str, password: str, **extra_fields):
        """
        Create and return a superuser.
        Called by: python manage.py createsuperuser
        """
        # setdefault() sets value ONLY if key doesn't already exist
        # Prevents overwriting if caller explicitly passes is_staff=False
        extra_fields.setdefault("is_staff", True)
        extra_fields.setdefault("is_superuser", True)

        # Reuse create_user — no code duplication
        return self.create_user(email, password, **extra_fields)
```

---

## Step 4 — Create Custom User Model

**`apps/users/models.py`**
```python
from django.contrib.auth.models import AbstractBaseUser, PermissionsMixin
from django.db import models
from .managers import UserManager


class User(AbstractBaseUser, PermissionsMixin):
    """
    Custom User model using email instead of username.

    AbstractBaseUser provides:
    - password field
    - set_password(), check_password()
    - is_authenticated property

    PermissionsMixin provides:
    - is_superuser field
    - groups, user_permissions fields
    - has_perm(), has_module_perms()
    """

    # Core fields
    email = models.EmailField(unique=True)       # login field
    name = models.CharField(max_length=150)      # display name

    # Status fields
    is_active = models.BooleanField(default=True)    # can login
    is_staff = models.BooleanField(default=False)    # can access admin

    # Timestamp fields
    created_at = models.DateTimeField(auto_now_add=True)  # set on create only

    # Attach our custom manager
    objects = UserManager()

    # Tell Django to use email as the login field instead of username
    USERNAME_FIELD = "email"

    # Fields required by createsuperuser command (besides email and password)
    REQUIRED_FIELDS = ["name"]

    class Meta:
        db_table = "users"              # custom table name in DB
        ordering = ["-created_at"]      # newest first

    def __str__(self) -> str:
        return self.email               # shown in admin panel
```

---

## Step 5 — Configure Settings

**`config/settings.py`**
```python
import os
from pathlib import Path
from datetime import timedelta

BASE_DIR = Path(__file__).resolve().parent.parent

SECRET_KEY = os.environ.get("SECRET_KEY", "dev-secret-key")
DEBUG = os.environ.get("DEBUG", "True") == "True"
ALLOWED_HOSTS = ["*"]  # Restrict in production

INSTALLED_APPS = [
    # Django built-in apps
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    # Third party apps
    "rest_framework",
    # Local apps
    "apps.users",
]

MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
]

ROOT_URLCONF = "config.urls"

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ.get("POSTGRES_DB", "mydb"),
        "USER": os.environ.get("POSTGRES_USER", "myuser"),
        "PASSWORD": os.environ.get("POSTGRES_PASSWORD", "mypassword"),
        "HOST": os.environ.get("POSTGRES_HOST", "localhost"),
        "PORT": os.environ.get("POSTGRES_PORT", "5432"),
    }
}

# Tell Django to use our custom User model instead of built-in User
AUTH_USER_MODEL = "users.User"
#                     ↑    ↑
#                  app name  model name

REST_FRAMEWORK = {
    # All API requests require JWT token by default
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ],
    # All endpoints require login by default
    # Override per view with permission_classes = [AllowAny]
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
}

# JWT configuration
SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(hours=1),    # short lived — use for API requests
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),    # long lived — use to get new access token
    "ROTATE_REFRESH_TOKENS": True,                  # generate new refresh token on every use
    "AUTH_HEADER_TYPES": ("Bearer",),               # Authorization: Bearer <token>
}

STATIC_URL = "/static/"
TIME_ZONE = "UTC"
USE_TZ = True
DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
```

---

## Step 6 — Create Serializers

**`apps/users/serializers.py`**
```python
from django.contrib.auth import authenticate, get_user_model
from rest_framework import serializers

# Always use get_user_model() instead of importing User directly
# Reason: prevents circular imports and works with any custom User model
User = get_user_model()


class RegisterSerializer(serializers.ModelSerializer):
    """
    Handles user registration.
    Validates input data and creates a new user.
    """

    # Override password field — not in model as plain text
    # write_only=True — password never returned in response
    # min_length=8 — DRF validates this automatically
    password = serializers.CharField(write_only=True, min_length=8)

    class Meta:
        model = User
        fields = ["id", "name", "email", "password", "created_at"]
        read_only_fields = ["id", "created_at"]  # never accepted from request

    def validate_email(self, value):
        """
        validate_<fieldname>() runs automatically for each field.
        Normalizes email to lowercase before Django's unique check runs.
        Without this: JOHN@test.com and john@test.com treated as different users.
        """
        return value.lower()

    def create(self, validated_data):
        """
        Called after all validation passes.
        validated_data: dict of all validated field values
        Example: {"name": "John", "email": "john@test.com", "password": "john1234"}
        """
        # Use create_user() — never User.objects.create()
        # create_user() hashes the password properly
        return User.objects.create_user(**validated_data)


class LoginSerializer(serializers.Serializer):
    """
    Handles user login.
    Validates credentials and attaches user object to attrs.
    """

    email = serializers.EmailField()
    password = serializers.CharField(write_only=True)  # never returned in response

    def validate(self, attrs):
        """
        validate() runs after all individual field validations pass.
        attrs: dict of all validated field values
        Type: dict
        Example: {"email": "john@test.com", "password": "john1234"}
        """
        email = attrs["email"].lower()        # normalize email
        password = attrs["password"]

        # authenticate() is Django built-in
        # checks email + password against DB
        # returns User object if valid, None if invalid
        user = authenticate(username=email, password=password)

        if not user:
            raise serializers.ValidationError("Invalid email or password.")

        if not user.is_active:
            raise serializers.ValidationError("This account has been disabled.")

        # Attach user object to attrs so LoginView can access it
        # attrs["user"] = User instance
        attrs["user"] = user
        return attrs
```

---

## Step 7 — Create Views

**`apps/users/views.py`**
```python
from django.contrib.auth import get_user_model
from rest_framework import generics, status
from rest_framework.permissions import AllowAny
from rest_framework.response import Response
from rest_framework.views import APIView
from rest_framework_simplejwt.tokens import RefreshToken

from .serializers import LoginSerializer, RegisterSerializer

User = get_user_model()


class RegisterView(generics.CreateAPIView):
    """
    POST /api/v1/auth/register/
    Creates a new user account.
    No authentication required.
    """

    queryset = User.objects.all()
    serializer_class = RegisterSerializer

    # Override global IsAuthenticated — anyone can register
    permission_classes = [AllowAny]

    def create(self, request, *args, **kwargs):
        # get_serializer() creates RegisterSerializer instance with request data
        serializer = self.get_serializer(data=request.data)

        # is_valid() runs all field validators and validate_*() methods
        # raise_exception=True — automatically returns 400 if invalid
        serializer.is_valid(raise_exception=True)

        # save() calls serializer.create() which calls User.objects.create_user()
        serializer.save()

        return Response(serializer.data, status=status.HTTP_201_CREATED)


class LoginView(APIView):
    """
    POST /api/v1/auth/login/
    Authenticates user and returns JWT tokens.
    No authentication required.
    """

    # Override global IsAuthenticated — anyone can login
    permission_classes = [AllowAny]

    def post(self, request):
        # Pass request data to LoginSerializer for validation
        serializer = LoginSerializer(data=request.data)

        # Runs all validators including validate() method
        # If invalid — automatically returns 400
        serializer.is_valid(raise_exception=True)

        # Get User object that was attached in LoginSerializer.validate()
        # attrs["user"] = User instance
        user = serializer.validated_data["user"]

        # Generate JWT tokens for this user
        # refresh contains both access and refresh tokens
        refresh = RefreshToken.for_user(user)

        return Response({
            # str() converts token object to JWT string: "eyJhbGciOiJIUzI1NiJ9..."
            "access": str(refresh.access_token),    # expires in 1 hour
            "refresh": str(refresh),                # expires in 7 days
            "user": {
                "id": user.id,
                "name": user.name,
                "email": user.email,
            }
        }, status=status.HTTP_200_OK)
```

---

## Step 8 — Create URLs

**`apps/users/urls.py`**
```python
from django.urls import path
from .views import RegisterView, LoginView

# app_name creates a namespace for all URLs in this file
# Allows referencing URLs as "users:register" instead of just "register"
# Prevents name conflicts between different apps
app_name = "users"

urlpatterns = [
    # path(route, view, name)
    #       ↑      ↑      ↑
    #   URL path  View  Name used in reverse()

    path("register/", RegisterView.as_view(), name="register"),
    # Full URL: /api/v1/auth/register/
    # Reference: reverse("users:register") → "/api/v1/auth/register/"

    path("login/", LoginView.as_view(), name="login"),
    # Full URL: /api/v1/auth/login/
    # Reference: reverse("users:login") → "/api/v1/auth/login/"
]
```

**`config/urls.py`**
```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    # Django admin panel
    path("admin/", admin.site.urls),

    # include() pulls in all URLs from apps/users/urls.py
    # namespace="users" must match app_name="users" in apps/users/urls.py
    # prefix "api/v1/auth/" is added to all URLs in users/urls.py
    path("api/v1/auth/", include("apps.users.urls", namespace="users")),
    # Result:
    # api/v1/auth/ + register/ = /api/v1/auth/register/
    # api/v1/auth/ + login/    = /api/v1/auth/login/

    path("api/v1/todos/", include("apps.todos.urls", namespace="todos")),
    # Result:
    # api/v1/todos/ + ""         = /api/v1/todos/
    # api/v1/todos/ + <int:pk>/  = /api/v1/todos/1/
]
```

### URL naming deep explanation:

```python
# Step 1 — Define name in path():
path("register/", RegisterView.as_view(), name="register")
#                                               ↑
#                                        local name in this urls.py

# Step 2 — Define app_name (namespace):
app_name = "users"
#               ↑
#          groups all names under "users:"

# Step 3 — Use in reverse():
reverse("users:register")
#           ↑       ↑
#       namespace  name
#       returns: "/api/v1/auth/register/"

# Step 4 — Use in tests:
response = client.post(reverse("users:register"), data={...})
# If URL path changes from "register/" to "signup/"
# reverse() still works — no test changes needed ✅
```

---

## Step 9 — Run Migrations

```bash
# Create migration files from models
python manage.py makemigrations

# Apply migrations to database
python manage.py migrate

# Create admin superuser
python manage.py createsuperuser
```

---

## Step 10 — Test the System

### Register:
```bash
curl -X POST http://localhost:8000/api/v1/auth/register/ \
  -H "Content-Type: application/json" \
  -d '{"name": "John", "email": "john@test.com", "password": "john1234"}'
```

**Response:**
```json
{
    "id": 1,
    "name": "John",
    "email": "john@test.com",
    "created_at": "2026-03-12T00:00:00Z"
}
```

### Login:
```bash
curl -X POST http://localhost:8000/api/v1/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{"email": "john@test.com", "password": "john1234"}'
```

**Response:**
```json
{
    "access": "eyJhbGciOiJIUzI1NiJ9...",
    "refresh": "eyJhbGciOiJIUzI1NiJ9...",
    "user": {
        "id": 1,
        "name": "John",
        "email": "john@test.com"
    }
}
```

### Access protected route:
```bash
curl http://localhost:8000/api/v1/todos/ \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9..."
```

---

## How to Manipulate Everything

---

### Change token expiry:

```python
# settings.py
SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=15),  # shorter = more secure
    "REFRESH_TOKEN_LIFETIME": timedelta(days=30),    # longer = less login prompts
}
```

---

### Add extra data to token payload:

```python
# Create a custom token class
from rest_framework_simplejwt.tokens import RefreshToken

class MyRefreshToken(RefreshToken):
    @classmethod
    def for_user(cls, user):
        token = super().for_user(user)
        # Add custom claims to payload
        token["name"] = user.name
        token["email"] = user.email
        return token

# Use in LoginView:
refresh = MyRefreshToken.for_user(user)
```

**Decoded payload will now contain:**
```json
{
    "user_id": 1,
    "name": "John",
    "email": "john@test.com",
    "exp": 1741234567
}
```

---

### Add more fields to User model:

```python
# models.py
class User(AbstractBaseUser, PermissionsMixin):
    email = models.EmailField(unique=True)
    name = models.CharField(max_length=150)
    phone = models.CharField(max_length=20, blank=True)                      # new field
    avatar = models.ImageField(upload_to="avatars/", null=True, blank=True)  # new field
    is_active = models.BooleanField(default=True)
    is_staff = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
```

Then run:
```bash
python manage.py makemigrations
python manage.py migrate
```

---

### Add profile endpoint:

```python
# views.py
from rest_framework.permissions import IsAuthenticated

class ProfileView(APIView):
    permission_classes = [IsAuthenticated]  # must be logged in

    def get(self, request):
        # request.user is set automatically by JWTAuthentication middleware
        user = request.user
        return Response({
            "id": user.id,
            "name": user.name,
            "email": user.email,
        })

    def patch(self, request):
        user = request.user
        # get() uses current value as default if field not provided
        user.name = request.data.get("name", user.name)
        user.save()
        return Response({"name": user.name})

# urls.py — add this URL
path("profile/", ProfileView.as_view(), name="profile"),
# Reference: reverse("users:profile") → "/api/v1/auth/profile/"
```

---

### Implement logout (blacklist refresh token):

```python
# Step 1 — Add to INSTALLED_APPS in settings.py
"rest_framework_simplejwt.token_blacklist",

# Step 2 — Run migration
# python manage.py migrate

# Step 3 — Add LogoutView in views.py
from rest_framework_simplejwt.tokens import RefreshToken

class LogoutView(APIView):
    def post(self, request):
        refresh_token = request.data.get("refresh")
        token = RefreshToken(refresh_token)
        token.blacklist()   # adds token to blacklist table — invalidated forever
        return Response({"message": "Logged out successfully."})

# Step 4 — Add URL in urls.py
path("logout/", LogoutView.as_view(), name="logout"),
# Reference: reverse("users:logout") → "/api/v1/auth/logout/"
```

---

### Decode a token manually:

```python
import jwt
from django.conf import settings

token = "eyJhbGciOiJIUzI1NiJ9..."

# decode() verifies signature and returns payload
payload = jwt.decode(token, settings.SECRET_KEY, algorithms=["HS256"])
print(payload)
# {"user_id": 1, "exp": 1741234567, "iat": 1741230967}

user_id = payload["user_id"]   # get user id from token
```

---

### Get current user anywhere:

```python
# In any protected view
# JWTAuthentication middleware automatically:
# 1. Reads Authorization header
# 2. Decodes token
# 3. Gets user_id from payload
# 4. Fetches User from DB
# 5. Sets request.user

class AnyProtectedView(APIView):
    def get(self, request):
        user = request.user              # current logged in User instance
        print(user.email)                # john@test.com
        print(user.is_authenticated)     # True
        print(user.id)                   # 1
```

---

## Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `401 Unauthorized` | missing or expired token | login again and use new token |
| `token_not_valid` | token expired | use refresh token to get new access token |
| `No active account found` | wrong credentials | check email and password |
| `User matching query does not exist` | user deleted but token still valid | handle in authentication class |
| `Cannot resolve keyword` | wrong field name in model | check model field names |

---

## Security Rules

| Rule | Reason |
|------|--------|
| Short access token (1hr) | limits damage if token stolen |
| Long refresh token (7 days) | avoid frequent logins |
| `ROTATE_REFRESH_TOKENS = True` | old refresh token invalid after use |
| Always use HTTPS | prevents token interception |
| Never store tokens in localStorage | XSS attack risk — use httpOnly cookies |
| Never put sensitive data in payload | payload is base64 decoded — not encrypted |
| Always hash passwords with `set_password()` | never store raw passwords |

---

## Full Request Flow

```
Client sends:
POST /api/v1/auth/login/ {"email": "john@test.com", "password": "john1234"}
        │
        ▼
config/urls.py matches "api/v1/auth/"
        │
        ▼
apps/users/urls.py matches "login/"  ──▶  name="login", namespace="users"
        │
        ▼
LoginView.post()
        │
        ▼
LoginSerializer(data=request.data)
        │
        ├── EmailField validates email format
        ├── CharField validates password
        └── validate() runs:
                ├── authenticate(email, password)
                │           │
                │     checks DB ──▶ password correct? ──▶ return User object
                │
                └── attrs["user"] = User instance
        │
        ▼
serializer.validated_data["user"]  ──▶  User instance
        │
        ▼
RefreshToken.for_user(user)
        │
        ├── generate access_token  (expires 1hr)
        └── generate refresh_token (expires 7days)
        │
        ▼
Response: {access, refresh, user{id, name, email}}
        │
        ▼
Client stores tokens and sends:
GET /api/v1/todos/
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
        │
        ▼
JWTAuthentication middleware:
        ├── reads Authorization header
        ├── decodes token using SECRET_KEY
        ├── gets user_id from payload
        ├── fetches User from DB
        └── sets request.user = User instance
        │
        ▼
TodoListCreateView.get_queryset()
        │
        └── Todo.objects.filter(user=request.user)  ✅
```
