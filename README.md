##  Comprendre JWT


### **Qu’est-ce que JWT ?**

* JWT signifie **JSON Web Token**.
* C’est une **chaîne encodée** qui contient des informations sur l’utilisateur.
* Il est composé de **3 parties** séparées par des points :

1. **Header** → algorithme de signature et type de token
2. **Payload** → infos sur l’utilisateur (`id`, `username`, `role`)
3. **Signature** → vérifie que le token n’a pas été modifié


### **Access Token et Refresh Token**

#### 🔹 Access Token

* Jeton principal après connexion
* Contient infos utilisateur
* Durée de vie courte (ex: 15 min)
* Utilisé dans chaque requête via :

```
Authorization: Bearer <access_token>
```

#### 🔹 Refresh Token

* Sert à **générer un nouveau Access Token**
* Durée de vie longue (ex: 1 jour)
* Stocké de façon sécurisée
* Permet une meilleure UX sans compromettre la sécurité

### **Exemple SimpleJWT**

1. Installer :

```bash
pip install djangorestframework-simplejwt
```

2. `settings.py` :

```python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    )
}
```

3. URLs (`accounts/urls.py`) :

```python
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

urlpatterns = [
    path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
    path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
]
```


##  Création du projet Django

```bash
django-admin startproject config .
python manage.py startapp accounts
```


##  Installation de tous les packages nécessaires

```bash
pip install django djangorestframework djangorestframework-simplejwt drf-spectacular
```


##  Configuration DRF + Spectacular (`config/settings.py`)

```python
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "rest_framework",
    "drf_spectacular",
    "accounts",
]

REST_FRAMEWORK = {
    "DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema",
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ],
}

SPECTACULAR_SETTINGS = {
    "TITLE": "API d'Authentification JWT",
    "DESCRIPTION": "API avec authentification JWT utilisant DRF + Spectacular",
    "VERSION": "1.0.0",
    "SERVE_INCLUDE_SCHEMA": False,
}
```


##  Configuration des URLs (`config/urls.py`)

```python
from django.contrib import admin
from django.urls import path, include
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

urlpatterns = [
    path("admin/", admin.site.urls),
    path("api/schema/", SpectacularAPIView.as_view(), name="schema"),
    path("api/docs/", SpectacularSwaggerView.as_view(url_name="schema"), name="swagger-ui"),
    path("api/accounts/", include("accounts.urls")),
]
```


##  Serializer (`accounts/serializers.py`)

```python
from rest_framework import serializers
from django.contrib.auth.models import User

class RegisterSerializer(serializers.ModelSerializer):
    password = serializers.CharField(write_only=True)

    class Meta:
        model = User
        fields = ["username", "email", "password"]

    def create(self, validated_data):
        return User.objects.create_user(
            username=validated_data["username"],
            email=validated_data["email"],
            password=validated_data["password"],
        )
```


##  Vues (`accounts/views.py`)

```python
from rest_framework import generics
from rest_framework.views import APIView
from rest_framework.permissions import AllowAny, IsAuthenticated
from rest_framework.response import Response
from django.contrib.auth.models import User
from .serializers import RegisterSerializer

# Inscription
class RegisterView(generics.CreateAPIView):
    queryset = User.objects.all()
    permission_classes = [AllowAny]
    serializer_class = RegisterSerializer

# Endpoint protégé
class HelloUserView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request):
        return Response({"message": f"Bonjour, {request.user.username} !"})
```


##  URLs de l’application (`accounts/urls.py`)

```python
from django.urls import path
from .views import RegisterView, HelloUserView
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

urlpatterns = [
    path("register/", RegisterView.as_view(), name="register"),
    path("login/", TokenObtainPairView.as_view(), name="login"),
    path("refresh/", TokenRefreshView.as_view(), name="token_refresh"),
    path("hello/", HelloUserView.as_view(), name="hello"),
]
```


## Lancer les migrations et le serveur

```bash
python manage.py migrate
python manage.py runserver
```


## Tester l’API (Swagger)

Accéder à `http://127.0.0.1:8000/api/docs/` :

* **POST** `/api/accounts/register/` → créer un utilisateur
* **POST** `/api/accounts/login/` → récupérer Access + Refresh Token
* **POST** `/api/accounts/refresh/` → renouveler Access Token
* **GET** `/api/accounts/hello/` → accessible uniquement avec Access Token

