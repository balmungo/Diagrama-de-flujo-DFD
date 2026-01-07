> Estructura de control repetitiva automatica,
> es usado cuando se conoce la cantidad de repeticiones

```mermaid
---
title: Ciclo repetitivo "For"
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
A2@{shape: "hex", label: "i = valor ; condición ; incremento"}
A3@{shape: "rect", label: "instrucción"}
A4@{shape: "circle", label: "i"}
A5@{shape: "text", label: " "}
A1-->A2-->A3-->A4-->A5
A4-->A2
```

realizar un algoritmo que muestre la tabla de multiplicar para solo un numero del 1 al 9.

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
A2@{shape: "curv-trap", label: "ingresa un numero del 1 al 9"}
A3@{shape: "sl-rect", label: "n"}
A4@{shape: "hex", label: "i = 1; i <= 10; i++"}
A5@{shape: "rect", label: "resultado = i * n"}
A6@{shape: "curv-trap", label: "n x i = resultado"}
A7@{shape: "circle", label: "i"}
A8@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6-->A7-->A8
A7-->A4
```
