# Diseño – SmartBooking

> Modelo de datos, arquitectura de la app y pantallas. La base de datos es la misma del sistema web SmartBooking (MySQL): la app no guarda datos propios, todo pasa por la API.

---

## 1. Diagrama Entidad-Relación (DER)

<img width="1607" height="656" alt="DER SmartBooking" src="https://github.com/user-attachments/assets/5ff4e6a9-8f52-4840-a8a2-47c25f440b3b" />

Versión en texto (se genera a partir de los modelos de Django):

```mermaid
erDiagram
    USUARIO ||--o{ RESERVA : "realiza"
    USUARIO {
        bigint id PK
        varchar email UK "identificador de login"
        varchar password "hash PBKDF2"
        varchar first_name
        varchar last_name
        varchar rol "ADMIN | USUARIO"
        boolean is_active
        datetime date_joined
        datetime last_login
    }
    RESERVA {
        bigint id PK
        bigint usuario_id FK
        date fecha
        time hora_inicio
        time hora_fin "CHECK hora_fin > hora_inicio"
        varchar motivo
        datetime creada
        datetime modificada
    }
```

**Relación:** un Usuario realiza cero o muchas Reservas; cada Reserva pertenece a exactamente un Usuario (1 : N).
En esta etapa el coworking tiene **una sola sala**, por eso no existe una entidad Sala: toda reserva es de esa sala (RN01 compara solo fecha y horario).

---

## 2. Modelo relacional

**usuarios_usuario** (<u>id</u>, email, password, first_name, last_name, rol, is_active, is_staff, is_superuser, date_joined, last_login)
- PK: `id` · UNIQUE: `email`
- `rol` ∈ {ADMIN, USUARIO}

**reservas_reserva** (<u>id</u>, *usuario_id*, fecha, hora_inicio, hora_fin, motivo, creada, modificada)
- PK: `id` · FK: `usuario_id` → `usuarios_usuario(id)`
- CHECK `reserva_fin_posterior_inicio`: `hora_fin > hora_inicio` (RN03 también a nivel de base de datos)

Tablas auxiliares generadas por Django: `usuarios_usuario_groups` y `usuarios_usuario_user_permissions` (relaciones N:M de permisos), `token_blacklist_outstandingtoken` y `token_blacklist_blacklistedtoken` (refresh tokens emitidos y revocados), además de las tablas internas de Django (`auth_*`, `django_*`).

**Script completo:** [`docs/smartbooking.sql`](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/blob/main/docs/smartbooking.sql) (13 tablas; generado con `python manage.py exportar_esquema`).

### Reglas de negocio en el modelo
| Regla | Dónde se garantiza |
|-------|--------------------|
| RN01 – Sin reservas superpuestas | `ReservaSerializer.validate()` (consulta de solapamiento, excluye la propia reserva al editar) |
| RN02 – No reservar en el pasado | `ReservaSerializer.validate()` + `ReservaValidator` en la app |
| RN03 – Fin posterior al inicio | `ReservaSerializer.validate()` + CHECK en MySQL + `ReservaValidator` en la app |
| RN04 – Solo las reservas propias | `ReservaViewSet.get_queryset()` filtra por `usuario_id` |
| RN05 – Admin gestiona usuarios y ve todo | `EsAdministrador` + filtrado por `rol` |

---

## 3. Diagrama de clases simplificado (app Android)

```mermaid
classDiagram
    direction LR

    class ApiClient {
        +getClient(Context)$ Retrofit
    }
    class ApiService {
        <<interface>>
        +login(LoginRequest) LoginResponse
        +register(RegistroRequest)
        +refresh(RefreshRequest)
        +logout(LogoutRequest)
        +getPerfil() PerfilResponse
        +actualizarPerfil(PerfilRequest)
        +getReservas()
        +crearReserva(ReservaRequest)
        +actualizarReserva(id, ReservaRequest)
        +eliminarReserva(id)
        +getUsuarios()
        +cambiarEstadoUsuario(id, UsuarioEstadoRequest)
    }
    class AuthInterceptor {
        +intercept(Chain) Response
    }
    class TokenAuthenticator {
        +authenticate(Route, Response) Request
    }
    class TokenManager {
        +TokenManager(Context)
        +guardarTokens(String access, String refresh)
        +getAccess() String
        +getRefresh() String
        +borrarTokens()
    }
    class PasswordValidator {
        +LARGO_MINIMO$ int = 9
        +validar(String password)$ String
    }
    class ReservaValidator {
        +validar(fecha, horaInicio, horaFin, ahora)$ String
    }
    class ErroresApi {
        +primerMensaje(Response, String)$ String
    }
    class Sesion {
        +cerrar(Activity)$
        +finalizarLocal(Activity)$
    }
    class Reserva
    class Usuario
    class LoginResponse
    class PerfilResponse

    ApiClient ..> ApiService : getClient(ctx).create(ApiService.class)
    ApiClient --> AuthInterceptor : agrega a OkHttp
    ApiClient --> TokenAuthenticator : agrega a OkHttp
    AuthInterceptor --> TokenManager : lee el access
    TokenAuthenticator --> TokenManager : renueva tokens
    Sesion --> TokenManager : borra tokens
    ApiService ..> Reserva
    ApiService ..> Usuario
```

```mermaid
classDiagram
    direction TB
    class LoginActivity
    class RegistroActivity
    class HomeActivity
    class ReservasActivity
    class ReservaDetalleActivity
    class ReservaFormActivity
    class PerfilActivity
    class UsuariosActivity
    class SalaActivity
    class ContactoActivity

    LoginActivity --> ApiService
    RegistroActivity --> PasswordValidator
    ReservaFormActivity --> ReservaValidator
    ReservaFormActivity --> ApiService
    ReservasActivity --> ApiService
    ReservaDetalleActivity --> ApiService
    PerfilActivity --> Sesion
    UsuariosActivity --> ApiService
    ReservaFormActivity --> ErroresApi
```

### Organización en paquetes
| Paquete | Responsabilidad |
|---------|-----------------|
| `ui` | 11 Activities, `ReservasAdapter`, `UsuariosAdapter` y `Sesion` |
| `data/api` | Retrofit: `ApiClient`, `ApiService`, `AuthInterceptor`, `TokenAuthenticator` |
| `data/model` | Objetos de solicitud y respuesta convertidos con Gson: `Reserva`, `Usuario`, `LoginRequest/Response`, `PerfilRequest/Response`, `RegistroRequest`, `ReservaRequest`, `RefreshRequest`, `LogoutRequest`, `UsuarioEstadoRequest` |
| `data/repository` | `TokenManager` (EncryptedSharedPreferences) |
| `utils` | `PasswordValidator`, `ReservaValidator`, `ErroresApi` |

---

## 4. Navegación entre Activities

```mermaid
flowchart LR
    Splash[SplashActivity] -->|sin sesión| Login[LoginActivity]
    Splash -->|sesión guardada| Home[HomeActivity]
    Login --> Registro[RegistroActivity]
    Login --> Home
    Home --> Reservas[ReservasActivity]
    Reservas -->|FAB +| Form[ReservaFormActivity<br/>alta]
    Reservas -->|extras del Intent| Detalle[ReservaDetalleActivity]
    Detalle -->|Editar| FormE[ReservaFormActivity<br/>edición]
    Home --> Perfil[PerfilActivity]
    Home -->|solo ADMIN| Usuarios[UsuariosActivity]
    Home --> Sala[SalaActivity]
    Home --> Contacto[ContactoActivity]
    Contacto -.->|Intent implícito| Ext[Marcador · Email · Mapa]
    Perfil -->|Cerrar sesión| Login
```

- Desde toda Activity hija se vuelve a su padre: las 8 Activities hijas declaran `android:parentActivityName` en el manifest (Registro → Login; Reservas, Perfil, Usuarios, Sala y Contacto → Home; Detalle y Formulario → Reservas). Splash, Login y Home son pantallas raíz.
- Los datos de la reserva viajan del listado al detalle, y del detalle al formulario de edición, como **extras del Intent**.
- Al cerrar sesión se usa `FLAG_ACTIVITY_NEW_TASK | FLAG_ACTIVITY_CLEAR_TASK`: se vacía el back stack y el botón Atrás no vuelve a pantallas protegidas.
- `ReservasActivity` y `HomeActivity` recargan los datos en `onResume()`, así reflejan los cambios al volver.

---

## 5. Pantallas

| Pantalla | Captura | Descripción |
|----------|---------|-------------|
| Login | {{captura}} | Email y contraseña con `TextInputLayout.setError()`; enlace a Registro |
| Registro | {{captura}} | Validación de contraseña robusta en vivo |
| Inicio (Administrador) | {{captura}} | Menú con Reservas, Usuarios, Perfil, Sala y Contacto |
| Inicio (Usuario) | {{captura}} | Menú sin la opción Usuarios |
| Reservas | {{captura}} | RecyclerView con estados de carga, vacío y error; FAB para crear |
| Detalle | {{captura}} | Datos de la reserva; Editar y Cancelar (con confirmación) |
| Formulario | {{captura}} | Alta y edición con DatePicker/TimePicker |
| Perfil | {{captura}} | Edición de nombre y apellido; Cerrar sesión |
| Usuarios | {{captura}} | Solo Administrador: activar/desactivar con confirmación |
| Sala | {{captura}} | Imagen de la sala |
| Contacto | {{captura}} | Llamar, enviar email y ver la ubicación |

### Criterios de diseño y accesibilidad
- Paleta homogénea; tarjetas con fondo #424242 y texto #FFFFFF (contraste ≈10:1, WCAG 1.4.3 AA).
- Botones e íconos con área táctil de al menos 48 dp.
- `contentDescription` en imágenes y botones de ícono para TalkBack.
- Mensajes de error claros junto al campo que los produce.

Detalle en la página [Accesibilidad](Accesibilidad).