realizar unprograma para calcular el volumende un cilindro de radio "r" y altura "h"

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
A2@{shape: "rect", label: "PI = 3.1416"}
A3@{shape: "curv-trap", label: "Ingresa el radio del cilindro"}
A4@{shape: "sl-rect", label: "r"}
A5@{shape: "curv-trap", label: "Ingresa la altura del cilindro"}
A6@{shape: "sl-rect", label: "h"}
A7@{shape: "rect", label: "volumen = (PI*r^2*h)"}
A8@{shape: "curv-trap", label: "El volumen es:"}
A9@{shape: "curv-trap", label: "volumen" }
A10@{shape: "stadium",label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6-->A7-->A8-->A9-->A10
```
