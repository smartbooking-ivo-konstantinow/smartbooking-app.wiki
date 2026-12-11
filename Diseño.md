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
| Login | <img width="200" alt="Login" src="https://github.com/user-attachments/assets/0be79eef-8fd5-426f-91b9-9090e8f9a6e5" /> | Email y contraseña (con botón para mostrarla); errores con `TextInputLayout.setError()`; enlace a Registro |
| Registro | <img width="200" alt="Registro" src="https://github.com/user-attachments/assets/95070bbf-9e6c-4a9a-a7d4-11f0d44e4895" /> | Nombre, apellido, email, contraseña y confirmación; la regla de contraseña robusta se muestra debajo del campo |
| Inicio (Administrador) | <img width="200" alt="Inicio administrador" src="https://github.com/user-attachments/assets/2ae6fb3d-5fc9-495c-8fea-cd8f86ecf1db" /> | Saludo con el nombre y menú: Todas las reservas, Usuarios, Mi perfil, La sala, Contacto y Cerrar sesión |
| Inicio (Usuario) | <img width="200" alt="Inicio usuario" src="https://github.com/user-attachments/assets/dee999b5-0e07-46b4-a26b-3b3076d38527" /> | Mismo menú sin la opción Usuarios; "Mis reservas" en lugar de "Todas las reservas" (RN04/RN05) |
| Reservas | <img width="200" alt="Listado de reservas" src="https://github.com/user-attachments/assets/8c04c26b-51ff-4328-822e-8101288397c0" /> | RecyclerView con fecha, horario y motivo; estados de carga, vacío y error; FAB + para crear |
| Detalle | <img width="200" alt="Detalle de reserva" src="https://github.com/user-attachments/assets/1e8142ca-8b76-4ba4-9a48-50b450f5d9d3" /> | Datos recibidos por Intent; Editar y Cancelar reserva (con diálogo de confirmación) |
| Formulario | <img width="200" alt="Formulario de reserva" src="https://github.com/user-attachments/assets/04c85a4f-4d2a-4ac8-bf8c-58e22a525db8" /> | Alta y edición con el mismo formulario; fecha y horas con DatePicker/TimePicker; motivo opcional |
| Perfil | <img width="200" alt="Perfil" src="https://github.com/user-attachments/assets/dee4fcf4-99e8-4450-a233-993138c4d8a1" /> | Email y rol de solo lectura; edición de nombre y apellido; Cerrar sesión |
| Usuarios | <img width="200" alt="Gestión de usuarios" src="https://github.com/user-attachments/assets/9d863e0c-16ad-4bac-bedd-553f5e48aa09" /> | Solo Administrador: activar/desactivar y cambio de rol, ambos con confirmación; tarjetas con contraste ≈10:1 |
| Sala | <img width="200" alt="La sala" src="https://github.com/user-attachments/assets/9f3bc37f-3d4d-4dd9-9988-a6e3cb39d11c" /> | Imagen de la sala (con `contentDescription`), capacidad, equipamiento y horario |
| Contacto | <img width="200" alt="Contacto" src="https://github.com/user-attachments/assets/3d6148c4-c298-4412-8c27-f1fd0beac057" /> | Llamar, escribir un email y ver la ubicación mediante Intents implícitos |

### Criterios de diseño y accesibilidad
- Paleta homogénea; tarjetas con fondo #424242 y texto #FFFFFF (contraste ≈10:1, WCAG 1.4.3 AA).
- Botones e íconos con área táctil de al menos 48 dp.
- `contentDescription` en imágenes y botones de ícono para TalkBack.
- Mensajes de error claros junto al campo que los produce.

Detalle en la página [Accesibilidad](Accesibilidad).