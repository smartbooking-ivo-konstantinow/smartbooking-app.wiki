# Ciberseguridad

## Plan de seguridad

| Política | Vulnerabilidad / ataque que previene | Implementación | Control | Responsable |
|---|---|---|---|---|
| **1. Contraseñas robustas.** Mínimo 9 caracteres (más de 8), con al menos una letra, un número y un carácter especial. Se rechazan además contraseñas comunes, solo numéricas o similares a los datos del usuario. | Fuerza bruta y ataques de diccionario | Backend: `usuarios/validators.py` (`ComposicionPasswordValidator`) y `AUTH_PASSWORD_VALIDATORS` en `config/settings.py` ([PR](https://github.com/smartbooking-ivo-konstantinow/smartbooking-backend/pull/4)). App: pendiente (#TK04). | Pruebas de valores límite y de composición en cada cambio del validador | Dev Backend |

## Requerimiento ↔ Política
<!-- Tabla: Requerimiento / Regla · Riesgo · Política aplicada · Evidencia -->

## Autenticación y autorización

## Logs y auditoría

## Casos de prueba de seguridad

## Evidencias (commits, PR y video)