Realizar un algoritmo en el que se ingresa un numero del 1 al 7 y se muestra el dia de la semana al que corresponde el numero.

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
A2@{shape: "curv-trap", label: "Ingrese un numero del 1 al 7"}
A3@{shape: "sl-rect", label: "n"}
A4@{shape: "tri", label: "n=1,n=2,n=3,n=4,n=5,n=6,n=7,default"}
A5@{shape: "curv-trap", label: "Lunes"}
A6@{shape: "curv-trap", label: "Martes"}
A7@{shape: "curv-trap", label: "Miercoles"}
A8@{shape: "curv-trap", label: "Jueves"}
A9@{shape: "curv-trap", label: "Viernes"}
A10@{shape: "curv-trap", label: "Sabado"}
A11@{shape: "curv-trap", label: "Domingo"}
A12@{shape: "curv-trap", label: "Numero no valido"}
A13@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4
A4-->A5-->A13
A4-->A6-->A13
A4-->A7-->A13
A4-->A8-->A13
A4-->A9-->A13
A4-->A10-->A13
A4-->A11-->A13
A4-->A12-->A13

```
