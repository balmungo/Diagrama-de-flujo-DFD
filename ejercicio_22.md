Realizar un algoritmo en el que se ingresan 5 números y se indica cual es el mayor de todos.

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
A2@{shape: "rect", label: "mayor = 0"}
A3@{shape: "hex", label: "i = 1; i <= 5; i++"}
A4@{shape: "curv-trap", label: "paso i de 5: ingresa un número"}
A5@{shape: "sl-rect", label: "n"}
A6@{shape: "diamond", label: "n > mayor"}
A7@{shape: "rect", label: "mayor = n"}
A8@{shape: "circle", label: "i"}
A9@{shape: "curv-trap", label: "El mayor de todos es:"}
A10@{shape: "curv-trap", label: "mayor"}
A11@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6
A6--SI-->A7-->A8
A6--NO-->A8
A8-->A9-->A10-->A11
A8-->A3
```
