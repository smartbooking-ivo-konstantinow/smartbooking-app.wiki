## Modelo de datos

### Diagrama Entidad-Relación

<img width="1607" height="656" alt="DER-Smart" src="https://github.com/user-attachments/assets/289bf9bc-1752-40b7-a95a-306d12ebc435" />



### Modelo Relacional

- **USUARIO**(<u>id</u>, email, password, nombre, apellido, rol, activo, fecha_alta)
- **RESERVA**(<u>id</u>, *usuario_id*, fecha, hora_inicio, hora_fin, motivo, creada, modificada)

PK subrayada · FK en cursiva · `RESERVA.usuario_id` → `USUARIO.id`

### Decisiones de diseño

- Relación 1:N: un usuario tiene cero o muchas reservas; cada reserva pertenece a un único usuario.
- Los usuarios no se eliminan, se desactivan (`activo`), para conservar sus reservas.
- La baja de una reserva es una eliminación física; queda registrada en el log de auditoría.
- La contraseña se almacena como hash (128 caracteres), nunca en texto plano.
- RN03 (hora de fin posterior a la de inicio) se valida también con una restricción CHECK en la base.
- RN01 (superposición) se valida en el serializer, porque no se puede expresar con un UNIQUE.