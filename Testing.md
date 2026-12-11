<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Testing – SmartBooking</h1>
<blockquote>
<p>Plan de pruebas, estrategia de automatización, planilla de casos, trazabilidad y evidencias
del proyecto SmartBooking (app Android + API Django REST Framework + MySQL).</p>
<p>Enlaces: <a href="https://claude.ai/chat/9afc4992-5e89-4c30-8520-6fb431fe73a4?artifact=9d64323a-675b-4ad8-8c1b-3b64005feb7f#3-planilla-de-test-cases">Planilla de Test Cases</a> · <a href="https://claude.ai/chat/9afc4992-5e89-4c30-8520-6fb431fe73a4?artifact=9d64323a-675b-4ad8-8c1b-3b64005feb7f#4-matriz-de-trazabilidad">Matriz de Trazabilidad</a> · <a href="https://github.com/orgs/smartbooking-ivo-konstantinow/projects/1/views/1">Tablero Kanban</a> · <a href="https://claude.ai/chat/Accesibilidad">Accesibilidad</a> · <a href="https://claude.ai/chat/Ciberseguridad">Ciberseguridad</a></p>
</blockquote>
<hr>
<h2>1. Plan de pruebas</h2>
<h3>1.1 Objetivo</h3>
<p>Verificar que la app SmartBooking y su API cumplen los requerimientos funcionales, las reglas de negocio
RN01–RN05 y los requisitos de seguridad y accesibilidad, detectando defectos antes de la entrega.</p>
<h3>1.2 Alcance</h3>

Se prueba | No se prueba
-- | --
Validaciones locales de la app (contraseña robusta, fechas y horarios) | Pruebas de carga, estrés y rendimiento
Comunicación HTTP de la app (Retrofit, Interceptor, JWT, renovación del token, errores 400/401/403/500) | Compatibilidad con múltiples versiones de Android (se prueba en un único dispositivo Android 12)
Contrato de los endpoints de la API (auth, perfil, reservas, usuarios) | Pruebas de penetración automatizadas
Flujos críticos de interfaz (login y alta de reserva) | SPA web en Angular (se usa Django Admin para verificar la sincronización)
Integración con otras apps mediante Intents (llamada, email) | Despliegue con HTTPS (el backend corre en entorno local)
Accesibilidad (automática con espresso-accessibility y manual con TalkBack) |  
Flujos completos de extremo a extremo (smoke sobre el APK instalado) |  


<h2>8. Lecciones aprendidas</h2>
<ul>
<li><strong>Contaminación entre pruebas:</strong> en Postman, un token pisado por otro login generó falsos positivos. Se resolvió con variables separadas por usuario y limpieza al final de la colección.</li>
<li><strong>Falso positivo en un caso de seguridad:</strong> AUT-API-30 (asignación masiva) estaba configurado como <code>GET</code>: el test pasaba porque leía el perfil y veía el rol sin cambios, pero nunca enviaba el <code>PUT</code> con <code>rol: ADMIN</code>. Se corrigió el método y se agregó la aserción "Los campos editables sí se actualizan", que falla si el request no modifica el perfil. Lección: un test debe verificar que la acción ocurrió, no solo el estado final.</li>
<li><strong>Configuración fuera del repositorio:</strong> la colección dependía de <code>base_url</code> definida en el Postman local; ejecutada con Newman en limpio, fallaban los 31 requests. Se agregó <code>tests/api/smartbooking.postman_environment.json</code> al repositorio.</li>
<li><strong>Fallo del entorno vs. fallo del producto:</strong> el error del runner de Gradle se diagnosticó y documentó sin registrarlo como bug de la app.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Testing – SmartBooking

> Plan de pruebas, estrategia de automatización, planilla de casos, trazabilidad y evidencias
> del proyecto SmartBooking (app Android + API Django REST Framework + MySQL).
>
> Enlaces: [[Planilla de Test Cases](https://claude.ai/chat/9afc4992-5e89-4c30-8520-6fb431fe73a4?artifact=9d64323a-675b-4ad8-8c1b-3b64005feb7f#3-planilla-de-test-cases)](#3-planilla-de-test-cases) · [[Matriz de Trazabilidad](https://claude.ai/chat/9afc4992-5e89-4c30-8520-6fb431fe73a4?artifact=9d64323a-675b-4ad8-8c1b-3b64005feb7f#4-matriz-de-trazabilidad)](#4-matriz-de-trazabilidad) · [[Tablero Kanban](https://github.com/orgs/smartbooking-ivo-konstantinow/projects/1/views/1)](https://github.com/orgs/smartbooking-ivo-konstantinow/projects/1/views/1) · [[Accesibilidad](https://claude.ai/chat/Accesibilidad)](Accesibilidad) · [[Ciberseguridad](https://claude.ai/chat/Ciberseguridad)](Ciberseguridad)

---

## 1. Plan de pruebas

### 1.1 Objetivo
Verificar que la app SmartBooking y su API cumplen los requerimientos funcionales, las reglas de negocio
RN01–RN05 y los requisitos de seguridad y accesibilidad, detectando defectos antes de la entrega.

### 1.2 Alcance
| Se prueba | No se prueba |
|-----------|--------------|
| Validaciones locales de la app (contraseña robusta, fechas y horarios) | Pruebas de carga, estrés y rendimiento |
| Comunicación HTTP de la app (Retrofit, Interceptor, JWT, renovación del token, errores 400/401/403/500) | Compatibilidad con múltiples versiones de Android (se prueba en un único dispositivo Android 12) |
| Contrato de los endpoints de la API (auth, perfil, reservas, usuarios) | Pruebas de penetración automatizadas |
| Flujos críticos de interfaz (login y alta de reserva) | SPA web en Angular (se usa Django Admin para verificar la sincronización) |
| Integración con otras apps mediante Intents (llamada, email) | Despliegue con HTTPS (el backend corre en entorno local) |
| Accesibilidad (automática con espresso-accessibility y manual con TalkBack) | |
| Flujos completos de extremo a extremo (smoke sobre el APK instalado) | |

### 1.3 Requerimientos cubiertos
**Funcionales:** registro, login, logout, perfil, CRUD de reservas, gestión de usuarios (admin), contacto y sala; reglas RN01 a RN05.
**No funcionales:** seguridad (contraseñas robustas, JWT con expiración y renovación, autorización por rol y propiedad, logs de auditoría), accesibilidad (WCAG 2.2 AA aplicada a mobile: etiquetas, contraste, tamaño táctil), manejo de errores (mensajes claros, sin cierres inesperados) y usabilidad.

### 1.4 Tipos de prueba
Funcional, negativa, regresión, smoke, integración, seguridad y accesibilidad.

### 1.5 Entorno
| Elemento | Valor |
|----------|-------|
| Dispositivo | Samsung SM-A125M (físico, por USB) |
| Android / API level | Android 12 · API 31 (app: minSdk 21, compileSdk 33) |
| URL del backend | `BASE_URL=http://127.0.0.1:8000/api/` en `local.properties`, con `adb reverse tcp:8000 tcp:8000` (dispositivo físico por USB). En emulador: `http://10.0.2.2:8000/api/` |
| Backend | Django 6.1.3 + DRF + simplejwt; MySQL 8.4 en Docker |
| Datos de prueba | Comando `python manage.py crear_datos_demo` |

| Usuario de demostración | Contraseña | Rol |
|-------------------------|------------|-----|
| admin@smartbooking.com | Admin#2026 | ADMIN |
| prueba@mail.com | Clave#123 | USUARIO |
| atacante@mail.com | Clave#123 | USUARIO (pruebas de acceso indebido) |

> Credenciales exclusivamente de demostración. No deben existir en un entorno productivo.

### 1.6 Herramientas
JUnit 4 · MockWebServer 3.14.9 · Postman (colección v2.1) + Newman con reporter htmlextra · Espresso, Espresso-Intents y espresso-accessibility · TalkBack · GitHub Issues y Projects (Kanban).

### 1.7 Criterios de entrada y salida
- **Entrada:** backend levantado y migrado, datos demo cargados, app y APK de test instalados en el dispositivo, historias de usuario con criterios de aceptación.
- **Salida:** 100 % de los casos ejecutados, ningún defecto de severidad crítica o alta abierto, evidencias publicadas y cada test automatizado integrado por PR y en verde.

### 1.8 Riesgos
| Riesgo | Impacto | Mitigación |
|--------|---------|------------|
| Contaminación de datos entre pruebas (tokens o registros que una prueba deja a otra) | Falsos positivos o negativos | Variables separadas por usuario, IDs buscados por email, limpieza al final de la colección |
| Fallas del entorno ajenas a la app (runner, adb, red) | Resultados no confiables | Diagnóstico y documentación separada del producto (ver 5.3) |
| Un único dispositivo de prueba | Defectos de compatibilidad no detectados | Se documenta como fuera de alcance; minSdk 21 declarado |
| Dependencia del backend local | Pruebas E2E bloqueadas si el servidor cae | Comandos de arranque documentados en el README; E2E-14 verifica el manejo de esa falla |
| Tiempo limitado (examen individual) | Cobertura parcial | Priorización por riesgo: seguridad y reglas de negocio primero |

---

## 2. Estrategia de automatización (pirámide)

```
                 ▲
                /E2E\             14 casos manuales (AUT-E2E)
               /─────\
              /UI·SYS·\           Espresso: 3 UI + 2 SYS + 2 ACC
             /───ACC───\
            /    API    \         Postman + Newman: 31 requests
           /─────────────\
          /  Integración  \       MockWebServer: 6 tests
         /─────────────────\
        /     Unitarias     \     JUnit: 10 tests
       ───────────────────────
```

| Capa | Qué se prueba | Herramienta | Código | Cantidad | Justificación |
|------|---------------|-------------|--------|----------|---------------|
| Unitaria local (JVM) | Validadores de contraseña (`PasswordValidatorTest`) y de fechas y horarios RN02/RN03 (`ReservaValidatorTest`) | JUnit 4 | AUT-UNIT | 10 | Rápidas, deterministas, sin dispositivo; señalan la causa exacta |
| Integración de red | Parseo de respuestas y manejo de 400/401/403/500 y timeout sin red real (`ApiServiceTest`) | MockWebServer | AUT-NET | 6 | Simula el servidor: prueba la app aislada del backend |
| API externa (caja negra) | Contrato de los endpoints que consume la app, reglas de negocio y seguridad | Postman + Newman | AUT-API | 31 | Valida el backend real; repetible desde la línea de comandos |
| UI instrumentada | Flujos críticos: login y alta de reserva | Espresso | AUT-UI | 3 | Más lentas: solo flujos críticos |
| Sistema | Interacción con otras apps (marcador, email) | Espresso-Intents | AUT-SYS | 2 | Verifica el Intent sin abrir apps externas reales |
| Accesibilidad | Pautas de Android y WCAG 2.2 AA | espresso-accessibility + TalkBack | ACC | 2 + manual | Lo automático detecta etiquetas, contraste y tamaño; lo manual, orden de lectura |
| E2E caja negra | APK instalado, flujo smoke completo | Checklist manual | AUT-E2E | 14 | Atraviesa app, API y base; automatizarlo es costoso y frágil |

La base concentra pruebas rápidas, baratas y precisas. Hacia la punta, las pruebas son más lentas y costosas,
pero validan el sistema integrado tal como lo usa la persona.

---

## 3. Planilla de Test Cases

| ID | HU | Título | Precondiciones | Pasos | Datos de prueba | Resultado esperado | Resultado obtenido | Estado | Tipo | Capa | ¿Automatizable? | Herramienta / ID |
|----|----|--------|----------------|-------|-----------------|--------------------|--------------------|--------|------|------|-----------------|------------------|
| TC-01 | US02 (#2) | Login sin email | App en la pantalla de login | Tocar "Ingresar" con los campos vacíos | — | Se muestra "Ingresá tu email" | Igual al esperado | ✅ Pasó | Negativa | UI instrumentada | Sí: se repite en cada cambio de la pantalla y es determinista | Espresso · AUT-UI-01 · `LoginActivityTest#ingresar_sinEmail_muestraError` |
| TC-02 | US02 (#2) | Login con credenciales válidas | Backend activo, datos demo | Ingresar email y contraseña → Ingresar | prueba@mail.com / Clave#123 | 200 con access y refresh; abre Home con el nombre del usuario | Igual al esperado | ✅ Pasó | Funcional / smoke | API externa + E2E | Sí (API) · No (E2E: requiere dispositivo y backend, se ejecuta como smoke) | Newman · AUT-API-01 · AUT-API-04 (contraseña incorrecta) · E2E-01 |
| TC-03 | US05 (#24) | Alta de reserva sin fecha | Usuario logueado, formulario de reserva | Completar horas sin fecha → Guardar | — | Se muestra "Elegí una fecha" | Igual al esperado | ✅ Pasó | Negativa | UI instrumentada | Sí: flujo crítico, determinista | Espresso · AUT-UI-02 · `ReservaFormActivityTest#guardar_sinFecha_muestraError` |
| TC-04 | US05 (#24) | Hora de fin anterior a la de inicio (RN03) | Formulario de reserva | Fecha 2030-01-15, inicio 12:00, fin 11:00 → Guardar | 12:00 / 11:00 | "La hora de fin debe ser posterior a la de inicio." | Igual al esperado | ✅ Pasó | Negativa | UI instrumentada + unitaria | Sí: regla de negocio que no debe romperse | Espresso · AUT-UI-03 · `ReservaFormActivityTest#guardar_finAnteriorAInicio_muestraErrorRN03` · JUnit · AUT-UNIT · `ReservaValidatorTest#finAnteriorAInicio_rechazaPorHorario`, `#finIgualAInicio_rechazaPorHorario` |
| TC-05 | US05 (#24) | Reserva en fecha pasada (RN02) | Formulario de reserva | Elegir una fecha anterior a hoy → Guardar | Fecha de ayer | Rechazo con mensaje claro (app y API) | Igual al esperado | ✅ Pasó | Negativa | Unitaria + API externa | Sí: validador puro, determinista | JUnit · AUT-UNIT · `ReservaValidatorTest#fechaPasada_rechazaPorPasado`, `#mismoDiaHoraPasada_rechazaPorPasado` · Newman · AUT-API-18 |
| TC-06 | US05 (#24) | Reserva superpuesta (RN01) | Existe reserva mañana 10:00–11:00 | Crear otra reserva mañana 10:30–11:30 | — | 400 con el motivo; la app lo muestra y no crea la reserva | Igual al esperado | ✅ Pasó | Negativa | API externa + E2E | Sí (API) | Newman · AUT-API-17 · E2E-04 |
| TC-07 | US08 (#27) | Modificación parcial de reserva (regresión BUG-01) | Reserva existente | PATCH `/api/reservas/{id}/` enviando solo `hora_fin` | `{"hora_fin": "..."}` | 200 (antes devolvía 500 por KeyError) | Igual al esperado | ✅ Pasó | Regresión | API externa | Sí: evita que el defecto vuelva a aparecer | Newman · AUT-API-16 |
| TC-08 | US06 (#25) | Admin ve las reservas de todos (RN05) | Reservas de varios usuarios | Login como admin → Reservas | admin@smartbooking.com | Lista con las reservas de todos los usuarios | Igual al esperado | ✅ Pasó | Funcional | API externa + E2E | Sí (API) | Newman · AUT-API-14 · E2E-05 |
| TC-09 | US14 (#33) | Llamar desde Contacto | Pantalla Contacto | Tocar "Llamar" | — | Intent `ACTION_DIAL` con `tel:+543515550100` | Igual al esperado | ✅ Pasó | Integración | Sistema | Sí: se verifica el Intent sin abrir el marcador | Espresso-Intents · AUT-SYS-01 · `ContactoActivityTest#llamar_lanzaElMarcadorConElTelefono` |
| TC-10 | US14 (#33) | Enviar email desde Contacto | Pantalla Contacto | Tocar "Email" | — | Intent `ACTION_SENDTO` con `mailto:contacto@smartbooking.com` y asunto | Igual al esperado | ✅ Pasó | Integración | Sistema | Sí | Espresso-Intents · AUT-SYS-02 · `ContactoActivityTest#email_lanzaElCorreoConDestinatarioYAsunto` |
| TC-11 | US01 (#1) | **[SEG]** Registro con contraseña débil | Backend activo | POST `/api/auth/register/` con contraseña débil | `123456` | 400 con el detalle del validador; el usuario no se crea | Igual al esperado | ✅ Pasó | Seguridad / negativa | API externa + unitaria | Sí | Newman · AUT-API-07 · JUnit · AUT-UNIT · `PasswordValidatorTest#ochoCaracteres_rechazaPorLargo`, `#sinLetra_…`, `#sinNumero_…`, `#sinCaracter_rechazaPorComposicion` |
| TC-12 | US06 (#25) | **[SEG]** Solicitud sin token o con token inválido | Backend activo | GET `/api/reservas/` sin encabezado Authorization | — | 401 | Igual al esperado | ✅ Pasó | Seguridad / negativa | API externa | Sí | Newman · AUT-API-12 |
| TC-13 | US08 (#27) | **[SEG]** Acceso a reserva ajena (IDOR, RN04) | Reserva de prueba@mail.com existente | Como atacante: GET y DELETE `/api/reservas/{id}/` | Token de atacante | 404 (no revela la existencia) y evento en el log `security` | Igual al esperado | ✅ Pasó | Seguridad | API externa | Sí | Newman · AUT-API-20 · AUT-API-21 |
| TC-14 | US11 (#30) | **[SEG]** Usuario común en gestión de usuarios (RN05) | Usuario sin rol ADMIN | GET `/api/usuarios/` | Token de prueba | 403 y evento en el log `security` | Igual al esperado | ✅ Pasó | Seguridad | API externa | Sí | Newman · AUT-API-24 |
| TC-15 | US10 (#29) | **[SEG]** Asignación masiva en el perfil | Usuario logueado | PUT `/api/perfil/` enviando `rol: ADMIN` | `{"rol": "ADMIN"}` | El rol no cambia (campo de solo lectura) | Igual al esperado | ✅ Pasó | Seguridad | API externa | Sí | Newman · AUT-API-30 |
| TC-16 | US02 (#2) | Accesibilidad de Login y Contacto | — | Ejecutar `AccesibilidadTest` | — | Sin violaciones de AccessibilityChecks | Sin hallazgos | ✅ Pasó | Accesibilidad | UI instrumentada | Sí (chequeo automático) · el orden de lectura con TalkBack es manual | espresso-accessibility · ACC-01 / ACC-02 · `AccesibilidadTest#login_cumpleChequeosDeAccesibilidad`, `#contacto_cumpleChequeosDeAccesibilidad` |

### 3.1 Casos de seguridad: frecuencia y responsable
| Caso | Frecuencia | Responsable |
|------|-----------|-------------|
| TC-11 Contraseña débil | En cada PR que toque autenticación y antes de cada merge a `main` | QA |
| TC-12 Sin token | En cada ejecución de la colección Newman (antes de cada merge a `main`) | QA |
| TC-13 IDOR sobre reservas | En cada PR que toque reservas o permisos; revisión semanal del log `security` | Dev Backend |
| TC-14 Acceso a gestión de usuarios | En cada PR que toque permisos; revisión semanal del log | Responsable de Seguridad |
| TC-15 Asignación masiva | En cada PR que toque serializers | Dev Backend |

---

## 4. Matriz de Trazabilidad

Cada test automatizado se rastrea hasta su caso de prueba y, a través de él, hasta la Historia de Usuario.

| HU | Requerimiento / Regla | Caso(s) de prueba | Test(s) automatizado(s) | Estado |
|----|-----------------------|-------------------|--------------------------|--------|
| US01 (#1) | Registro con contraseña robusta | TC-11 | AUT-UNIT (`PasswordValidatorTest`, 5 tests) · AUT-API-06/07 | ✅ |
| US02 (#2) | Login / logout con JWT | TC-01, TC-02, TC-16 | AUT-UI-01 · AUT-API-01 a 04 · ACC-01 · E2E-01/02/13 | ✅ |
| US12 (#31) | Sesión y errores: renovación del token, 401/403/400 | — | AUT-API-08, 11, 12 · AUT-NET (`ApiServiceTest#listarReservas_401_noEsExitosa`, `#listarReservas_403_devuelveElDetalle`, `#crearReserva_400_devuelveElMensajeDeValidacion`) · renovación automática verificada manualmente por log (401 → refresh 200 → 200) | ✅ |
| US05 (#24) | Alta de reserva · RN01 · RN02 · RN03 | TC-03 a TC-06 | AUT-UI-02/03 · AUT-UNIT (`ReservaValidatorTest`, 5 tests) · AUT-NET (`#crearReserva_400_devuelveElMensajeDeValidacion`) · AUT-API-13, 17, 18, 19 · E2E-03/04 | ✅ |
| US06 (#25) | Listado y detalle · RN04 | TC-12 | AUT-API-12, 14 · AUT-NET (`ApiServiceTest#listarReservas_200_parseaLaLista`) · E2E-07 | ✅ |
| US03 (#3) | Cerrar sesión (blacklist del refresh, borrado del token) | — | AUT-API-09, 10, 11 · E2E-13 | ✅ |
| US04 (#4) | Menú según rol | — | E2E-10 | ✅ |
| US07 (#26) | Detalle de reserva (datos por Intent) | — | AUT-API-15, 20 · E2E-06 | ✅ |
| US08 (#27) | Modificación de reserva · RN04 | TC-07, TC-13 | AUT-API-16 · E2E-06 | ✅ |
| US09 (#28) | Cancelación con confirmación · RN04 | TC-13 | AUT-API-21, 22 · E2E-08 | ✅ |
| US13 (#32) | Sala (multimedia) | — | E2E manual | ✅ |
| US06 (#25) | Admin gestiona todas las reservas · RN05 | TC-08 | AUT-API-14 · E2E-05/06 | ✅ |
| US11 (#30) | Gestión de usuarios · RN05 | TC-14 | AUT-API-23 a 28 · E2E-09/10 | ✅ |
| US10 (#29) | Ver y editar el perfil | TC-15 | AUT-API-05, 29, 30, 31 · E2E-11 | ✅ |
| US14 (#33) | Contacto (Intents) | TC-09, TC-10 | AUT-SYS-01/02 · ACC-02 · E2E-12 | ✅ |
| — | Manejo de errores de red | — | AUT-NET (`ApiServiceTest#listarReservas_500ConHtml_usaElMensajePorDefecto`, `#listarReservas_sinRespuesta_fallaPorTimeout`) · E2E-14 | ✅ |

---

## 5. Cómo ejecutar las pruebas

### 5.1 Unitarias e integración de red (sin dispositivo)
```powershell
cd smartbooking-app
.\gradlew testDebugUnitTest
```
Reporte: `app/build/reports/tests/testDebugUnitTest/index.html` · Resultado: **16/16**.

### 5.2 API (Postman + Newman)
Con el backend levantado y `crear_datos_demo` ejecutado:
```powershell
cd smartbooking-backend
npm install -g newman newman-reporter-htmlextra
newman run tests/api/smartbooking.postman_collection.json -e tests/api/smartbooking.postman_environment.json -r "cli,htmlextra" --reporter-htmlextra-export tests/api/reporte-newman.html
```
Resultado: **31/31 requests, 51 aserciones** en verde · Reporte: `tests/api/reporte-newman.html`.
La colección es reproducible: busca los IDs por email, genera la fecha de mañana en un pre-request y limpia al final lo que crea.

### 5.3 UI, sistema y accesibilidad (Espresso, con dispositivo)
Dispositivo conectado por USB, con depuración activada y animaciones desactivadas:
```powershell
cd smartbooking-app
.\gradlew installDebug installDebugAndroidTest
adb shell am instrument -w com.smartbooking.app.test/androidx.test.runner.AndroidJUnitRunner
```
Resultado: **OK (7 tests)** · Evidencia: `docs/evidencias/espresso-2026-12-10.txt`.

> **Hallazgo de entorno:** en el dispositivo físico, `.\gradlew connectedDebugAndroidTest` falla con un
> `NullPointerException` interno del runner de Gradle (Unified Test Platform) antes de ejecutar los tests.
> No es un defecto de la app: ejecutados con `am instrument`, los 7 tests pasan.

### 5.4 E2E (manual)
Checklist con justificación y resultados: `docs/checklist-e2e.md` → **14/14 OK**.

---

## 6. Resultados

| Capa | Ejecutados | Pasaron | Fallaron |
|------|-----------|---------|----------|
| Unitaria + integración de red | 16 | 16 | 0 |
| API externa | 31 | 31 | 0 |
| UI + sistema + accesibilidad | 7 | 7 | 0 |
| E2E manual | 14 | 14 | 0 |
| **Total** | **68** | **68** | **0** |

## 7. Defectos reportados

| ID | Issue | Descripción | Detectado por | Corrección | Estado |
|----|-------|-------------|---------------|------------|--------|
| BUG-01 | #79 | PATCH parcial de reserva devolvía 500 (KeyError en la validación) | Postman (AUT-API) | `validate()` toma el valor actual de la instancia cuando el campo no viene (backend PR #15) | ✅ Cerrado |
| BUG-02 | #80 | La app en el emulador recibía 400 por `ALLOWED_HOSTS` vacío | Prueba manual en el emulador | `ALLOWED_HOSTS` leído desde `.env` (backend PR #17) | ✅ Cerrado |
| BUG-03 | #81 | Contraste insuficiente en las tarjetas de la lista (accesibilidad) | Revisión de accesibilidad | Fondo #424242 con texto #FFFFFF (≈10:1, WCAG 1.4.3) | ✅ Cerrado |

## 8. Lecciones aprendidas
- **Contaminación entre pruebas:** en Postman, un token pisado por otro login generó falsos positivos. Se resolvió con variables separadas por usuario y limpieza al final de la colección.
- **Falso positivo en un caso de seguridad:** AUT-API-30 (asignación masiva) estaba configurado como `GET`: el test pasaba porque leía el perfil y veía el rol sin cambios, pero nunca enviaba el `PUT` con `rol: ADMIN`. Se corrigió el método y se agregó la aserción "Los campos editables sí se actualizan", que falla si el request no modifica el perfil. Lección: un test debe verificar que la acción ocurrió, no solo el estado final.
- **Configuración fuera del repositorio:** la colección dependía de `base_url` definida en el Postman local; ejecutada con Newman en limpio, fallaban los 31 requests. Se agregó `tests/api/smartbooking.postman_environment.json` al repositorio.
- **Fallo del entorno vs. fallo del producto:** el error del runner de Gradle se diagnosticó y documentó sin registrarlo como bug de la app.