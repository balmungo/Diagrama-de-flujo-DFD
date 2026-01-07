Realizar un programa en el que se lanzan dos dados y si la suma es igual a 7 que se muestre un mensaje de ganador, en otro caso que muestre un mensaje de perdedor.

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
A2@{shape: "rect", label: "generar un número aleatorio del 1 al 7"}
A3@{shape: "rect", label: "dadoA = aleatorio"}
A4@{shape: "rect", label: "dadoB = aleatorio"}
A5@{shape: "diamond", label: "datoA + dadoB == 7"}
si@{shape: "text", label: "si"}
no@{shape: "text", label: "no"}
A6@{shape: "curv-trap", label: "Ganaste"}
A7@{shape: "curv-trap", label: "Perdiste"}
A8@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5
A5-->si-->A6-->A8
A5-->no-->A7-->A8

```
