Se organiza una fiesta y para el cóbro de entradas se tiene la siguiente propuesta, el costo de las entradas por persona es de, 30 créditos para hombres y 25 créditos para mujeres si vienen solos, si es un grupo de hombres de mas de tres personas cada uno pagará 3 créditos menos, si en cambio es un grupo de mujeres pagará 5 créditos menos, en caso de ser un grupo mixto cada uno pagará 20 créditos. la entrada para parejas hombre y mujer es de 50 créditos, crear un algotitmo para calcular los créditos a cobrar conociendo la cantidad de hombres y de mujeres de cada grupo.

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
A2@{shape: "curv-trap", label: "paso 1 de 2: ingrese la cantidad de hombres."}
A3@{shape: "sl-rect", label: "hombres"}
A4@{shape: "curv-trap", label: "paso 2 de 2: ingrese la cantidad de mujeres."}
A5@{shape: "sl-rect", label: "mujeres"}
A6@{shape: "rect", label: "totalGrupo = hombres + mujeres"}
A7@{shape: "diamond", label: "hombres == 0"}
si7@{shape: "text", label: "si"}
no7@{shape: "text", label: "no"}
A8@{shape: "diamond", label: "mujeres == 0"}
si8@{shape: "text", label: "si"}
no8@{shape: "text", label: "no"}
A9@{shape: "diamond", label: "totalGrupo > 3"}
si9@{shape: "text", label: "si"}
no9@{shape: "text", label: "no"}
A10@{shape: "diamond", label: "totalGrupo == 2"}
si10@{shape: "text", label: "si"}
no10@{shape: "text", label: "no"}
B1@{shape: "circle", label: "A"}
B2@{shape: "circle", label: "A"}
A11@{shape: "diamond", label: "totalGrupo > 3"}
si11@{shape: "text", label: "si"}
no11@{shape: "text", label: "no"}
A13@{shape: "rect", label: "totalAPagar = 50"}
A14@{shape: "rect", label: "totalAPagar = totalGrupo * 30"}
A15@{shape: "rect", label: "totalAPagar = totalGrupo * 27"}
A16@{shape: "rect", label: "totalAPagar = totalGrupo * 25"}
A17@{shape: "rect", label: "totalAPagar = totalGrupo * 20"}
A18@{shape: "text", label: " "}
A19@{shape: "text", label: " "}
A20@{shape: "text", label: " "}
A21@{shape: "text", label: " "}
A22@{shape: "curv-trap", label: "la cantidad a cobrar es de:"}
A23@{shape: "curv-trap", label: "totalAPagar"}
A24@{shape: "stadium", label: "Fin"}
A1-->A2-->A3-->A4-->A5-->A6-->A7
B1-->A17
A7-->si7-->A9
A7-->no7-->A8
A8-->si8-->A11
A8-->no8-->A10
A10-->si10-->A13-->A21
A10-->no10-->B2
A11-->si11-->A15-->A19
A11-->no11-->A14-->A19
A9-->si9-->A17-->A20
A9-->no9-->A16-->A20
A19-->A21-->A22
A20-->A22-->A23-->A24
```
