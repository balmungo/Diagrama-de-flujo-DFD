Mostrar en un mensaje si un numero tiene mas de 1 digito o solo 1 digito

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
A2@{shape: "curv-trap", label: "Ingrese un numero entero positivo"}
A3@{shape: "sl-rect", label: "n"}
A4@{shape: "diamond", label: "n>9"}
B1@{shape: "text", label: "si"}
B2@{shape: "text", label: "no"}
A5@{shape: "curv-trap", label: "El numero tiene un digito"}
A6@{shape: "curv-trap", label: "El numero tiene mas de un digito"}
A7@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4
A4-->B2-->A5-->A7
A4-->B1-->A6-->A7
```
