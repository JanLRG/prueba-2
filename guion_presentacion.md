# Guion de presentación (≈ 5 minutos)

## 1. Introducción (20 s)
"Es un sistema bancario de escritorio en Python con Tkinter y SQLite. Permite abrir cuentas, depositar, retirar y ver el historial, todo con datos ficticios."

## 2. Arquitectura: tres clases (1 min)

- **`BancoGUI`**: solo interfaz. Lee lo que escribe el usuario, llama al servicio y muestra el resultado o el error. No tiene reglas bancarias.
- **`BancoService`**: las reglas. Valida el titular y el importe (positivo, máximo 2 decimales), busca la cuenta y decide qué operación ejecutar.
- **`DatabaseManager`**: el acceso a datos. Consultas parametrizadas y transacciones sobre SQLite.

"Cada capa solo habla con la de abajo: GUI → Service → Database."

## 3. Demostración en vivo (2.5 min)

1. Abrir cuenta `Juan Pérez` → saldo $0.00.
2. Depositar $1,000.00 y retirar $350.00 → $650.00.
3. Intentar retirar $700.00 → "Fondos insuficientes"; saldo e historial intactos.
4. Intentar depositar `abc` → error; nada cambia.
5. Cerrar y abrir la app, buscar la cuenta → $650.00 y los movimientos siguen.
6. Retirar $650.00 → saldo $0.00.

## 4. Cómo colaboran las clases: ejemplo de un depósito (1 min)

1. El usuario pulsa **Depositar** → `BancoGUI.ejecutar_deposito()`.
2. La GUI llama a `BancoService.depositar(cuenta, texto)`.
3. El servicio normaliza el número y busca la cuenta (`db.obtener_cuenta`), y valida el importe con `validar_importe` (convierte a `Decimal`).
4. Llama a `DatabaseManager.aplicar_movimiento(...)`.
5. Dentro de **una sola transacción** se hace `UPDATE` del saldo e `INSERT` del movimiento; si algo falla, se hace `rollback`.
6. El nuevo saldo regresa por las capas y la GUI refresca saldo e historial.

## 5. Detalles técnicos para destacar (45 s)

- **Atomicidad:** el retiro usa `UPDATE ... WHERE saldo + delta >= 0`. Si no alcanza, no se modifica nada ni se registra movimiento.
- **Centavos enteros + `Decimal`:** evita errores de punto flotante.
- **Consultas parametrizadas (`?`):** previenen inyección SQL.
- **Restricciones en la base** (`CHECK`, llave foránea) como segunda barrera.

## 6. Cierre (15 s)
"Cumple apertura, depósitos y retiros, persistencia transaccional, interfaz y separación por clases. Gracias."

## Posibles preguntas

- *¿Por qué centavos?* Para no depender de `float`.
- *¿Dónde se valida el importe?* En `BancoService.validar_importe`, no en la GUI.
- *¿Qué pasa si falla a mitad de la operación?* El gestor de contexto `conexion()` hace `rollback`.
- *¿Cómo se genera el número de cuenta?* Máximo actual + 1, con formato de 4 dígitos.
