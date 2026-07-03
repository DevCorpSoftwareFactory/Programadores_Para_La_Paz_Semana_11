# 📚 Programadores Por La Paz - Semana 11

## 🎯 Base de Datos, Autenticación, Interfaz y Trazabilidad

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Database](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 📖 Objetivo

Comprender cómo integrar **base de datos**, **autenticación de usuarios**, **interfaz básica** y **automatización** dentro de una aplicación Node.js.

---

## 📁 Estructura del Proyecto

```
semana11/
├── 📄 preguntas-semana11.txt           # Respuestas de selección múltiple
├── 📊 modelo-datos.txt                 # Modelo de datos comunitario
├── 🔐 autenticacion.txt                # Explicación de login y control
├── 🎨 interfaz.txt                     # Diseño de interfaz básica
└── 📄 reflexion-semana11.txt           # Reflexión sobre participación
```

---

## ✅ Contenido

### 📝 Preguntas de Selección Múltiple

| Pregunta | Tema | Respuesta |
|----------|------|-----------|
| 1 | ¿Qué es una base de datos? | Sistema que almacena y consulta información estructurada |
| 2 | ¿Qué significa CRUD? | Crear, leer, actualizar y eliminar datos |
| 3 | ¿Qué permite la autenticación? | Identificar usuarios y controlar acceso |
| 4 | ¿Por qué proteger datos sensibles? | Para evitar riesgos de privacidad o uso indebido |

### 📊 Modelo de Datos

**Entidad: Causa**
- id, titulo, descripcion, fecha
- Guardar causas comunitarias visibles en la plataforma

**Entidad: Apoyo**
- id, causa_id, usuario, fecha
- Registrar apoyos para seguimiento a la participación

### 🔐 Autenticación

- Login para identificar usuarios
- Rutas protegidas para información privada
- No exponer contraseñas, documentos, tokens

### 🎨 Interfaz

- Formulario para crear causas
- Botón de apoyo y contador
- Lista de causas disponibles

### 🤔 Reflexión

> *"Una plataforma comunitaria no solo debe funcionar; también debe proteger la información, organizar los datos y permitir seguimiento responsable."*

---

## 🛠️ Herramientas Utilizadas

- **Node.js** - Entorno de ejecución
- **Express** - Framework web
- **SQLite** - Base de datos ligera
- **GitHub** - Repositorio remoto

---

## 👨‍💻 Autor

**Devin Polanco Romero**

Programa: *Programadores Por La Paz*

Universidad de Cartagena

---

## 📅 Fecha de Entrega

Semana 11 - Julio 2026

---

## 📚 Referencias

- [SQLite Documentation](https://www.sqlite.org/docs.html)
- [Express Session](https://www.npmjs.com/package/express-session)
- [CRUD Operations](https://restfulapi.net/http-methods/)
