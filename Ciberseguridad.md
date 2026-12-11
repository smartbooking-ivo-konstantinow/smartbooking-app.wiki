<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ciberseguridad – SmartBooking</h1>
<blockquote>
<p>Plan de seguridad de la app Android y de la API Django REST Framework. Cada política indica qué establece,
qué ataque previene, dónde está implementada, cómo se controla y quién es responsable.
Base conceptual: curso <em>Introducción a la Ciberseguridad</em> (Cisco Networking Academy) — principios de
confidencialidad, integridad y disponibilidad (tríada CIA), mínimo privilegio y defensa en profundidad.</p>
</blockquote>
<p>Repositorios: <a href="https://github.com/smartbooking-ivo-konstantinow/smartbooking-app">smartbooking-app</a> · <a href="https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend">smartbooking-backend</a> · Video: {{VIDEO_SEGURIDAD}}</p>
<p><strong>Roles simulados:</strong> Dev Móvil · Dev Backend · QA · Responsable de Seguridad.</p>
<hr>
<h2>1. Plan de seguridad</h2>
<h3>P1 · Contraseñas robustas</h3>

Campo | Detalle
-- | --
Política | Toda contraseña debe tener más de 8 caracteres, al menos una letra, un número y un carácter especial. Se valida en la app (respuesta inmediata) y en el backend (la validación que manda: la app puede ser evitada).
Previene | Fuerza bruta y ataques de diccionario sobre credenciales débiles.
Implementación | Backend: AUTH_PASSWORD_VALIDATORS en config/settings.py + validador propio (PR backend #4); se aplica en RegistroSerializer (PR backend #5). App: utils/PasswordValidator.java usado en RegistroActivity (PR #41). Las contraseñas se almacenan con hash PBKDF2 (Django).
Control | Tests PasswordValidatorTest (AUT-UNIT-01 a 05) y AUT-API-07 (registro con contraseña débil → 400), en cada PR que toque autenticación.
Responsable | Dev Backend (backend) · Dev Móvil (app)


<p>Ejecución: <code>newman run tests/api/smartbooking.postman_collection.json -e tests/api/smartbooking.postman_environment.json -r "cli,htmlextra" --reporter-htmlextra-export tests/api/reporte-newman.html</code> (repositorio del backend) → 31/31.</p>
<hr>
<h2>5. Evidencias</h2>
<ul>
<li>Reporte Newman: <code>smartbooking-backend/tests/api/reporte-newman.html</code></li>
<li>Log de seguridad: <code>smartbooking-backend/logs/security.log</code> (no versionado; extracto real en la sección P8)</li>
<li>Video de la demostración de seguridad: {{VIDEO_SEGURIDAD}}</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Ciberseguridad – SmartBooking

> Plan de seguridad de la app Android y de la API Django REST Framework. Cada política indica qué establece,
> qué ataque previene, dónde está implementada, cómo se controla y quién es responsable.
> Base conceptual: curso *Introducción a la Ciberseguridad* (Cisco Networking Academy) — principios de
> confidencialidad, integridad y disponibilidad (tríada CIA), mínimo privilegio y defensa en profundidad.

Repositorios: [[smartbooking-app](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app) · [[smartbooking-backend](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend) · Video: {{VIDEO_SEGURIDAD}}

**Roles simulados:** Dev Móvil · Dev Backend · QA · Responsable de Seguridad.

---

## 1. Plan de seguridad

### P1 · Contraseñas robustas
| Campo | Detalle |
|-------|---------|
| **Política** | Toda contraseña debe tener más de 8 caracteres, al menos una letra, un número y un carácter especial. Se valida en la app (respuesta inmediata) y en el backend (la validación que manda: la app puede ser evitada). |
| **Previene** | Fuerza bruta y ataques de diccionario sobre credenciales débiles. |
| **Implementación** | Backend: `AUTH_PASSWORD_VALIDATORS` en `config/settings.py` + validador propio ([[PR backend #4](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/4)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/4)); se aplica en `RegistroSerializer` ([[PR backend #5](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/5)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/5)). App: `utils/PasswordValidator.java` usado en `RegistroActivity` ([[PR #41](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/41)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/41)). Las contraseñas se almacenan con hash PBKDF2 (Django). |
| **Control** | Tests `PasswordValidatorTest` (AUT-UNIT-01 a 05) y AUT-API-07 (registro con contraseña débil → 400), en cada PR que toque autenticación. |
| **Responsable** | Dev Backend (backend) · Dev Móvil (app) |

### P2 · Autenticación con JWT
| Campo | Detalle |
|-------|---------|
| **Política** | La API se autentica con JSON Web Tokens (`djangorestframework-simplejwt`): un *access* de vida corta para cada solicitud y un *refresh* para renovarlo. La app envía `Authorization: Bearer <access>` en las solicitudes protegidas. |
| **Previene** | Acceso no autenticado a la API; reutilización indefinida de credenciales robadas (el access vence a los 15 minutos). |
| **Implementación** | Backend: `SIMPLE_JWT` y `DEFAULT_AUTHENTICATION_CLASSES` en `config/settings.py` ([[PR backend #6](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/6)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/6)). App: `data/api/AuthInterceptor.java` (interceptor de OkHttp, [[PR #37](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/37)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/37)). |
| **Control** | AUT-API-01 a 04 (login válido e inválido), AUT-API-12 (sin token → 401), en cada ejecución de Newman. |
| **Responsable** | Dev Backend |

**¿Por qué JWT y no otra alternativa?**
| Alternativa | Motivo por el que no se eligió |
|-------------|--------------------------------|
| Sesión con cookie | Pensada para navegadores; en una app nativa obliga a manejar cookies y CSRF, y mantiene estado en el servidor por cada sesión. |
| Token simple de DRF (`TokenAuthentication`) | El token no vence: si se roba, sirve hasta que se borre manualmente. No tiene renovación ni blacklist. |
| OAuth2 | Adecuado cuando terceros acceden en nombre del usuario o hay inicio de sesión con Google, etc. Para una única app propia agrega complejidad sin beneficio. |
| **JWT (elegido)** | Sin estado en cada solicitud, vencimiento corto del access, renovación con refresh, revocación del refresh con blacklist y una librería madura e integrada con DRF. |

### P3 · Control de sesiones
| Campo | Detalle |
|-------|---------|
| **Política** | El access vence a los 15 minutos y el refresh al día. Ante un 401 la app renueva el access con el refresh y reintenta; si la renovación falla, borra la sesión. El refresh rota en cada uso y el anterior queda en blacklist. El cierre de sesión invalida el refresh en el servidor y borra los tokens del dispositivo. |
| **Previene** | Robo de sesión (*session hijacking*) y reutilización de un refresh robado o de un dispositivo perdido. |
| **Implementación** | Backend: `ROTATE_REFRESH_TOKENS`, `BLACKLIST_AFTER_ROTATION` y `token_blacklist` en `settings.py`; `LogoutView` en `usuarios/views.py` ([[PR backend #8](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/8)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/8)). App: `data/api/TokenAuthenticator.java` ([[PR #75](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/75)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/75)), `ui/Sesion.java` y cierre de sesión en `PerfilActivity` ([[PR #40](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/40)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/40)). |
| **Control** | AUT-API-08 (refresh), AUT-API-10 (logout), AUT-API-11 (refresh revocado tras logout → 401), AUT-API-09 (logout de otra sesión → 403); renovación verificada por log (`401 → POST /auth/refresh/ 200 → 200`). Antes de cada merge a `main`. |
| **Responsable** | Dev Backend · Dev Móvil |

### P4 · Autorización por rol y por propiedad
| Campo | Detalle |
|-------|---------|
| **Política** | Un Usuario solo ve, modifica o cancela sus propias reservas (RN04). Solo el Administrador gestiona usuarios y ve reservas de terceros (RN05). Un recurso ajeno responde **404**, no 403, para no revelar que existe. Los campos sensibles (`usuario`, `rol`, `email`) son de solo lectura en los serializers. |
| **Previene** | IDOR (*Insecure Direct Object Reference*), escalada de privilegios y asignación masiva (*mass assignment*). |
| **Implementación** | `usuarios/permissions.py` → `EsAdministrador` aplicada a `UsuarioViewSet`; `ReservaViewSet.get_queryset()` filtra por usuario según el rol y `perform_create()` asigna el dueño desde el token ([[PR backend #13](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/13)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/13)); `read_only_fields` en `PerfilSerializer` y `UsuarioAdminSerializer` (el admin no puede desactivarse ni quitarse el rol a sí mismo). |
| **Control** | AUT-API-20 y 21 (reserva ajena → 404), AUT-API-24 (usuario común en `/usuarios/` → 403), AUT-API-27 (admin intenta desactivarse → 400), AUT-API-30 (asignación masiva del rol). En cada PR que toque permisos o serializers. |
| **Responsable** | Dev Backend · Responsable de Seguridad |

### P5 · Gestión de secretos
| Campo | Detalle |
|-------|---------|
| **Política** | `SECRET_KEY`, credenciales de MySQL, `DEBUG` y `ALLOWED_HOSTS` se leen de variables de entorno (`.env`, excluido en `.gitignore`); el repositorio incluye solo `.env.example` sin valores reales. En la app, la URL del backend está en `local.properties` (no versionado) y llega al código por `BuildConfig`. `DEBUG=False` en un despliegue. |
| **Previene** | Exposición de secretos en el historial del repositorio y filtrado de información interna por páginas de error con `DEBUG=True`. |
| **Implementación** | `config/settings.py` con `os.getenv(...)`, `.gitignore` y `.env.example` ([[PR backend #2](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/2)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/2)). App: `app/build.gradle.kts` lee `BASE_URL` de `local.properties` hacia `BuildConfig` ([[PR #35](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/35)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/35)). |
| **Control** | Revisión del diff en cada PR (checklist "sin secretos en el diff") y búsqueda en el historial antes de la entrega: `git log -p \| Select-String "SECRET_KEY="`. |
| **Responsable** | Responsable de Seguridad |

### P6 · Comunicación segura (SSL/TLS)
| Campo | Detalle |
|-------|---------|
| **Política** | La app exige HTTPS para todo el tráfico. Como el backend corre en un entorno local de desarrollo sin certificado, se permite HTTP **solo** hacia `127.0.0.1` (celular físico con `adb reverse`) y `10.0.2.2` (emulador). |
| **Previene** | Intercepción y modificación del tráfico (*man-in-the-middle*), incluido el robo de tokens en redes públicas. |
| **Implementación** | `app/src/main/res/xml/network_security_config.xml` (`base-config cleartextTrafficPermitted="false"` + excepción por dominio), referenciado en el `AndroidManifest.xml` ([[PR #35](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/35)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/35)). |
| **Justificación del entorno local** | El backend no está desplegado. Con `adb reverse` el tráfico viaja por el cable USB y no sale a la red Wi-Fi. En un despliegue real la API se serviría por HTTPS y se eliminaría la excepción. Con minSdk 21, declarar `base-config` en `false` es necesario: en Android 5 a 8 el tráfico en claro está permitido por defecto. |
| **Control** | Revisión de `network_security_config.xml` antes de cada release. |
| **Responsable** | Dev Móvil |

### P7 · Almacenamiento seguro en el dispositivo
| Campo | Detalle |
|-------|---------|
| **Política** | Los tokens se guardan en `EncryptedSharedPreferences` (claves en Android Keystore). La contraseña nunca se guarda: solo viaja en el login. Al cerrar sesión los tokens se borran. |
| **Previene** | Robo de la sesión desde un dispositivo comprometido, con acceso root o mediante un backup. |
| **Implementación** | `data/repository/TokenManager.java` ([[PR #36](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/36)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/pull/36)). |
| **Control** | Revisión de código en cada PR que toque `TokenManager`; verificación manual de que no exista otro `SharedPreferences` con datos de sesión. |
| **Responsable** | Dev Móvil |

### P8 · Registros, monitoreo y auditoría
| Campo | Detalle |
|-------|---------|
| **Política** | El backend registra en el logger `security`, con fecha y hora, usuario, acción, recurso y resultado: (a) intentos de login fallidos, (b) accesos denegados (403) y a recursos ajenos (404), (c) modificaciones administrativas de usuarios. **No** se registran contraseñas, tokens ni datos personales innecesarios. |
| **Previene / detecta** | Fuerza bruta (muchos logins fallidos), escalada de privilegios e IDOR (403/404 repetidos) y cambios administrativos indebidos (trazabilidad de quién cambió qué). |
| **Implementación** | Formato clave=valor en `LOGGING` de `settings.py`; login fallido ([[PR backend #7](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/7)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/7)); `config/excepciones.py` → `manejador_excepciones` registra 403 y 404 ([[PR backend #24](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/24)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/24)); `UsuarioViewSet` registra `accion=modificar_usuario` con los cambios. |
| **Control** | Revisión semanal del log y antes de cada merge a `main`. El log de auditoría permitió reconstruir y revertir un cambio de rol aplicado por error durante las pruebas. |
| **Responsable** | Responsable de Seguridad |

**Registros reales** (`logs/security.log`, ejecución de la colección Newman del 11/12/2026):
```
2026-12-11 00:01:09,149 WARNING email=prueba@mail.com accion=login recurso=/api/auth/login/ resultado=fallido ip=127.0.0.1
2026-12-11 00:01:11,038 WARNING usuario=atacante@mail.com accion=POST recurso=/api/auth/logout/ resultado=403
2026-12-11 00:01:12,102 WARNING usuario=atacante@mail.com accion=GET recurso=/api/reservas/16/ resultado=404
2026-12-11 00:01:12,192 WARNING usuario=atacante@mail.com accion=DELETE recurso=/api/reservas/16/ resultado=404
2026-12-11 00:01:12,417 WARNING usuario=atacante@mail.com accion=GET recurso=/api/usuarios/ resultado=403
2026-12-11 00:01:12,502 INFO usuario=admin@smartbooking.com accion=modificar_usuario recurso=/api/usuarios/2/ objetivo=prueba@mail.com resultado=ok cambios={'is_active': False}
```

| Requisito del enunciado | Cómo se cumple |
|-------------------------|----------------|
| Fecha y hora | Marca de tiempo al inicio de cada línea |
| Usuario o identificador | `usuario=` (autenticado) o `email=` (intento de login: aún no hay usuario autenticado) |
| Acción | `accion=` (método HTTP, `login` o `modificar_usuario`) |
| Recurso | `recurso=` (ruta de la API) |
| Resultado | `resultado=` (`fallido`, `403`, `404`, `ok`) |
| Datos que **no** se registran | Contraseñas, tokens, cuerpo de las solicitudes y datos personales más allá del email. El email es el identificador mínimo necesario para detectar fuerza bruta sobre una cuenta; la IP permite detectar intentos desde un mismo origen. |

### Medidas deseables
| Medida | Estado |
|--------|--------|
| Limitación de intentos de login (throttling de DRF) | No implementado. Mitigación: contraseñas robustas (P1) y registro de cada login fallido con email e IP (P8), que permite detectar fuerza bruta en la revisión del log. Próximo paso: `ScopedRateThrottle` en la vista de login. |
| CORS restringido a los orígenes del frontend web | No aplica en esta etapa: CORS es una protección de los navegadores; la app nativa no está sujeta a ella y el Django Admin se sirve desde el mismo origen. Si se incorpora la SPA en Angular en otro dominio, se configurará `django-cors-headers` con una lista blanca de orígenes. |
| Backend desplegado con HTTPS | No implementado: entorno local justificado en P6 |

---

## 2. Requerimientos funcionales ↔ políticas

| Requerimiento funcional / regla | Riesgo | Política aplicada | Evidencia en el proyecto |
|---------------------------------|--------|-------------------|--------------------------|
| Registrarse (US01) | Cuentas con contraseñas débiles | P1 | `PasswordValidator.java`, `AUTH_PASSWORD_VALIDATORS`, AUT-API-07, AUT-UNIT-01 a 05 |
| Iniciar sesión (US02) | Fuerza bruta, robo de credenciales | P1, P2, P8 | `settings.py` (SIMPLE_JWT), log de login fallido, AUT-API-04 |
| Mantener la sesión (US12) | Robo de sesión, token interceptado | P3, P6, P7 | `TokenAuthenticator.java`, `TokenManager.java`, `network_security_config.xml`, AUT-API-08 y 11 |
| Cerrar sesión (US03) | Reutilización de la sesión en un dispositivo perdido | P3, P7 | `LogoutView` (blacklist), `Sesion.java`, AUT-API-10 y 11 |
| Ver mis reservas (US06, RN04) | Acceso a datos de terceros (IDOR) | P4 | `ReservaViewSet.get_queryset()`, AUT-API-14 y 20 |
| Modificar y cancelar reservas (US08, US09, RN04) | Modificación o borrado de reservas ajenas | P4, P8 | `get_queryset()` → 404, log del 404, AUT-API-21 |
| Ver reservas de todos (RN05) | Escalada de privilegios | P4 | Filtrado por rol en `get_queryset()`, E2E-05 y 07 |
| Gestionar usuarios (US11, RN05) | Escalada de privilegios, cambios indebidos | P4, P8 | `EsAdministrador`, `UsuarioAdminSerializer`, log `modificar_usuario`, AUT-API-24 y 27 |
| Editar mi perfil (US10) | Asignación masiva (auto-asignarse ADMIN) | P4 | `PerfilSerializer.read_only_fields`, AUT-API-30 |
| Configuración del sistema | Exposición de secretos | P5 | `.env` + `.gitignore`, `.env.example`, `local.properties` |

---

## 3. Autenticación y autorización: flujo

```
App                                   API (Django + simplejwt)
 │ POST /api/auth/login/ {email, password} ──►  valida credenciales (hash PBKDF2)
 │ ◄── 200 {access (15 min), refresh (1 día)}   │ login fallido → log security
 │ guarda tokens en EncryptedSharedPreferences   │
 │ GET /api/reservas/  Authorization: Bearer access ──► JWTAuthentication
 │                                               │ get_queryset(): USUARIO → sus reservas · ADMIN → todas
 │ ◄── 200 [...]                                 │
 │ (access vencido) ◄── 401                      │
 │ TokenAuthenticator: POST /api/auth/refresh/ ──► rota el refresh, el anterior va a blacklist
 │ ◄── 200 {access, refresh} → reintenta la solicitud original
 │ POST /api/auth/logout/ {refresh} ──►  refresh a blacklist
 │ borra los tokens del dispositivo → LoginActivity
```

---

## 4. Casos de prueba de seguridad

Detalle completo en la [[planilla de Testing](https://claude.ai/chat/Testing#3-planilla-de-test-cases)](Testing#3-planilla-de-test-cases).

| Caso | Prueba | Resultado esperado | Test | Frecuencia | Responsable | Resultado |
|------|--------|--------------------|------|------------|-------------|-----------|
| TC-11 | Registro con contraseña débil | 400, el usuario no se crea | AUT-API-07 · `PasswordValidatorTest` | En cada PR de autenticación y antes de cada merge a `main` | QA | ✅ |
| TC-12 | Solicitud sin token | 401 | AUT-API-12 | En cada ejecución de Newman | QA | ✅ |
| TC-13 | Ver y cancelar la reserva de otro usuario | 404 y registro en el log `security` | AUT-API-20 · AUT-API-21 | En cada PR de reservas o permisos; revisión semanal del log | Dev Backend | ✅ |
| TC-14 | Usuario común accede a la gestión de usuarios | 403 y registro en el log | AUT-API-24 | En cada PR de permisos | Responsable de Seguridad | ✅ |
| TC-15 | Asignarse el rol ADMIN desde el perfil | El rol no cambia | AUT-API-30 | En cada PR que toque serializers | Dev Backend | ✅ |
| — | Refresh usado después del logout | 401 | AUT-API-11 | Antes de cada merge a `main` | QA | ✅ |

Ejecución: `newman run tests/api/smartbooking.postman_collection.json -e tests/api/smartbooking.postman_environment.json -r "cli,htmlextra" --reporter-htmlextra-export tests/api/reporte-newman.html` (repositorio del backend) → 31/31.

---

## 5. Evidencias
- Reporte Newman: `smartbooking-backend/tests/api/reporte-newman.html`
- Log de seguridad: `smartbooking-backend/logs/security.log` (no versionado; extracto real en la sección P8)
- Video de la demostración de seguridad: {{VIDEO_SEGURIDAD}}