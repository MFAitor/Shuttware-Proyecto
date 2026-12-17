# Shuttware-Proyecto

Índice principal del sistema **Shuttware** (gestión de estudio fotográfico).

Este repositorio actúa como punto de entrada al proyecto. El sistema está dividido en varios repositorios independientes. **Para tener acceso completo al proyecto debes acceder a cada uno de los siguientes enlaces**:

## Repositorios del sistema

### 1. Aplicación Android (cliente)
**[ShuttwareApp](https://github.com/MFAitor/ShuttwareApp)**  
Aplicación móvil desarrollada con Kotlin y Jetpack Compose. Permite a los clientes consultar sesiones, ver previews, solicitar huecos y recibir notificaciones.

### 2. API REST
**[Shuttware-API](https://github.com/MFAitor/Shuttware-API)**  
Backend desarrollado con Spring Boot (Java 21). Expone los endpoints utilizados por la aplicación Android y gestiona la lógica de negocio sobre la base de datos.

### 3. Aplicación de Escritorio (fotógrafo)
**[ShuttwareDesktop](https://github.com/MFAitor/ShuttwareDesktop)**  
Aplicación de escritorio en Java (Swing) para la gestión interna del estudio: clientes, huecos, sesiones, previews, solicitudes e informes.

### 4. Scripts de Base de Datos
**[ShuttWare](https://github.com/MFAitor/ShuttWare)**  
Scripts SQL para crear y configurar la base de datos MySQL `shuttware` (tablas, claves, procedimientos almacenados y triggers).

---

## Cómo empezar

1. Clona o accede a cada uno de los repositorios anteriores.
2. Empieza por la base de datos (`ShuttWare`) para crear la estructura.
3. Levanta la API (`Shuttware-API`).
4. Usa la aplicación de escritorio (`ShuttwareDesktop`) para la gestión del fotógrafo.
5. Instala la aplicación Android (`ShuttwareApp`) para el lado cliente.

Cada repositorio contiene su propio `README.md` con instrucciones específicas de configuración y uso.

## Autor

**Aitor Maceiras Franco**  
Técnico Superior en Desarrollo de Aplicaciones Multiplataforma (DAM)

---

*Proyecto Shuttware — Sistema de gestión de estudio fotográfico.*
