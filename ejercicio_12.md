Realizar un programa en el que se ingresa un numero con exactamente tres digitos mayor a 100 y menor a 1000, luego el programa muestra por separado cada uno de sus digitos como unidad, decena y centena.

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
A2@{shape: "curv-trap", label: "Ingrese un numero mayor a 100 y menor a 1000"}
A3@{shape: "sl-rect", label: "n"}
A4@{shape: "diamond", label: "(n>100) && (n<1000)"}
si4@{shape: "text", label: "si"}
no4@{shape: "text", label: "no"}
A5@{shape: "curv-trap", label: "numero no valido"}
A6@{shape: "rect", label: "U = n % 10"}
A7@{shape: "rect", label: "D = ((n - U)/10)%10"}
A8@{shape: "rect", label: "C = (((n -U)/10)-D)/10"}
A9@{shape: "curv-trap", label: "Unidad = U"}
A10@{shape: "curv-trap", label: "Decena = D"}
A11@{shape: "curv-trap", label: "Centena = C"}
A12@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4
A4-->si4-->A6-->A7-->A8-->A9-->A10-->A11-->A12
A4-->no4-->A5-->A12
```
