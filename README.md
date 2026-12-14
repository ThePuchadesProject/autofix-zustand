<div align="center">
  <img src="./public/favicon.ico" alt="AutoFix Logo" width="64" />
  <h1>AutoFix — Workshop Management</h1>
  <p><a href="#english">English</a> | <a href="#español">Español</a></p>
</div>

<p align="center">
  <img src="./docs/screenshots/autofix_1.png" alt="AutoFix - Workshop Management" width="85%" />
</p>

---

<a name="english"></a>

## English

Web application for **AutoFix**, an auto repair workshop management panel built with React 19, TypeScript, TailwindCSS v4, and Zustand.

**Live Demo:** [autofix.thepuchadesproject.com](https://autofix.thepuchadesproject.com)

### What the project does

This repository contains a front-end application to manage vehicle intake and repair orders in a workshop. You can register vehicles with owner contact details, entry date, and issue description, validate form fields in real time, edit or remove existing records, receive toast notifications for every action, and keep all data saved in the browser with `localStorage`.

### Tech Stack

* **Framework & Library:** React 19, Vite
* **Language:** TypeScript
* **State Management:** Zustand (with `devtools` and `persist` middleware)
* **Forms & Validation:** React Hook Form
* **Styling:** TailwindCSS v4 (`@tailwindcss/vite`), `tailwind-scrollbar`
* **Notifications & Utilities:** React-Toastify, `uuid`
* **Linting:** Oxlint

### Roadmap

- [x] Initial project setup with Vite, React 19, TypeScript, and TailwindCSS v4
- [x] Responsive two-column layout and UI components
- [x] Vehicle registration form with React Hook Form validation and reusable error alerts
- [x] Typed Zustand store with `uuid` generation, Redux DevTools, and `localStorage` persistence
- [x] Vehicle list with custom scrollbar and detailed repair order cards
- [x] Edit mode synchronization between the store (`activeId`) and form fields
- [x] Record deletion and visual toast notifications with React-Toastify

### Local Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/ThePuchadesProject/autofix-zustand.git
   cd autofix-zustand
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```
   The application will run locally at `http://localhost:5173`.

---

<a name="español"></a>

## Español

Aplicación web para **AutoFix**, un panel de gestión y seguimiento para talleres mecánicos construido con React 19, TypeScript, TailwindCSS v4 y Zustand.

**Demo en vivo:** [autofix.thepuchadesproject.com](https://autofix.thepuchadesproject.com)

### Qué hace el proyecto

Este repositorio contiene una aplicación frontend para gestionar la recepción de vehículos y las órdenes de reparación de un taller. Permite registrar vehículos con los datos del propietario, fecha de entrada y descripción de la avería, validar los campos del formulario en tiempo real, editar o eliminar registros existentes, mostrar notificaciones visuales en cada acción y conservar todos los datos en el navegador mediante `localStorage`.

### Tech Stack

* **Framework y Librería:** React 19, Vite
* **Lenguaje:** TypeScript
* **Gestión de Estado:** Zustand (con middlewares `devtools` y `persist`)
* **Formularios y Validación:** React Hook Form
* **Estilos:** TailwindCSS v4 (`@tailwindcss/vite`), `tailwind-scrollbar`
* **Notificaciones y Utilidades:** React-Toastify, `uuid`
* **Linting:** Oxlint

### Roadmap

- [x] Configuración inicial del proyecto con Vite, React 19, TypeScript y TailwindCSS v4
- [x] Maquetación responsive en dos columnas y componentes de interfaz
- [x] Formulario de registro con validación mediante React Hook Form y componente de error reutilizable
- [x] Store tipado con Zustand, generación de IDs con `uuid`, Redux DevTools y persistencia en `localStorage`
- [x] Listado de vehículos con scroll personalizado y tarjetas detalladas de órdenes de reparación
- [x] Sincronización del modo edición entre el store (`activeId`) y los campos del formulario
- [x] Eliminación de registros y notificaciones visuales con React-Toastify

### Instalación local

1. Clona este repositorio:
   ```bash
   git clone https://github.com/ThePuchadesProject/autofix-zustand.git
   cd autofix-zustand
   ```

2. Instala las dependencias:
   ```bash
   npm install
   ```

3. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
   La aplicación estará disponible localmente en `http://localhost:5173`.

---

## Author / Autor

* **The Puchades Project** - [thepuchadesproject.com](https://thepuchadesproject.com)
