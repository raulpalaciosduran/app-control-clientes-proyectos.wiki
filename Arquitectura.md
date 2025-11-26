# Arquitectura del Proyecto – EPS Vial

## 📌 Descripción
Esta sección documenta la arquitectura general de la aplicación **App de Control de Clientes y Proyectos**.  
Incluye diagramas UML, explicación de módulos, flujo de datos y decisiones técnicas tomadas en la Fase III.

---

## 🗂️ Componentes principales
- **Frontend:** Interfaces de usuario (JavaFX / HTML según prototipo).  
- **Backend:** API REST con Spring Boot.  
- **Base de Datos:** H2 en fase inicial, migración a MySQL en Fase IV.  
- **Gestión de Evidencias:** Trello + GitHub para trazabilidad.  

---

## 📐 Diagrama UML
*(Inserta aquí tu diagrama de clases o de arquitectura en imagen o enlace)*

Ejemplo de estructura:
- Cliente  
- Proyecto  
- Pago  
- Usuario (login personalizado en Fase IV)

---

## 🔄 Flujo de datos
1. El usuario inicia sesión en el sistema.  
2. Se consulta la base de datos para validar credenciales.  
3. El sistema permite registrar clientes y proyectos.  
4. Los pagos se asocian a proyectos y se calculan saldos pendientes.  
5. Evidencias se documentan en Trello y GitHub.  

---

## ⚙️ Decisiones técnicas
- Uso de **Spring Boot** para modularidad y escalabilidad.  
- **H2 Database** para pruebas rápidas y evidencias iniciales.  
- Migración a **MySQL** para entorno productivo.  
- Integración con **GitHub** y **Trello** para trazabilidad académica y profesional.  

---

## 📸 Evidencias
- Capturas de diagramas UML.  
- Capturas de configuración de BD.  
- Capturas de Trello vinculadas a commits.  

---
