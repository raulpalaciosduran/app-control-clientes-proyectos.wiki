# Base de Datos – EPS Vial

## 📌 Descripción
Esta sección documenta el diseño y la implementación de la base de datos utilizada en la **App de Control de Clientes y Proyectos**.  
Incluye el modelo relacional, scripts SQL, capturas de configuración y evidencias de pruebas.

---

## 🗂️ Modelo Relacional
*(Inserta aquí tu diagrama entidad-relación o tablas en imagen/enlace)*

Tablas principales:
- **Cliente**: datos generales del cliente (nombre, contacto, RFC).  
- **Proyecto**: proyectos asociados a cada cliente (nombre, descripción, fechas).  
- **Pago**: registros de pagos vinculados a proyectos (monto, fecha, estado).  
- **Usuario**: credenciales para login personalizado (fase IV).  

---

## ⚙️ Scripts SQL
Ejemplo de creación de tabla Cliente:
```sql
CREATE TABLE Cliente (
    id_cliente INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    contacto VARCHAR(100),
    rfc VARCHAR(13)
);
