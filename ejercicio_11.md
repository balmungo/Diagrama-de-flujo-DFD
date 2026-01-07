Realiza un programa que mande un mensaje al ingresar una nota, la nota ingresada por teclado esta en la categotia de malo, regular, bueno y muy bueno, sabiendo que si la nota es menor a 25 es malo si es mayor a 25 y menor o igual a 50 es regular si es mayor a 50 y menor o igual a 75 es bueno en otro caso es muy bueno.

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
A2@{shape: "curv-trap", label: "Ingresa una calificacion entre 0 y 100"}
A3@{shape: "sl-rect", label: "nota"}
A4@{shape: "diamond", label: "nota <=50"}
si4@{shape: "text", label: "si"}
no4@{shape: "text", label: "no"}
A5@{shape: "diamond", label: "nota <=25"}
si5@{shape: "text", label: "si"}
no5@{shape: "text", label: "no"}
A6@{shape: "diamond", label: "nota <=75"}
si6@{shape: "text", label: "si"}
no6@{shape: "text", label: "no"}
A7@{shape: "curv-trap", label: "malo"}
A8@{shape: "curv-trap", label: "regular"}
A9@{shape: "curv-trap", label: "bueno"}
A10@{shape: "curv-trap", label: "muy bueno"}
A11@{shape: "text", label: " "}
A12@{shape: "text", label: " "}
A13@{shape: "stadium", label: "Fin"}

A1-->A2-->A3-->A4
A4-->si4-->A5
A4-->no4-->A6
A5-->si5-->A7-->A11
A5-->no5-->A8-->A11
A6-->si6-->A9-->A12
A6-->no6-->A10-->A12
A11-->A13
A12-->A13
```
