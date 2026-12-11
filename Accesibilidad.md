# Accesibilidad – SmartBooking

> Informe de accesibilidad de la app Android: pautas aplicadas, resultados del chequeo automático (ACC) y recorrido manual con TalkBack sobre los flujos críticos.
> Referencia: WCAG 2.2 nivel AA aplicada a mobile y pautas de accesibilidad de Android.

Issues relacionados: [etiqueta accesibilidad](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/issues?q=label%3Aaccesibilidad) · [ACC – Recorrido con TalkBack e informe (#89)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/issues/89) · [BUG-03: contraste insuficiente (#81)](https://github.com/smartbooking-ivo-konstantinow/smartbooking-app/issues/81)

---

## 1. Pautas aplicadas en el diseño

| Pauta | WCAG 2.2 / Android | Cómo se aplica en la app |
|-------|--------------------|--------------------------|
| Contenido no textual con alternativa | 1.1.1 · `contentDescription` | Imágenes (sala) y botones de ícono (FAB +) tienen `contentDescription`. Los botones de acción de la lista de usuarios incluyen el email afectado (por ejemplo, "Desactivar a prueba@mail.com"), para que TalkBack indique sobre quién se aplica la acción |
| Contraste mínimo | 1.4.3 (AA, 4,5:1) | Tarjetas con fondo #424242 y texto #FFFFFF (≈10:1) y texto secundario #E0E0E0. Corregido a partir del BUG-03 |
| Tamaño del área táctil | 2.5.8 (AA) · Android: 48 dp | Botones con `minHeight="48dp"`; las acciones apiladas de la tarjeta de usuario mantienen 48 dp cada una |
| Orden de foco lógico | 2.4.3 | Layouts lineales de arriba hacia abajo: el orden de lectura coincide con el orden visual |
| Identificación de errores | 3.3.1 · `TextInputLayout.setError()` | Los errores de validación se muestran junto al campo que los produce, con texto claro ("Ingresá tu email", "Elegí una fecha") |
| Nombre, función y valor | 4.1.2 | Se usan componentes nativos (EditText, Button, RecyclerView), que exponen su rol a TalkBack ("editar casilla", "botón") |
| Etiquetas en los formularios | 3.3.2 | Cada campo tiene un hint o etiqueta visible que TalkBack anuncia |

---

## 2. Chequeo automático (ACC-01 y ACC-02)

**Herramienta:** `espresso-accessibility` (Accessibility Test Framework de Google) con `AccessibilityChecks.enable().setRunChecksFromRootView(true)`. Revisa toda la jerarquía de vistas en busca de elementos sin etiqueta, áreas táctiles menores a 48 dp, contraste insuficiente y etiquetas duplicadas.

| Test | Pantalla | Clase#método | Resultado |
|------|----------|--------------|-----------|
| ACC-01 | Login | `AccesibilidadTest#login_cumpleChequeosDeAccesibilidad` | ✅ Sin hallazgos |
| ACC-02 | Contacto | `AccesibilidadTest#contacto_cumpleChequeosDeAccesibilidad` | ✅ Sin hallazgos |

Ejecución (dispositivo conectado):
```powershell
.\gradlew installDebug installDebugAndroidTest
adb shell am instrument -w -e class com.smartbooking.app.AccesibilidadTest com.smartbooking.app.test/androidx.test.runner.AndroidJUnitRunner
```
Evidencia: `docs/evidencias/espresso-2026-12-10.txt` (OK, 7 tests).

**Límite del chequeo automático:** detecta problemas estructurales, pero no puede evaluar si lo que se anuncia tiene sentido ni si el orden de lectura es lógico para una persona. Por eso se complementa con el recorrido manual.

---

## 3. Recorrido manual con TalkBack

**Entorno:** Samsung SM-A125M · Android 12 · TalkBack activado (navegación con deslizamiento a la derecha / izquierda y doble toque para activar).
**Flujo crítico recorrido:** Login → Inicio → Reservas → Formulario de alta → Contacto.
**Fecha:** 11/12/2026 · **Responsable:** QA

| Pantalla | Elemento | Lo que anuncia TalkBack | ¿Correcto? |
|----------|----------|-------------------------|------------|
| Login | Campo email | "Email, editar casilla. Para ingresar texto, tocar dos veces y mantener presionado" | ✅ |
| Login | Campo contraseña | "Contraseña, editar casilla. Para ingresar texto, tocar dos veces…" | ✅ (no lee el contenido de la contraseña) |
| Login | Botón Ingresar | "Ingresar, botón. Tocar dos veces para activar" | ✅ |
| Login | Error con el campo vacío | Anuncia el error del campo: pide ingresar el email ("Ingresá tu email") | ✅ |
| Inicio | Botones del menú | "[nombre de la opción], botón. Tocar dos veces para activar" | ✅ |
| Reservas | Tarjeta de reserva | Lee la fecha, el horario y el motivo de la reserva | ✅ |
| Reservas | Botón + (FAB) | Anuncia su `contentDescription` (`@string/reservas_nueva`) y el rol "botón": el ícono + no queda sin nombre | ✅ |
| Formulario | Fecha, hora de inicio, hora de fin, motivo | Se anuncian con su etiqueta y su rol | ✅ |
| Formulario | Botón Guardar | "Guardar, botón. Tocar dos veces para activar" | ✅ |
| Contacto | Botones Llamar, Email y Ubicación | "[acción], botón. Tocar dos veces para activar" | ✅ |

**Orden de lectura:** en todas las pantallas recorridas sigue el orden visual, de arriba hacia abajo, sin saltos ni elementos repetidos. ✅
**Activación:** todas las acciones del flujo se pudieron ejecutar con doble toque. ✅

---

## 4. Hallazgos

| ID | Hallazgo | Pauta | Severidad | Estado |
|----|----------|-------|-----------|--------|
| BUG-03 (#81) | Contraste insuficiente del texto en las tarjetas de la lista | WCAG 1.4.3 | Media | ✅ Corregido (fondo #424242 / texto #FFFFFF, ≈10:1) |
| — | En el recorrido con TalkBack no se encontraron elementos sin etiqueta, saltados ni repetidos | — | — | — |

## 5. Conclusión

La app cumple las pautas verificadas para los flujos críticos: los elementos interactivos tienen nombre y rol, el orden de lectura es lógico, las áreas táctiles respetan los 48 dp y el contraste supera el mínimo AA. El único defecto detectado (contraste, BUG-03) se corrigió y se verificó.

**Mejoras posibles (fuera de alcance):** anunciar los cambios de estado de la lista (carga, lista vacía) con `announceForAccessibility`, y verificar el escalado de texto con tamaños de fuente grandes del sistema.