> Estructura de control repetitiva condicional,
> es usado para repetir un o mas instrucciones "hasta" ó "mientras" se cumpla o no una condición.

> Cuenta con dos estructuras donde en uno la instrucción es realizada almenos una vez y en la otra no, siendo que estas se corresponden a los terminos "do while" y "while"

```mermaid
---
title: "Do While"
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
A2@{shape: "rect", label: "instrucción"}
A3@{shape: "diamond", label: "condición"}
si3@{shape: "text", label: "si"}
no3@{shape: "text", label: "no"}
A4@{shape: "text", label: " "}
A1-->A2-->A3
A3-->si3-->A4
A3-->no3-->A1
```

Realizar un algoritmo en el que se ingresan números, se calculan la suma hasta que se ingresa un 0.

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
A2@{shape: "rect", label: "suma = 0"}
A3@{shape: "rect", label: "contador = 0"}
A4@{shape: "text", label: " "}
A5@{shape: "curv-trap", label: "Ingrese un número entero positivo"}
A6@{shape: "sl-rect", label: "n"}
A7@{shape: "rect", label: "suma = suma + n"}
A8@{shape: "rect", label: "contador ++"}
A9@{shape: "diamond", label: "n == 0"}
si9@{shape: "text", label: "si"}
no9@{shape: "text", label: "no"}
A10@{shape: "curv-trap", label: "la suma es: suma"}
A11@{shape: "curv-trap", label: "repeticiones = contador"}
A12@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6-->A7-->A8-->A9
A9-->no9-->A4
A9-->si9-->A10-->A11-->A12
```
