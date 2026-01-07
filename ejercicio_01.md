> Realizar un programa que muestre el doble de un numero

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
A@{shape: stadium, label: "Inicio"}
A1@{shape: curv-trap, label: "Ingrese un numero entero positivo para calcular su doble"}
B@{shape: sl-rect, label: "n"}
C@{shape: rect, label: "d = 2 * n"}
D@{shape: curv-trap, label: "d"}
E@{shape: stadium, label: "Fin"}
A -->A1 --> B --> C --> D --> E
```
