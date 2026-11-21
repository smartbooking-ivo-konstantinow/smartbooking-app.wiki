# Ciberseguridad

## Plan de seguridad

| Política | Vulnerabilidad / ataque que previene | Implementación | Control | Responsable |
|---|---|---|---|---|
| **1. Contraseñas robustas.** Mínimo 9 caracteres (más de 8), con al menos una letra, un número y un carácter especial. Se rechazan además contraseñas comunes, solo numéricas o similares a los datos del usuario. | Fuerza bruta y ataques de diccionario | Backend: `usuarios/validators.py` (`ComposicionPasswordValidator`) y `AUTH_PASSWORD_VALIDATORS` en `config/settings.py` ([PR](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/4)). App: pendiente (#TK04). | Pruebas de valores límite y de composición en cada cambio del validador | Dev Backend |
| **2 y 3. Autenticación JWT y control de sesiones.** Access de 15 min, refresh de 1 día, rotación del refresh con blacklist del anterior. Se eligió JWT frente a sesiones de servidor porque la app móvil no maneja cookies de forma nativa y la API es stateless; frente a un token simple de DRF, porque JWT vence solo y permite renovar sin reingresar la contraseña. | Robo de sesión, reutilización de tokens robados | `SIMPLE_JWT` y `REST_FRAMEWORK` en `config/settings.py` ([PR](URL_DEL_PR)) | Prueba de reutilización de refresh rotado (401) en cada cambio de autenticación | Dev Backend |
| **8. Registros de seguridad.** Logger dedicado "security" que registra los intentos de login fallidos con fecha y hora, email, acción, recurso, resultado e IP. No se registran contraseñas ni tokens, y los archivos de log no se versionan. | Fuerza bruta (detección), auditoría de accesos | `usuarios/signals.py`, `LOGGING` en `config/settings.py` ([PR](URL_DEL_PR)) | Revisión semanal de `logs/security.log` y antes de cada merge a main | Dev Backend |
| **7. Almacenamiento seguro en el dispositivo.** Los tokens se guardan en EncryptedSharedPreferences, cifrados con una clave maestra del Android Keystore. La contraseña nunca se almacena. | Robo de sesión por acceso a los archivos de la app | `TokenManager.java` ([PR](URL_DEL_PR)) | Prueba de guardado y borrado en cada cambio de TokenManager | Dev Móvil |

## Requerimiento ↔ Política
<!-- Tabla: Requerimiento / Regla · Riesgo · Política aplicada · Evidencia -->

## Autenticación y autorización

## Logs y auditoría

## Casos de prueba de seguridad

## Evidencias (commits, PR y video)