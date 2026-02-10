# Movil App

Una aplicación móvil Flutter con autenticación y listado de productos.

## Características

- 🔐 **Login Screen**: Pantalla de inicio de sesión con validación de formularios y diseño Material 3
- 🏠 **Home Screen**: Pantalla principal con listado de productos
- 📦 **Mock Data**: Servicio que simula una API con datos de prueba
- 🎨 **Material 3**: Diseño moderno con soporte para tema claro y oscuro
- 📱 **Responsive**: Layouts optimizados para iOS y Android

## Credenciales de Prueba

```
Email: admin@test.com
Contraseña: 123456
```

## Estructura del Proyecto

```
lib/
├── models/
│   ├── user_model.dart       # Modelo de usuario
│   └── product_model.dart    # Modelo de producto
├── screens/
│   ├── login_screen.dart     # Pantalla de login
│   └── home_screen.dart      # Pantalla principal
├── services/
│   └── mock_data.dart        # Servicio de datos simulados
└── main.dart                 # Punto de entrada de la app
```

## Instalación

1. Asegúrate de tener Flutter instalado en tu sistema
2. Clona este repositorio
3. Ejecuta `flutter pub get` para instalar las dependencias
4. Ejecuta `flutter run` para iniciar la aplicación

## Funcionalidades

### Login Screen
- Validación de email y contraseña
- Indicador de carga durante el proceso de login
- Mensajes de error personalizados
- Toggle para mostrar/ocultar contraseña
- Diseño responsivo con SafeArea

### Home Screen
- Lista de 10 productos con Cards elegantes
- Información del usuario en el header
- Botón de logout con confirmación
- Botones de acción para agregar al carrito
- Indicador de carga mientras se obtienen los productos
- Funcionalidad de actualización de productos

## Tecnologías

- Flutter SDK
- Material 3 Design
- Dart

## Capturas de Pantalla

La aplicación incluye:
- Pantalla de login con validación
- Listado de productos con diseño de tarjetas
- Temas claro y oscuro
- Animaciones y transiciones fluidas
