# Store-Core

**Proyecto backend para llevar el registro contable y administrativo de una tienda.**  
Desarrollado con **Node.js**, **Express**, y **MySQL**, este proyecto permite registrar movimientos de dinero y gestionar entidades como productos, clientes, proveedores y empleados.  

---

## Acerca del proyecto

Este proyecto nació como una colaboración entre:
- **Uriel Araujo** - [UrielAraujoGit](https://github.com/UrielAraujoGit)
- **Nora Villanueva** - [VillanuevaNoraB](https://github.com/VillanuevaNoraB)  
- **Elías Suárez** - [SuspiciousSchrodinger](https://github.com/SuspiciousSchrodinger)  
- **Agustín Marrero** - [amarrero86mr](https://github.com/amarrero86mr)

---
## Arquitectura

### Modelo de datos

El sistema maneja las siguientes entidades principales:

- **Products (productos)**
- **Clients (clientes)**
- **Suppliers (proveedores)**
- **Employees (empleados)**
- **Transactions (movimientos de dinero)**


Cada entidad puede registrar operaciones positivas o negativas que impactan el balance general.  
Las transacciones se registran en la tabla `transactions`, que referencia las demás entidades según su tipo de operación.

---
