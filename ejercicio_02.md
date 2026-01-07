Realizar un programa para calcular el impuesto
del 13% del precio de cualquier producto.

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
A@{shape: "stadium", label: "Inicio"}
A1@{shape: "curv-trap", label: "Ingrese el Precio del Producto"}
A2@{shape: "sl-rect", label: "precio"}
A3@{shape: "rect" , label: "impuesto = precio * 0.13"}
A4@{shape: "curv-trap", label: "El impuesto es:"}
A5@{shape: "curv-trap", label: "impuesto"}
A6@{shape: "stadium", label: "fin"}
A --> A1 --> A2 --> A3 --> A4 --> A5 --> A6
```
