Realizar un programa que indique cuanto se va a gastar en ropa, alimentación y entretenimiento dado un presupuesto, sabiendo que en ropa se gasta un 30% del presupuesto, en alimentación un 50% y en entretenimiento lo demas.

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
A2@{shape: "curv-trap", label: "Ingrese su presupuesto"}
A3@{shape: "sl-rect", label: "presupuesto"}
A4@{shape: "rect", label: "r = 0.30*presupuesto"}
A5@{shape: "rect", label: "a = 0.50*presupuesto"}
A6@{shape: "rect", label: "e = 0.20*presupuesto"}
A7@{shape: "curv-trap", label: "Presupuestos calculados."}
A8@{shape: "curv-trap", label: "ropa = r"}
A9@{shape: "curv-trap", label: "alimentación = a"}
A10@{shape: "curv-trap", label: "entretenimiento = e"}
A11@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6-->A7-->A8-->A9-->A10-->A11
```
