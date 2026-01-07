Realizar un algoritmo que indique cuantos digitos tiene un número.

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
A2@{shape: "curv-trap", label: "¿Cuantos digitos tiene este numero?"}
A3@{shape: "sl-rect", label: "n"}
A4@{shape: "rect", label: "contador = 0"}
A5@{shape: "text", label: " "}
A6@{shape: "diamond", label: "n != 0"}
A7@{shape: "rect", label: "resultado = n % 10"}
A8@{shape: "rect", label: "n = (n - resultado)/10"}
A9@{shape: "rect", label: "contador ++"}
A10@{shape: "curv-trap", label: "digitos:"}
A11@{shape: "curv-trap", label: "contador"}
A12@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6
A6--SI-->A7-->A8-->A9-->A5
A6--NO-->A10-->A11-->A12

```
