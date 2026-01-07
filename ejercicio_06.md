Realizar un programa en el que se ingresan dos numeros y luego el programa debe indicar cual es el mayor y cual es el menor.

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
A2@{shape: "curv-trap", label: "Ingrese un numero"}
A3@{shape: "sl-rect", label: "a"}
A4@{shape: "curv-trap", label: "Ingrese otro numero diferente del anterior"}
A5@{shape: "sl-rect", label: "b"}
A6@{shape: "rect", label: "x = a+b/2"}
A7@{shape: "rect", label: "y = |a-b|/2"}
A8@{shape: "rect", label: "mayor = x+y"}
A9@{shape: "rect", label: "menor = x-y"}
A10@{shape: "curv-trap", label: "El mayor es :"}
A11@{shape: "curv-trap", label: "mayor"}
A12@{shape: "curv-trap", label: "El menor es :"}
A13@{shape: "curv-trap", label: "menor"}
A14@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6-->A7-->A8-->A9-->A10-->A11-->A12-->A13-->A14
```
