
# Fluidos y gases

 F&iacute;sica &dash; Mec&aacute;nica

---

## Agenda

- Est&aacute;tica de fluidos
  * Presi&oacute;n y densidad
  * Variaci&oacute;n de presi&oacute;n en un fluido en reposo
  * Principio de Pascal. Ley de Arqu&iacute;mides.
  * Mediciones de presi&oacute;n
  * Tensi&oacute;n superficial
- Din&aacute;mica de fluidos
  * Conceptos generales de flujo de fluidos
  * L&iacute;neas de flujo. Ecuaci&oacute;n de continuidad
  * Ecuaci&oacute;n de Bernoulli
  * Aplicaciones
  * Campos de flujo
  * Viscosidad. Turbulencia, Flujo ca&oacute;tico

---

## Fluidos vs s&oacute;lidos deformables

Semejanzas

- Hip&oacute;tesis del medio continuo
- Aplican las leyes fundamentales de la mec&aacute;nica
  * Leyes de Newton
  * Conservaci&oacute;n del momento lineal
  * Conservaci&oacute;n de la masa
  * Primera ley de termodin&aacute;mica
  * Conservaci&oacute;n de la energ&iacute;a
- Ley constitutiva del estr&eacute;s y la tensi&oacute;n

---

## Fluidos vs s&oacute;lidos deformables

Diferencias

| **Fluidos** | **S&oacute;lidos** |
|-------------|--------------------|
| Toma forma del recipiente | Tienen forma |
| No sostiene fuerza de cizallamiento i.e. siempre en movimiento | Se mantienen est&aacute;ticos ante el cizallamiento |
| El estr&eacute;s es funci&oacute;n de la variaci&oacute;n de tensi&oacute;n i.e. estado din&aacute;mico | El estr&eacute;s es funci&oacute;n de la tensi&oacute;n i.e. estado est&aacute;tico o cuasi-est&aacute;tico |
| Propiedades est&aacute;ticas no se extrapolan a la din&aacute;mica | Propiedades est&aacute;ticas se extienden a las din&aacute;micas |

--

## L&iacute;quidos

- No genera fuerzas de reacci&oacute;n ante fuerzas aplicadas en cualquier direcci&oacute;n
- Altamente incompresibles
  * Reacci&oacute;n a la compresi&oacute;n
- Pueden soportar fuerzas de tensi&oacute;n
  * e.g. al soplar para hacer una pompa de jab&oacute;n

--

## Gases

- No soporta fuerzas de
  * compresi&oacute;n: provoca cambios sustanciales en el gas
  * tensi&oacute;n
  * cizallamiento: causa un flujo en la dirección de la fuerza

---

## Complejidades del estudio de fluidos

- Se siguen cumpliendo las leyes de la mec&aacute;nica cl&aacute;sica
- El n&uacute;mero de part&iacute;culas interactuando en un fluido ser&iaacute;a muy elevado
- Para cada una se torna muy dif&iacute;cil
  * identificar las fuerzas que determinan su movimiento
  * determinar las posiciones
- Enfoques
  * comportamiento estad&iacute;stico de las part&iacute;culas
  * variables tales como presi&oacute;n, densidad, temperatura

---

## Presi&oacute;n

![Vector elemento de superficie](../../img/surface_diff.png)

- Magnitud de la fuerza normal por unidad de &aacute;rea
  * Escalar (en todas direcciones)
- En condiciones est&aacute;ticas
  * solamente se considera la fuerza normal a la superficie
  * el fluido no soporta una fuerza paralela a su superficie
    + causa movimiento (flujo)

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
      p =
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
&Delta;F
        </td></tr>
        <tr><td>
&Delta;A
        </td></tr>
      </table>
    </td>
    <td>&nbsp;&nbsp;&nbsp;</td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
      &Delta;**F** = p &Delta;**A**
    </td>
  </tr>
</table>

--

## Ejemplos de valores de presi&oacute;n

| **Sistema** | **Presi&oacute;n (Pa)** |
|-------------|-------------------------|
| Centro del sol | 2 &times; 10<sup style="font-size:50%">16</sup> |
| Centro de la Tierra | 4 &times; 10<sup style="font-size:50%">11</sup> |
| Mayor presi&oacute;n obtenida en laboratorio | 1.5 &times; 10<sup style="font-size:50%">10</sup> |
| Fosa oce&aacute;nica m&aacute;s profunda | 1.1 &times; 10<sup style="font-size:50%">8</sup> |
| Atm&oacute;sfera al nivel del mar | 1.0 &times; 10<sup style="font-size:50%">5</sup> |
| Presi&oacute;n arterial normal | 1.6 &times; 10<sup style="font-size:50%">4</sup> |
| Sonido m&aacute;s alto tolerable | 30 |
| Sonido m&aacute;s bajo detactable | 3.0 &times; 10<sup style="font-size:50%">&minus;5</sup> |
| Mejor vac&iacute;o logrado en laboratorio | 1.0 &times; 10<sup style="font-size:50%">&minus;12</sup> |

---

## Densidad

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
&rho; =
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
&Delta;m
        </td></tr>
        <tr><td>
&Delta;V
        </td></tr>
      </table>
    </td>
  </tr>
</table>

--

## Ejemplos de valores de densidad

| **Material** | **Densidad (kg/m<sup style="font-size:50%">2</sup>)** |
|--------------|-------------------------------------------------------|
| Mejor vac&iacute;o en laboratorio | 1.0 &times; 10<sup style="font-size:50%">&minus;17</sup> |
| Aire (20&deg;C, 1 atm) | 1.21 |
| Aire (20&deg;C, 50 atm) | 60.5 |
| Styrofoam | 1.0 &times; 10<sup style="font-size:50%">2</sup> |
| Hielo | 0.917 &times; 10<sup style="font-size:50%">3</sup> |
| Agua (20&deg;C, 1 atm) | 0.998 &times; 10<sup style="font-size:50%">3</sup> |
| Agua (20&deg;C, 50 atm) | 1.0 &times; 10<sup style="font-size:50%">3</sup> |
| Agua de mar (20&deg;C, 1 atm) | 1.024 &times; 10<sup style="font-size:50%">3</sup> |
| Hierro | 7.8 &times; 10<sup style="font-size:50%">3</sup> |

--

## Ejemplos de densidad en astronom&iacute;a

| **Objeto** | **Densidad (kg/m<sup style="font-size:50%">2</sup>)** |
|--------------|-------------------------------------------------------|
| Mercurio | 13.6 &times; 10<sup style="font-size:50%">3</sup> |
| Tierra (promedio) | 5.5 &times; 10<sup style="font-size:50%">3</sup> |
| Tierra (centro) | 9,5 &times; 10<sup style="font-size:50%">3</sup> |
| Tierra (corteza) | 2.8 &times; 10<sup style="font-size:50%">3</sup> |
| Sol (promedio) | 1.4 &times; 10<sup style="font-size:50%">3</sup> |
| Sol (centro) | 1.6 &times; 10<sup style="font-size:50%">5</sup> |
| Estrella enana blanca (centro) | 1.0 &times; 10<sup style="font-size:50%">10</sup> |
| Uranio (n&uacute;cleo) | 3.0 &times; 10<sup style="font-size:50%">17</sup> |
| Estrella de neutrones (centro) | 1.0 &times; 10<sup style="font-size:50%">18</sup> |
| Hoyo negro | 1.0 &times; 10<sup style="font-size:50%">19</sup> |

---

## M&oacute;dulo de compresibilidad

<div style="background-color:#FFFFFF; display:inline-block">
![Deformaci&oacute;n bajo presi&oacute; isoest&aacute;tica](../../img/Isostatic_pressure_deformation.webp)
</div>

- Refleja la capacidad de cambio de vol&uacute;men ante presi&oacute;n

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px">
B = &minus;
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align:center">
&Delta;p
          </td>
        </tr>
        <tr><td>
&Delta;V / V
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px">
= &minus; V
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align:center">
dp
          </td>
        </tr>
        <tr><td>
dV
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px">
= &rho;
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align:center">
dp
          </td>
        </tr>
        <tr><td>
d&rho;
        </td></tr>
      </table>
    </td>
  </tr>
</table>

--

## Ejemplos de m&oacute;dulo de compresibilidad

| **Material** | **B (GPa)** | **B(Mpsi)** |
|--------------|-------------|-------------|
| Diamante (4K) | 443 | 64 |
| Alumina | 162 &plusmn; 14 | 23.5 |
| Acero | 160 | 23.2 |
| Granito | 50 | 7.3 |
| Vidrio | 35 a 55 | 5.8 |
| Grafito 2H (mono-cristalino) | 34 | 4.9 |
| Cloruro de sodio | 24.42 | 3.542 |
| Goma | 1.5 a 2 | 0.22 a 0.29 |
| Arena | 0.7 | 0.1 |

---

## Variaci&oacute;n de presi&oacute;n de un fluido en reposo

![Presi&oacute;n sobre vol&uacute;men infinitesimal](../../img/fluid_pvar.png)

- Todo vol&uacute;men infinitesimal del fluido est&aacute; en equilibrio
  * fuerza y torque netos es **0**

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
dp
        </td></tr>
        <tr><td>
dy
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
      = &minus; &rho; g
    </td>
  </tr>
</table>

--

## Variaci&oacute;n de presi&oacute;n de un fluido en reposo.

Densidad y gravedad constante

![Envase con l&iacute;quido](../../img/pressure_liquid_container.png)

- e.g. l&iacute;quidos y otros fluidos casi incompresibles
- p<sub style="font-size:50%">0</sub> : presi&oacute;n atmosf&eacute;rica

&Delta;p = &minus; &rho; g &Delta;y

---

## Vasos comunicantes

![Vasos comunicantes](../../img/utube.png)

- Diferencias de presi&oacute;n dependen de diferencia en altura
  * densidad homog&eacute;nea
- Diferenciaas de presi&oacute;n a una misma altura
  * e.g. l&iacute;quidos insolubles

---

## Variaci&oacute;n de presi&oacute;n en la atm&oacute;sfera

- Asumiendo que la densidad es proporcional a la presi&oacute;n
  * e.g. gas ideal
- Al nivel del mar
  * p<sub style="font-size:50%">0</sub> : presi&oacute;n atmosf&eacute;rica
  * &rho;<sub style="font-size:50%">0</sub> : densidad del aire

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
p = p<sub style="font-size:50%">0</sub> e<sup style="font-size:50%">&minus; h/a</sup>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a =
    </td>
    <td style="vertical-align: top">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align:center">
p<sub style="font-size:50%">0</sub>
          </td>
        </tr>
        <tr><td>
g &rho;<sub style="font-size:50%">0</sub>
        </td></tr>
      </table>
    </td>
  </tr>
</table>

--

## Variaci&oacute;n de presi&oacute;n en la atm&oacute;sfera

Real vs modelo te&oacute;rico

![Presi&oacute;n atmosf&eacute;rica seg&uacute;n altura](../../img/atmp_cmp.png)

---

## Principio de Pascal

![Pist&oacute;n hidr&aacute;ulico](../../img/hydro_piston.png)

- Presi&oacute;n aplicada a un fluido confinado
- ... en estado de equilibrio se transmite con igual valor a
  * todas las partes del fluido
  * las paredes del recipiente que lo contiene

--

## Accionador hidr&aacute;ulico

![Accionador hidr&aacute;ulico](../../img/hydro_lever.png)

---

## Ley de Arqu&iacute;mides

![Cuerpos flotantes](../../img/buoyancy.png)

- Cuerpo parcial o totalmente sumergido en un fluido
- Empuje de una fuerza hacia arriba
  * magnitud igual al peso del fluido desplazado

---

## Flotaci&oacute;n vs gravedad

![Barco flotante](../../img/ship_buoyancy.png)

- Centro de flotaci&oacute;n
  * Centro de gravedad del fluido desplazado
    + ... por la parte sumergida
- Equilibrio si est&aacute;n en la l&iacute;nea vertical

---

## Enfoques de din&aacute;mica de fluidos

- Joseph Louis Lagrange
  * Seguir el movimiento de cada vol&uacute;men infinitesimal (part&iacute;cula)
    + posiciones y velocidades en el tiempo
- Leonhard Euler &check;
  * En cada punto del espacio
    + densidad &rho;(x, y, z, t)
    + velocidad **v**(x, y, z, t)
    + presi&oacute;n p(x, y, z, t)

---

## Caracter&iacute;sticas del flujo (variaciones)

- Continuo: Variables de flujo constantes para cada punto en el tiempo
  * puede variar de un punto a otro
- Variable: Las velocidades son variables en el tiempo
- Turbulento: ca&oacute;tico en el tiempo y en el espacio

---

## Caracter&iacute;sticas del flujo (compresi&oacute;n)

- Incomprimible: la densidad &rho; del fluido en cada punto del espacio es constante
  * l&iacute;quidos
  * flujo alrededor de un ala que vuela a velocidad subs&oacute;nica
- Comprimible: en los puntos del espacio la densidad var&iacute;a en el tiempo

---

## Caracter&iacute;sticas del flujo (conservaci&oacute;n de energ&iacute;a)

- Viscoso: la energ&iacute;a cin&eacute;tica del fluido se transforma en energ&iacute;a interna
  * a mayor viscosidad, mayor fuerza para mantener el flujo
  * viscosidad depende de temperatura
- No viscoso: las fuerzas no conservativas son despreciables o nulas

---

## Caracter&iacute;sticas del flujo (conservaci&oacute;n de energ&iacute;a)

- Rotacional: Las part&iacute;culas en el flujo rotan alrededor de ejes q pasan por su centro de masas
- Irrotacional: Los vol&uacute;menes infinitesimales no rotan mientras atraviesan el flujo
  * la trayectoria puede ser circular
    + e.g. v&oacute;rtice formado por drenaje

---

## Flujos objetivo

- Fluidos ideales
- Flujo
  * Continuo
  * Incomprimible
  * No viscoso
  * Irrotacional

---

## L&iacute;neas de flujo

![L&iacute;neas de flujo en un auto](../../img/car_streamlines.png)

- Flujo continuo
- Toda part&iacute;cula que pase por un punto
  * tiene la misma velocidad
  * se mueve en la misma direcci&oacute;n
  * sigue la misma trayectoria
- No se cruzan
- El vector velocidad en cada punto es tangente

---

## Tubos de flujo

![Tubo de flujo](../../img/tube_flow.png)

- Conjunto contiguo y denso de l&iacute;neas de flujo
- El fluido no cruza la frontera
  * lo que entra en un extremo sale por el otro
- Estrecho para que **v** constante en la seci&oacute;n transversal

---

## Ecuaciones de continuidad

... en un tubo de flujo

![Presi&oacute;n en flujo](../../img/flux_p.png)

- Conservaci&oacute;n de la masa

&rho; A v = `C`

- ... para fluidos incomprimibles o densidad constante
  * tasa volum&eacute;trica 

A v = `C`

---

## Ecuaci&oacute;n de Bernoulli

![Tuber&iacute;a](../../img/fluid_bernoulli.png)

p + &frac12;&rho;v<sup style="font-size:50%">2</sup> + &rho;gy = `C`

- puntos sobre la misma l&iacute;nea de flujo
- si el flujo es irrotacional
  * la misma constante para todo el tubo de flujo
- presi&oacute;n est&aacute;tica: p + &rho;gy
- presi&oacute;n din&aacute;mica: &frac12;&rho;v<sup style="font-size:50%">2</sup>

--

## Medidor de Venturi

![Medidor de Venturi](../../img/venturi_meter.png)

- Mide velocidad de flujo

<table>
  <tr>
    <td style="vertical-align:middle">
v = A<sub style="font-size:50%">2</sub>
    </td>
    <td style="font-size:350%; vertical-align:top; padding:0px;">
&radic;
    </td>
    <td style="border-top: 2px solid; vertical-align: top; padding-left:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
2(&rho;' - &rho;)gh
        </td></tr>
        <tr><td>
&rho;(A<sub style="font-size:50%">1</sub><sup style="font-size:50%">2</sup> &minus; A<sub style="font-size:50%">2</sub><sup style="font-size:50%">2</sup>)
        </td></tr>
      </table>
    </td>
  </tr>
</table>

--

## Tubo de Pitot

![Pitot tube](../../img/pitot_tube.png)

- Mide velocidad de flujo de un gas

<table>
  <tr>
    <td style="vertical-align:middle">
v<sub style="font-size:50%">1</sub> =
    </td>
    <td style="font-size:350%; vertical-align:top; padding:0px;">
&radic;
    </td>
    <td style="border-top: 2px solid; vertical-align: top; padding-left:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
2gh&rho;'
        </td></tr>
        <tr>
          <td style="text-align:center">
&rho;
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

--

## Sustentaci&oacute;n din&aacute;mica

Pelota de baseball

![L&iacute;neas de flujo, pelota de baseball](../../img/dynlift_baseball.png)

- Rotaci&oacute;n de la pelota
- Viscosidad (arrastre) del fluido (aire) 
- Diferencias de velocidad y presi&oacute;n
  * Fuerza de sustentaci&oacute;n

--

## Sustentaci&oacute;n din&aacute;mica

Ala de un parapente o aeroplano

![L&iacute;neas de flujo, ala de parapente](../../img/dynlift_wing.png)

- **v<sub style="font-size:50%">a</sub>** horizontal, **v<sub style="font-size:50%">r</sub>** componente hacia abajo
  * el ala ejerce una acci&oacute;n hacia abajo sobre el fluido
- fuerza de reacci&oacute;n hacia arriba del fluido sobre el ala
  * tercera ley de Newton

--

## Propulsi&oacute;n de un cohete

![C&aacute;mara de gases](../../img/exhaust_chamber.png)

<table>
  <tr>
    <td style="vertical-align:middle">
v<sub style="font-size:50%">0</sub> =
    </td>
    <td style="font-size:350%; vertical-align:top; padding:0px;">
&radic;
    </td>
    <td style="border-top: 2px solid; vertical-align: top; padding-left:0px">
      <table>
        <tr style="border-bottom: 2px solid"><td>
2(p - p<sub style="font-size:50%">0</sub>)
        </td></tr>
        <tr>
          <td style="text-align:center">
&rho;
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

--

## Propulsi&oacute;n de un cohete

Hip&oacute;tesis

- para un gas &rho; muy peque&ntilde;a
  * se desprecia variaci&oacute;n de presi&oacute;n con altura del tanque
  * (continuidad) A v = A<sub style="font-size:50%">0</sub> v<sub style="font-size:50%">0</sub>
- A >> A<sub style="font-size:50%">0</sub> por dise&ntilde;o
  * v<sub style="font-size:50%">0</sub> >> v
  * v<sub style="font-size:50%">0</sub><sup style="font-size:50%">2</sup> >> v<sup style="font-size:50%">2</sup>
- Presiones y velocidades de salida no muy elevadas
  * Flujo continuo e incomprimible
  * ... en la realidad son muy altas, flujo turbulento

--

## Propulsi&oacute;n de un cohete

![C&aacute;mara de gases](../../img/exhaust_chamber.png)

<table>
  <tr>
    <td style="vertical-align:middle; padding:0px">
F<sub style="font-size:50%">R</sub> = v<sub style="font-size:50%">0</sub>
    </td>
    <td style="solid; vertical-align: top; padding:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
dM
        </td></tr>
        <tr>
          <td style="text-align:center">
dt
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align:middle">
= 2A<sub style="font-size:50%">0</sub>(p - p<sub style="font-size:50%">0</sub>)
    </td>
  </tr>
</table>

---

## Campos de flujo

Campo de flujo homog&eacute;neo

![L&iacute;neas de flujo vs velocidad](../../img/field_unif.png)

- Densidad de l&iacute;neas proporcional a velocidad de flujo
  * misma velocidad en todo el tubo de flujo
- L&iacute;quido a trav&eacute;s de una tuber&iacute;a 

--

## Campos de flujo

Campo de flujo rotacional uniforme

![L&iacute;neas de flujo vs velocidad](../../img/field_rot_unif.png)

- Recipiente con agua sobre base giratoria

--

## Campos de flujo

V&oacute;rtice

![L&iacute;neas de flujo vs velocidad](../../img/field_vortex.png)

- Recipiente con agua sobre base giratoria

--

## Campos de flujo

Fuente lineal

![L&iacute;neas de flujo vs velocidad](../../img/field_linear_source.png)

- Sumidero lineal
  * mismas l&iacute;neas, sentido opuesto

--

## Campos de flujo

Dipolo lineal

![L&iacute;neas de flujo vs velocidad](../../img/field_linear_dipole.png)

- Fuente + sumidero lineal

---

## Viscosidad

![Esquema de flujo laminar](../../img/flow_laminar.png)

- Flujo laminar : Capas paralelas
  * misma velocidad en cada capa
  * variaciones de velocidad entre capas
- &eta; : coeficiente de viscosidad

<table>
  <tr>
    <td style="vertical-align:middle">
**F** = &eta; A
    </td>
    <td style="vertical-align: top; padding-left:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
d**v**
        </td></tr>
        <tr>
          <td style="text-align:center">
dt
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

--

## Ejemplos de coeficientes de viscosidad

| **Fluido** | **&eta; (N &middot; s/m<sup style="font-size:50%">2</sup>)** |
|------------|-------------------------------------------------------------|
| Glicerina (20&deg;C) | 1.5 |
| Aceite de motor (0&deg;C) | 0.11 |
| Aceite de motor (20&deg;C) | 0.03 |
| Sangre (37&deg;C) | 4.0 &times; 10<sup style="font-size:50%">&minus;3</sup> |
| Agua (20&deg;C) | 1.0 &times; 10<sup style="font-size:50%">&minus;3</sup> |
| Agua (90&deg;C) | 0.32 &times; 10<sup style="font-size:50%"></sup> |
| Gasolina (20&deg;C) | 2.9 &times; 10<sup style="font-size:50%">&minus;4</sup> |
| Aire (20&deg;C) | 1.8 &times; 10<sup style="font-size:50%">&minus;5</sup> |
| CO<sub style="font-size:50%">2</sub> (20&deg;C) | 1.5 &times; 10<sup style="font-size:50%">&minus;5</sup> |

---

## Flujo laminar cil&iacute;ndrico (Poiseuille)

![Flujo laminar cil&iacute;ndrico](../../img/flow_laminar_cyl.png)

- Velocidad de flujo nula en las proximidades de las paredes
  * L : longitud del tubo
  * &Delta;p : Ca&iacute;da de presi&oacute;n entre los extremos de la tuber&iacute;a

<table>
  <tr>
    <td style="vertical-align:middle">
v =
    </td>
    <td style="vertical-align: top; padding:0px">
      <table>
        <tr style="border-bottom: 2px solid">
          <td style="text-align:center">
&Delta;p
          </td>
        </tr>
        <tr>
          <td style="text-align:center">
4&eta;L
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align:middle">
(R<sup style="font-size:50%">2</sup> - r<sup style="font-size:50%">2</sup>)
    </td>
  </tr>
</table>

<table>
  <tr>
    <td style="vertical-align: top; padding:0px">
      <table>
        <tr style="border-bottom: 2px solid">
          <td style="text-align:center">
dm
          </td>
        </tr>
        <tr>
          <td style="text-align:center">
dt
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align:middle">
=
    </td>
    <td style="vertical-align: top; padding:0px">
      <table>
        <tr style="border-bottom: 2px solid">
          <td style="text-align:center">
&rho;&pi;R<sup style="font-size:50%">4</sup>&Delta;p
          </td>
        </tr>
        <tr>
          <td style="text-align:center">
8&eta;L
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

---

## Turbulencia

![Humo de cigarro](../../img/cigar_smoke.png)

- Movimiento desordenado e irregular

---

## Velocidad cr&iacute;tica para flujo turbulento

![Turbulencia en obst&aacute;culo cil&iacute;ndrico](../../img/flow_turb_cyl.png)

- D: di&aacute;metro de la tuber&iacute;a
- R: n&uacute;mero de Reynolds
  * turbulencia para tuber&iacute;as cil&iacute;ndricas R &simeq; `2000`

<table>
  <tr>
    <td style="vertical-align:middle">
v<sub style="font-size:50%">c</sub> = R
    </td>
    <td style="vertical-align: top; padding:0px">
      <table>
        <tr style="border-bottom: 2px solid">
          <td style="text-align:center">
&eta;
          </td>
        </tr>
        <tr>
          <td style="text-align:center">
&rho;D
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>



