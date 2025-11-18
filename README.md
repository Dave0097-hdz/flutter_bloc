# 🚀 Flutter BLoC Example — Arquitectura Limpia + Navegación con go_router

Este proyecto es una aplicación móvil desarrollada en **Flutter** utilizando el patrón de arquitectura **BLoC (Business Logic Component)** para manejar el estado de forma escalable, testable y desacoplada.

El objetivo principal es demostrar una arquitectura limpia y mantenible para proyectos de mediana y gran escala.

Este proyecto es un ejemplo práctico de arquitectura moderna en Flutter, utilizando:

- **BLoC** para gestión de estado  
- **go_router** para navegación declarativa  
- **Dio** como cliente HTTP  
- **Geolocator** para obtener la ubicación del dispositivo  
- **uuid** y **random_name_generator** como utilidades

---

## 📂 Estructura del Proyecto

```
lib/
│
├── config/
│ ├── theme/
│ ├── router/
│ ├── constants/
│
├── domain/
│ ├── models/
│ ├── repositories/
│ └── use_cases/
│
├── presentation/
│ ├── blocs/
│ ├── screens/
│ └── widgets/
│
└── main.dart
```

### 🔍 Descripción por módulos

#### **config/**
Contiene toda la configuración global de la aplicación:

- Temas (colores, estilos)
- Rutas
- Configuración global (constants, helpers)

---

#### **domain/**
Responsable de la lógica de negocio pura:

- **models/** → Entidades del dominio  
- **repositories/** → Contratos abstractos  
- **use_cases/** → Casos de uso que encapsulan la lógica de negocio  

Este módulo no depende de Flutter, solo de Dart.

---

#### **presentation/**
Se encarga de la UI + lógica de presentación:

- **blocs/** → Lógica de estado con BLoC  
- **screens/** → Pantallas de tu app  
- **widgets/** → Componentes reutilizables  

---

## 🧱 Tecnologías y Patrones Utilizados

### BLoC Pattern
Patrón de manejo de estado que permite:
- Mantener la lógica separada de la UI.
- Estados predecibles y fácilmente testeables.
- Reducir la complejidad dentro de los Widgets.

### Clean Architecture (Simplificada)
Separación clara por capas:
- **Dominio** → Entidades y casos de uso.
- **Presentación** → UI + lógica con BLoC.
- **Configuración** → Rutas, temas, inyección de dependencias, etc.

### go_router
- Navegación declarativa.
- Estructura clara para rutas.
- Compatible con deep linking y redireccionamientos.

### Dio
Cliente HTTP avanzado:
- Interceptores.
- Manejo de errores mejorado.
- Cancelación de peticiones.
- Fácil integración con BLoC.

### Geolocator
- Obtener la ubicación actual del dispositivo.
- Validar y solicitar permisos de GPS.
- Calcular distancias.
- Compatibilidad con Android y iOS.


---

## 🚀 Ejecutar el Proyecto

### 1. Instalar dependencias

```
flutter pub get
```

### 2. Ejecutar en modo debug

```
flutter run
```

### 3. Compilar APK (opcional)

```
flutter build apk --release
```

### 4. Revisión de configuración del emulador
```
Asegúrate de usar un emulador API 33 o superior, debido al minSdkVersion: 35 y compatibilidad con paquetes como geolocator.
```

## 👥 Autor

- **David Hernández** - [@Dave0097-hdz](https://github.com/Dave0097-hdz)
