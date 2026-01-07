```mermaid
---
title: "While"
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
A1@{shape: "text", label: " "}
A2@{shape: "diamond", label: "condición"}
si2@{shape: "text", label: "si"}
no2@{shape: "text", label: "no"}
A3@{shape: "rect", label: "instrucción"}
A4@{shape: "text", label: " "}
A1-->A2
A2-->si2-->A3-->A1
A2-->no2-->A4

```

Realizar un algoritmo que muestre la siguiente secuencia de numeros [1,4,9,16,25,...] mientras la suma de sus terminos sea menor a "n".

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
A2@{shape: "curv-trap", label: "Ingrese un número como limite de la sumatoria"}
A3@{shape: "sl-rect", label: "n"}
A4@{shape: "rect", label: "termino = 1"}
A5@{shape: "rect", label: "suma = 0"}
A6@{shape: "text", label: " "}
A7@{shape: "diamond", label: "suma < n"}
si7@{shape: "text", label: "si"}
no7@{shape: "text", label: "no"}
A8@{shape: "rect", label: "resultado = termino * termino"}
A9@{shape: "curv-trap", label: "termino"}
A10@{shape: "rect", label: "suma = suma + resultado"}
A11@{shape: "rect", label: "termino ++"}
A12@{shape: "curv-trap", label: "secuencia terminada, la sumatoria es:"}
A13@{shape: "curv-trap", label: "suma"}
A14@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6-->A7
A7-->si7-->A8-->A9-->A10-->A11-->A6
A7-->no7-->A12-->A13-->A14
```
