Realizar un programa para calcular el area de la siguiente figura geometrica
![figura](resources/img/figura_01.svg)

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
A2@{shape: "curv-trap", label: "Ingresa el valor de :a"}
A3@{shape: "sl-rect", label: "a"}
A4@{shape: "curv-trap", label: "Ingresa el valor de :b"}
A5@{shape: "sl-rect", label: "b"}
A6@{shape: "curv-trap", label: "Ingresa el valor de :c"}
A7@{shape: "sl-rect", label: "c"}
A8@{shape: "rect", label: "area = ((b*c)/2)+(b*a)"}
A9@{shape: "curv-trap", label: "El area de la figura es:"}
A10@{shape: "curv-trap", label: "area"}
A11@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6-->A7-->A8-->A9-->A10-->A11
```
