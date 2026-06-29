# ALU Simple de 2 bits

Módulo combinacional que realiza cuatro operaciones (AND, OR, XOR, SUMA)
sobre dos operandos de 2 bits, seleccionadas mediante 2 bits de control (S1, S0).

## Entradas
- A1, A0: operando A de 2 bits
- B1, B0: operando B de 2 bits
- S1, S0: selector de operación

## Operaciones
| S1 | S0 | Operación |
|----|----|-----------| 
| 0  | 0  | AND       |
| 0  | 1  | OR        |
| 1  | 0  | XOR       |
| 1  | 1  | SUMA      |

## Salidas
- R1, R0: resultado de 2 bits
- Carry: acarreo de la suma

## Simulación
Circuito implementado en Tinkercad con Arduino Uno.
https://www.tinkercad.com/things/e1o27sNeriR-alu-2bits-lucas?sharecode=wp8QycxcEmKogwySundHjo11Ug9iwaRQY4F1fDDqb5E

## Herramienta
Tinkercad Circuits
