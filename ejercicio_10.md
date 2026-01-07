Realizar un programa donde se ingresan tres números y con un mensaje muestre cual es el mayor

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
A2@{shape: "curv-trap", label: "Paso 1 de 3, ingrese un numero"}
A3@{shape: "sl-rect", label: "a"}
A4@{shape: "curv-trap", label: "Paso 2 de 3, ingrese un numero"}
A5@{shape: "sl-rect", label: "b"}
A6@{shape: "curv-trap", label: "Paso 3 de 3, ingrese un numero"}
A7@{shape: "sl-rect", label: "c"}
A8@{shape: "diamond", label: "a>b"}
si8@{shape: "text", label: "si"}
no8@{shape: "text", label: "no"}
A9@{shape: "rect", label: "auxiliar = a"}
A10@{shape: "rect", label: "auxiliar = b"}
A11@{shape: "diamond", label: "auxiliar > c"}
si11@{shape: "text", label: "si"}
no11@{shape: "text", label: "no"}
A12@{shape: "diamond", label: "auxiliar > c"}
si12@{shape: "text", label: "si"}
no12@{shape: "text", label: "no"}
A13@{shape: "rect", label: "mayor = auxiliar"}
A14@{shape: "rect", label: "mayor = c"}
A15@{shape: "rect", label: "mayor = auxiliar"}
A16@{shape: "rect", label: "mayor = c"}
A17@{shape: "text", label: " "}
A18@{shape: "text", label: " "}
A19@{shape: "curv-trap", label: "El numero mayor es "}
A20@{shape: "curv-trap", label: "mayor"}
A21@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6-->A7-->A8
A8-->si8-->A9-->A11
A8-->no8-->A10-->A12
A11-->si11-->A13-->A17
A11-->no11-->A14-->A17
A12-->si12-->A15-->A18
A12-->no12-->A16-->A18
A17-->A19
A18-->A19
A19-->A20-->A21
```
