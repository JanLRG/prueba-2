# Documento de pruebas

**Proyecto:** Sistema bancario de escritorio
**Fecha de ejecución:** ____ / ____ / ________
**Versión de Python:** ________  **Sistema operativo:** ________

> Parte de una base vacía (elimina `banco.db` antes de empezar). Llena la columna *Obtenido* con lo que veas y agrega la captura indicada.

## Pruebas mínimas del examen (ejecutar en orden)

| # | Caso | Pasos | Resultado esperado | Obtenido | ¿Pasa? | Evidencia |
|---|---|---|---|---|---|---|
| 1 | Abrir cuenta | Titular `Juan Pérez` → Crear cuenta | Cuenta `0001` creada, saldo $0.00, historial vacío | | ☐ | captura_01 |
| 2 | Depósito válido | Importe `1000.00` → Depositar | Saldo $1,000.00; 1 movimiento "Depósito" | | ☐ | captura_02 |
| 3 | Retiro válido | Importe `350.00` → Retirar | Saldo $650.00; 2 movimientos | | ☐ | captura_03 |
| 4 | Retiro mayor al saldo | Importe `700.00` → Retirar | Error "Fondos insuficientes. Saldo disponible: $650.00"; saldo $650.00; sigue con 2 movimientos | | ☐ | captura_04 |
| 5 | Depósito inválido | Importe `abc` → Depositar | Error "Ingresa un número válido (ej. 100.50)."; saldo $650.00; sigue con 2 movimientos | | ☐ | captura_05 |
| 6 | Persistencia | Cerrar la app, abrirla, buscar `0001` | Saldo $650.00 y 2 movimientos | | ☐ | captura_06 |
| 7 | Retiro exacto | Importe `650.00` → Retirar | Saldo $0.00; 3 movimientos | | ☐ | captura_07 |

## Pruebas adicionales (validaciones)

| # | Caso | Entrada | Resultado esperado | Obtenido | ¿Pasa? |
|---|---|---|---|---|---|
| 8 | Titular vacío | (vacío) | "El nombre del titular no puede estar vacío." | | ☐ |
| 9 | Titular incompleto | `Juan` | "Escribe el nombre completo del titular (nombre y apellido, solo letras)." | | ☐ |
| 10 | Cuenta inexistente | `9999` | "La cuenta '9999' no existe." | | ☐ |
| 11 | Importe vacío | (vacío) | "Ingresa un importe." | | ☐ |
| 12 | Importe cero | `0` | "El importe debe ser mayor a cero." | | ☐ |
| 13 | Importe negativo | `-50` | "El importe debe ser mayor a cero." | | ☐ |
| 14 | Más de 2 decimales | `10.505` | "El importe no puede tener más de 2 decimales." | | ☐ |
| 15 | Importe sobre el máximo | `1000000000` | "El importe no puede exceder $999,999,999.99." | | ☐ |
| 16 | Operar sin cuenta cargada | Depositar sin buscar cuenta | "Primero busca o abre una cuenta." | | ☐ |
| 17 | Formato con `$` y comas | `$1,000.00` | Se acepta como 1000.00 | | ☐ |

## Conclusión

Pruebas aprobadas: ____ / 17

Observaciones: ______________________________________________
