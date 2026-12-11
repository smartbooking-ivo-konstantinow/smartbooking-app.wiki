![al
<img width="1607" height="656" alt="DER-Smart" src="https://github.com/user-attachments/assets/e77ca788-3791-4e04-a817-343d3ed02434" />
t](url)<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Diseño – SmartBooking</h1>
<blockquote>
<p>Modelo de datos, arquitectura de la app y pantallas. La base de datos es la misma del sistema web SmartBooking (MySQL): la app no guarda datos propios, todo pasa por la API.</p>
</blockquote>
<hr>
<h2>1. Diagrama Entidad-Relación (DER)</h2>
<p><a href="https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/blob/main/docs/DER-Smart.jpg?raw=true">DER SmartBooking</a></p>
<p>Versión en texto (se genera a partir de los modelos de Django):</p>
<pre><code class="language-mermaid">erDiagram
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
        time hora_fin "CHECK hora_fin &gt; hora_inicio"
        varchar motivo
        datetime creada
        datetime modificada
    }
</code></pre>
<p><strong>Relación:</strong> un Usuario realiza cero o muchas Reservas; cada Reserva pertenece a exactamente un Usuario (1 : N).
En esta etapa el coworking tiene <strong>una sola sala</strong>, por eso no existe una entidad Sala: toda reserva es de esa sala (RN01 compara solo fecha y horario).</p>
<hr>
<h2>2. Modelo relacional</h2>
<p><strong>usuarios_usuario</strong> (&lt;u&gt;id&lt;/u&gt;, email, password, first_name, last_name, rol, is_active, is_staff, is_superuser, date_joined, last_login)</p>
<ul>
<li>PK: <code>id</code> · UNIQUE: <code>email</code></li>
<li><code>rol</code> ∈ {ADMIN, USUARIO}</li>
</ul>
<p><strong>reservas_reserva</strong> (&lt;u&gt;id&lt;/u&gt;, <em>usuario_id</em>, fecha, hora_inicio, hora_fin, motivo, creada, modificada)</p>
<ul>
<li>PK: <code>id</code> · FK: <code>usuario_id</code> → <code>usuarios_usuario(id)</code></li>
<li>CHECK <code>reserva_fin_posterior_inicio</code>: <code>hora_fin &gt; hora_inicio</code> (RN03 también a nivel de base de datos)</li>
</ul>
<p>Tablas auxiliares generadas por Django: <code>usuarios_usuario_groups</code> y <code>usuarios_usuario_user_permissions</code> (relaciones N:M de permisos), <code>token_blacklist_outstandingtoken</code> y <code>token_blacklist_blacklistedtoken</code> (refresh tokens emitidos y revocados), además de las tablas internas de Django (<code>auth_*</code>, <code>django_*</code>).</p>
<p><strong>Script completo:</strong> <a href="https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/blob/main/docs/smartbooking.sql"><code>docs/smartbooking.sql</code></a> (13 tablas; generado con <code>python manage.py exportar_esquema</code>).</p>
<h3>Reglas de negocio en el modelo</h3>

Regla | Dónde se garantiza
-- | --
RN01 – Sin reservas superpuestas | ReservaSerializer.validate() (consulta de solapamiento, excluye la propia reserva al editar)
RN02 – No reservar en el pasado | ReservaSerializer.validate() + ReservaValidator en la app
RN03 – Fin posterior al inicio | ReservaSerializer.validate() + CHECK en MySQL + ReservaValidator en la app
RN04 – Solo las reservas propias | ReservaViewSet.get_queryset() filtra por usuario_id
RN05 – Admin gestiona usuarios y ve todo | EsAdministrador + filtrado por rol


<h3>Criterios de diseño y accesibilidad</h3>
<ul>
<li>Paleta homogénea; tarjetas con fondo #424242 y texto #FFFFFF (contraste ≈10:1, WCAG 1.4.3 AA).</li>
<li>Botones e íconos con área táctil de al menos 48 dp.</li>
<li><code>contentDescription</code> en imágenes y botones de ícono para TalkBack.</li>
<li>Mensajes de error claros junto al campo que los produce.</li>
</ul>
<p>Detalle en la página <a href="https://claude.ai/chat/Accesibilidad">Accesibilidad</a>.</p></body></html><!--EndFragment-->
</body>
</html># Diseño – SmartBooking

> Modelo de datos, arquitectura de la app y pantallas. La base de datos es la misma del sistema web SmartBooking (MySQL): la app no guarda datos propios, todo pasa por la API.

---

## 1. Diagrama Entidad-Relación (DER)

![[DER SmartBooking](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/blob/main/docs/DER-Smart.jpg?raw=true)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/blob/main/docs/DER-Smart.jpg?raw=true)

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

**Script completo:** [`[docs/smartbooking.sql](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/blob/main/docs/smartbooking.sql)`](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/blob/main/docs/smartbooking.sql) (13 tablas; generado con `python manage.py exportar_esquema`).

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

Detalle en la página [[Accesibilidad](https://claude.ai/chat/Accesibilidad)](Accesibilidad).