# Diseño de Base de Datos - ARGBroker Demo

**Instituto Superior Politécnico Córdoba**

## Propósito del Proyecto

Trabajar de forma organizada con el equipo para cumplir con los objetivos establecidos de forma eficiente y aplicando los conocimientos adquiridos durante nuestra participación en las instancias brindadas.

## Participantes

- **Cocconi Fabricio Andrés**
- **Delosanto Adriel**
- **Gibaut Carrizo Fabricio Agustín**
- **Carrizo Amparo**
- **Gonzalez Lara Daniel Esteban**
- **Gutierrez Francisco**
- **Bustos Leonardo Martín**

## Base de Datos

### 1. Identificación de Entidades Principales

- **Cliente**
- **Cuenta**
- **Transacción**
- **Producto**
- **Empleado**

### 2. Definición de Atributos

#### Cliente
- ID_Cliente (PK)
- Nombre
- Apellido
- Dirección
- Teléfono
- Email

#### Cuenta
- ID_Cuenta (PK)
- Tipo
- Saldo
- Fecha_Creación
- ID_Cliente (FK)

#### Transacción
- ID_Transacción (PK)
- Fecha
- Monto
- Tipo
- ID_Cuenta_Origen (FK)
- ID_Cuenta_Destino (FK)

#### Producto
- ID_Producto (PK)
- Nombre
- Descripción
- Precio
- Stock

#### Empleado
- ID_Empleado (PK)
- Nombre
- Apellido
- Cargo
- Salario
- ID_Producto (FK)

### 3. Relaciones entre Entidades

- Un Cliente puede tener múltiples Cuentas (1 a N).
- Una Cuenta puede tener múltiples Transacciones (1 a N).
- Una Transacción puede involucrar múltiples Cuentas (N a N).
- Un Producto puede estar gestionado por múltiples Empleados (1 a N).

### 4. Normalización a 3FN

- **Cliente**: Ya en 3FN, no hay redundancias ni dependencias funcionales.
- **Cuenta**: Ya en 3FN, no hay redundancias ni dependencias funcionales.
- **Transacción**: Ya en 3FN, no hay redundancias ni dependencias funcionales.
- **Producto**: Ya en 3FN, no hay redundancias ni dependencias funcionales.
- **Empleado**: Ya en 3FN, no hay redundancias ni dependencias funcionales.

### 5. Modelo Relacional

![Diagrama Relacional](ruta/a/tu/diagrama.png)

#### Tablas

**Cliente**
- `ID_Cliente` (PK)
- `Nombre`
- `Apellido`
- `Dirección`
- `Teléfono`
- `Email`

**Cuenta**
- `ID_Cuenta` (PK)
- `Tipo`
- `Saldo`
- `Fecha_Creación`
- `ID_Cliente` (FK)

**Transacción**
- `ID_Transacción` (PK)
- `Fecha`
- `Monto`
- `Tipo`
- `ID_Cuenta_Origen` (FK)
- `ID_Cuenta_Destino` (FK)

**Producto**
- `ID_Producto` (PK)
- `Nombre`
- `Descripción`
- `Precio`
- `Stock`

**Empleado**
- `ID_Empleado` (PK)
- `Nombre`
- `Apellido`
- `Cargo`
- `Salario`
- `ID_Producto` (FK)

### 6. Documentación del Diseño de la Base de Datos

#### Descripción de Tablas

**Cliente**

- **Descripción**: Contiene información personal de los clientes.
- **Aclaraciones**: Se asume que cada cliente tiene una única dirección y un único teléfono.

**Cuenta**

- **Descripción**: Contiene información sobre las cuentas bancarias de los clientes.
- **Aclaraciones**: Cada cuenta está asociada a un único cliente, pero un cliente puede tener múltiples cuentas.

**Transacción**

- **Descripción**: Registra todas las transacciones realizadas entre cuentas.
- **Aclaraciones**: Se asume que una transacción puede involucrar una cuenta de origen y una cuenta de destino, permitiendo transferencias entre cuentas.

**Producto**

- **Descripción**: Contiene información sobre los productos gestionados por la empresa.
- **Aclaraciones**: Se asume que un producto puede estar gestionado por múltiples empleados.

**Empleado**

- **Descripción**: Contiene información sobre los empleados y los productos que gestionan.
- **Aclaraciones**: Cada empleado puede gestionar múltiples productos, pero un producto es gestionado por un único empleado.

---

Instituto Superior Politécnico Córdoba - 2024
