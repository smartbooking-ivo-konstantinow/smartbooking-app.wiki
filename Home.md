# SmartBooking – App Móvil

Aplicación Android para la gestión de reservas de la sala de coworking de **SmartBooking Solutions**. Extiende al entorno móvil el sistema web de SmartBooking: consume su API REST (Django REST Framework) y comparte la misma base de datos MySQL, de modo que una reserva creada, modificada o cancelada en la app se refleja en el panel web (Django Admin) y viceversa.

Proyecto individual del **Final Libre – Programador de Aplicaciones para Móviles** (ISPC · Tecnicatura Superior en Desarrollo Web y Aplicaciones Digitales), que integra además **Ciberseguridad** y **Testeador de Software**.

**Autor:** Ivo Konstantinow

---

## Repositorios

| Repositorio | Contenido |
|-------------|-----------|
| [smartbooking-app](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app) | App Android (Java) · tests JUnit, MockWebServer y Espresso · gestión del proyecto (Issues, Kanban, Milestone, Wiki) |
| [smartbooking-backend](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend) | API REST en Django REST Framework · MySQL en Docker · JWT · colección Postman/Newman · script SQL y DER |

Panel web para verificar la sincronización: **Django Admin** (`http://127.0.0.1:8000/admin/` con el backend levantado).

## Páginas de esta Wiki

| Página | Contenido |
|--------|-----------|
| [Diseño](Diseño) | DER, modelo relacional, diagrama de clases, navegación y capturas de las pantallas |
| [Ciberseguridad](Ciberseguridad) | Plan de seguridad (8 políticas), tabla Requerimiento ↔ Política, logs y casos de prueba de seguridad |
| [Testing](Testing) | Plan de pruebas, pirámide de automatización, planilla de test cases, matriz de trazabilidad y resultados |
| [Accesibilidad](Accesibilidad) | Informe de accesibilidad (chequeo automático y recorrido con TalkBack) |

## Gestión del proyecto

- [Tablero Kanban](https://github.com/orgs/smartbooking-ivo-konstantinow/projects/1/views/1) (Product Backlog · To Do · In Progress · Testing (QA) · Done)
- [Issues](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/issues?q=is%3Aissue): historias de usuario (#US), tareas (#TK), requerimientos de testing (AUT-…, ACC) y bugs
- [Milestone: Release 1.0 – App Móvil](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/milestones)
- Flujo de ramas: `main` ← `develop` ← `feature/…`, `fix/…`, `test/…`, `docs/…` mediante Pull Requests

## Entregables

- **APK:** [Releases](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/releases) *(pendiente)*
- **Videos de demostración (YouTube):**
  1. [Demostración funcional (app Android + API Django)](https://youtu.be/rj_NC255Gc8)
  2. [Ciberseguridad](https://youtu.be/LZe9H82EpL4)
  3. [Testing](https://youtu.be/tluDsQLWM9A)

## Cómo ejecutarlo

Instrucciones paso a paso, requisitos y solución de problemas en los README:
1. [README del backend](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend#readme): levantar MySQL, configurar el `.env`, migrar, cargar los datos de demostración y ejecutar el servidor.
2. [README de la app](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app#readme): configurar `BASE_URL` en `local.properties` y ejecutar en un celular físico (con `adb reverse`) o en el emulador.

### Credenciales de demostración

Creadas con `python manage.py crear_datos_demo`. **Son de demostración, no reales.**

| Rol | Email | Contraseña |
|-----|-------|------------|
| Administrador | admin@smartbooking.com | Admin#2026 |
| Usuario | prueba@mail.com | Clave#123 |
| Usuario (pruebas de acceso indebido) | atacante@mail.com | Clave#123 |

## Tecnologías

Java · Android Studio (minSdk 21, compileSdk 33) · Retrofit + Gson · OkHttp · EncryptedSharedPreferences · Django REST Framework · simplejwt · MySQL 8.4 · Docker · JUnit · MockWebServer · Espresso · Postman + Newman