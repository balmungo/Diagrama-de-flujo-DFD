Realizar un algoritmo que muestre la suma de los digitos de un número

```mermaid
---
config:
 theme: base
 themeVariables:
  background: '#9ac7bf'
  primaryColor: '#fff2cc'
  primaryBorderColor: '#000000'
  lineColor: '#000000ff'
 look: 'classic'
---
flowchart TD
A1@{shape: "stadium", label: "Inicio"}
A2@{shape: "curv-trap", label: "Ingresa un numero mayor a 100"}
A3@{shape: "sl-rect", label: "n"}
A4@{shape: "rect", label: "contador = 0"}
A5@{shape: "rect", label: "suma = 0"}
A6@{shape: "text", label: " "}
A7@{shape: "diamond", label: "n != 0"}
A8@{shape: "rect", label: "resultado = n % 10"}
A9@{shape: "rect", label: "n = ( n - resultado )/10"}
A10@{shape: "rect", label: "suma = suma + resultado"}
A11@{shape: "rect", label: "contador ++"}
A12@{shape: "curv-trap", label: "cantidad de digitos"}
A13@{shape: "curv-trap", label: "contador"}
A14@{shape: "curv-trap", label: "la suma de sus digitos es:"}
A15@{shape: "curv-trap", label: "suma"}
A16@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6-->A7
A7--SI-->A8-->A9-->A10-->A11-->A6
A7--NO-->A12-->A13-->A14-->A15-->A16
```
