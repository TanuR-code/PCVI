# 🛒 PCVI — Sistema de Compra-Venta y Gestión de Inventario

![Python](https://img.shields.io/badge/Python-3.14+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Architecture](https://img.shields.io/badge/Arquitectura-MVC%20%2B%20Repository-2ea44f?style=for-the-badge)
![Status](https://img.shields.io/badge/Estado-Completado-success?style=for-the-badge)

Sistema de escritorio desarrollado en **Python** para la administración integral de una tienda de **abarrotes**. Permite gestionar el catálogo de productos, controlar existencias en tiempo real y registrar operaciones de compra-venta de forma rápida y organizada.

> 📅 **Tiempo de desarrollo:** 2 meses (diseño de base de datos, arquitectura de software, lógica de negocio e interfaz de usuario).

---

## ✨ Características Principales

* **📦 Gestión de Inventario:** Alta, baja, modificación y consulta de productos de abarrotes con control de precios unitarios y existencias.
* **🧾 Registro de Órdenes y Ventas:** Creación de órdenes de venta con cálculo automático de totales y desglose de detalle por producto.
* **📊 Reportes y Consultas Filtradas:** Listado de órdenes con cálculo de ventas totales y filtrado por monto mínimo de venta.
* **🔐 Seguridad de Credenciales:** Configuración de conexión a base de datos aislada mediante variables de entorno (`.env`).

---

## 🏗️ Arquitectura del Proyecto

El sistema sigue una arquitectura limpia basada en el patrón **MVC (Modelo-Vista-Controlador)** desacoplado mediante el **Patrón Repositorio** para el acceso a datos:

```text
PCVI/
├── controller/
│   └── producto_controlador.py   # Lógica de flujo entre la vista y los repositorios
├── model/
│   ├── orden.py                  # Entidades de Orden y OrdenVenta
│   └── producto.py               # Entidad de Producto
├── repository/
│   ├── conexion.py               # Gestión de conexión a la base de datos
│   ├── orden_repositorio.py      # Consultas SQL y persistencia de órdenes
│   └── producto_repositorio.py   # Consultas SQL y persistencia de productos
├── view/
│   ├── orden_vista.py            # Interfaz de gestión de órdenes y ventas
│   └── producto_vista.py         # Interfaz de gestión de inventario
├── .env                          # Variables de entorno (no incluido en el repo)
├── main.py                       # Punto de entrada de la aplicación
└── README.md
