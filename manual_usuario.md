# Manual de usuario

La ventana **Sistema bancario** tiene cuatro zonas: *Abrir cuenta*, *Consultar cuenta*, saldo con operaciones, e *Historial de movimientos*. Abajo hay una barra de estado (verde = éxito, rojo = error).

## 1. Abrir una cuenta

1. En **Abrir cuenta**, escribe el nombre completo del titular (nombre y apellido, solo letras). Ejemplo: `Juan Pérez`.
2. Pulsa **Crear cuenta** (o Enter).
3. Aparece un aviso con el número de cuenta asignado (por ejemplo `0001`). La cuenta queda cargada con saldo **$0.00**.

Si escribes un solo nombre o caracteres no válidos, se muestra un mensaje de error y no se crea la cuenta.

## 2. Buscar una cuenta

1. En **Consultar cuenta**, escribe el número (por ejemplo `1` o `0001`).
2. Pulsa **Buscar** (o Enter).
3. Se muestran el titular, el saldo disponible y el historial.

Si el número no existe, se informa con un mensaje de error.

## 3. Depositar

1. Con una cuenta cargada, escribe el importe en **Importe (MXN)**. Ejemplo: `1000.00` o `$1,000.00`.
2. Pulsa **Depositar** (o Enter).
3. El saldo y el historial se actualizan.

## 4. Retirar

1. Escribe el importe.
2. Pulsa **Retirar**.
3. Si hay fondos, el saldo se actualiza. Si no, se muestra "Fondos insuficientes" con el saldo disponible y nada cambia.

## 5. Historial

La tabla muestra, para la cuenta cargada: fecha y hora, operación, importe y saldo resultante, en orden cronológico.

## Reglas del importe

- Mayor a cero, con máximo 2 decimales.
- Máximo $999,999,999.99.
- Se aceptan `$` y comas como separador de miles.

## Mensajes que puedes ver

| Mensaje | Causa |
|---|---|
| Escribe el nombre completo del titular… | Nombre incompleto o con caracteres no válidos |
| La cuenta 'XXXX' no existe. | Número de cuenta inexistente |
| Ingresa un número válido (ej. 100.50). | Importe con letras u otro formato |
| El importe debe ser mayor a cero. | Importe 0 o negativo |
| El importe no puede tener más de 2 decimales. | Ejemplo: `10.505` |
| Fondos insuficientes. Saldo disponible: $X | Retiro mayor al saldo |
| Primero busca o abre una cuenta. | Operación sin cuenta cargada |
