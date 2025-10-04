# Backend con Patrones de Diseño

Este proyecto implementa una **arquitectura limpia (Clean Architecture)**, combinando principios de **Domain-Driven Design (DDD)** y separación por **capas** para lograr un backend escalable, mantenible y fácil de testear.

## Estructura del Proyecto

La organización de carpetas sigue los siguientes principios:

- **Dominio por funcionalidad**:  
  Cada carpeta principal (`auth`, `Equipos`, `users`, `TokenAdmin`) representa un dominio o módulo funcional del sistema.

- **Separación de responsabilidades**:  
  Dentro de cada dominio, el código se divide en subcarpetas:

  - `controllers`: Manejan las peticiones HTTP y la interacción con los servicios.
  - `services`: Contienen la lógica de negocio.
  - `repositories` y `mongoRepository`: Encapsulan el acceso a datos y la persistencia.
  - `models`: Definen las estructuras de datos y entidades.
  - `routes`: Configuran las rutas y endpoints de la API.
  - `types`: Definen los tipos y contratos usados en el dominio.

- **Helpers y Validaciones**:  
  Utilidades y validaciones se agrupan en carpetas específicas (`helpers`, `validations`), manteniendo el código desacoplado y reutilizable.

- **Configuración**:  
  La carpeta `config` contiene archivos de configuración y utilidades globales.

## Ventajas de esta Arquitectura

- **Escalabilidad**: Permite agregar nuevas funcionalidades sin afectar el resto del sistema.
- **Mantenibilidad**: El código está organizado y cada archivo cumple una función específica.
- **Testabilidad**: Facilita la creación de pruebas unitarias y de integración.
- **Desacoplamiento**: La lógica de negocio está separada del acceso a datos y de la capa de presentación.

## ¿Cómo empezar?

1. Instala las dependencias con `npm install`.
2. Configura las variables de entorno en la carpeta `config`.
3. Ejecuta el servidor con `npm start` o el comando correspondiente.

---

**Esta arquitectura es ideal para proyectos Node.js que requieren organización y buenas prácticas de desarrollo.**
