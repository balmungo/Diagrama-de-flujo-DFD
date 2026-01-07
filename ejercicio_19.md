Se tiene la siguiente serie [0,1,3,6,10,15,21,25,26] realizar un algoritmo que muestre los primeros "n" terminos de esta serie.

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
A2@{shape: "curv-trap", label: "Indique la cantidad de terminos a mostrar:"}
A3@{shape: "sl-rect", label: "n"}
A4@{shape: "rect", label: "termino = 0"}
A5@{shape: "hex", label: "i = 1; i <= n; i++"}
A6@{shape: "curv-trap", label: "termino"}
A7@{shape: "rect", label: "termino = termino + i"}
A8@{shape: "circle", label: "i"}
A9@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6-->A7-->A8-->A9
A8-->A5
```
