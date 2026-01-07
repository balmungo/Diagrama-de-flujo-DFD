Una tienda comercial decide realizar un descuento a sus clientes siempre y cuando el total de sus compras sea mayor o igual a 500, el descuento seria del 3%.
Realizr un programa que calcule cuanto debe pagar un cliente sabiendo el total de sus compras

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
A2@{shape: "curv-trap", label: "Ingrese el total de la compra"}
A3@{shape: "diamond", label: "totalCompra >= 500"}
si@{shape: "text", label: "si"}
no@{shape: "text", label: "no"}
A4@{shape: "rect", label: "descuento = 0"}
A5@{shape: "rect", label: "descuento = totalCompra * 0.03"}
A6@{shape: "rect", label: "totalPagar = totalCompra - descuento"}
A7@{shape: "curv-trap", label: "El total a paga es "}
A8@{shape: "curv-trap", label: "totalPagar"}
A9@{shape: "stadium", label: "Fin"}
A1-->A2-->A3
A3-->si-->A5-->A6
A3-->no-->A4-->A6
A6-->A7-->A8-->A9
```
