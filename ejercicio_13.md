Realizar un programa para calcular el sueldo de un empleado. el sueldo se calcula de la siguiente manera se ingresa como datos su total ganado y si sus años de antigüedad es mayor o igual a 5 años de le da un bono del 2% del total ganado, si la antigüedad es de 10 años o mas se le da un bono del 5% del total ganado, en otro caso no tiene bono, calcular cuanto se le paga al empleado.

```mermaid
---
config:
 theme: base
 themeVariables:
  background: '#9ac7bf'
  primaryColor: '#fff2cc'
  primaryBorderColor: '#000000'
  lineColor: '#000000'
 look: 'classic'
---
flowchart TD
A1@{shape: "stadium", label: "Inicio"}
A2@{shape: "curv-trap", label: "paso 1 de 2: ingrese los años trabajados"}
A3@{shape: "sl-rect", label: "aniosTrabajados"}
A4@{shape: "curv-trap", label: "paso 2 de 2: ingrese el salario anual"}
A5@{shape: "sl-rect", label: "totalSalario"}
A6@{shape: "diamond", label: "aniosTrabajados >= 5"}
si6@{shape: "text", label: "si"}
no6@{shape: "text", label: "no"}
A7@{shape: "diamond", label: "aniosTrabajados >= 10"}
si7@{shape: "text", label: "si"}
no7@{shape: "text", label: "no"}
A8@{shape: "rect", label: "bono = 0"}
A9@{shape: "rect", label: "bono = totalSalario * 0.05"}
A10@{shape: "rect", label: "bono = totalSalario * 0.02"}
A11@{shape: "text", label: " "}
A12@{shape: "text", label: " "}
A13@{shape: "curv-trap", label: "El bono por antigüedad es de :"}
A14@{shape: "curv-trap", label: "bono"}
A15@{shape: "rect", label: "totalAPagar = totalSalario + bono"}
A16@{shape: "curv-trap", label: "El total a pagar es de "}
A17@{shape: "curv-trap", label: "totalAPagar"}
A18@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6
A6-->si6-->A7
A6-->no6-->A8-->A12
A7-->si7-->A9-->A11
A7-->no7-->A10-->A11
A11-->A12
A12-->A13-->A14-->A15-->A16-->A17-->A18

```
