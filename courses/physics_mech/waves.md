                    
# Oscilaciones y ondas

 F&iacute;sica &dash;  Mec&aacute;nica

---

## Agenda

- Sistemas oscilatorios
- Movimiento arm&oacute;nico simple
- Movimiento arm&oacute;nico forzado. Resonancia
- Ondas mec&aacute;nicas. Tipos de ondas
- Ondas viajeras. Ecuaci&oacute;n de la onda
- Principio de superposici&oacute;n
  * Interferencia
  * Ondas est&aacute;ticas
- Ondas sonoras

---

## Sistemas oscilatorios

- Sea cual sea la direcci&oacute;n del desplazamiento
- Fuerza actuando en direcci&oacute;n de restablecer el equilibrio

--

## Ejemplo de sistema oscilatorio

![Sistema oscilatorio](../../img/oscillating_system.png)

---

## Variables de la oscilaci&oacute;n

- **Amplitud**: M&aacute;ximo desplazamiento desde la posici&oacute;n de equilibrio
- **Per&iacute;odo** (T): Tiempo de un ciclo completo de oscilaci&oacute;n
- **Frecuencia (f)**: Cantidad de ciclos por unidad de tiempo

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
f =
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
`1`
        </td></tr>
        <tr><td>
T
        </td></tr>
      </table>
    </td>
  </tr>
</table>

---

## Fuerza de ligadura en mol&eacute;cula diat&oacute;mica

![Curvas de fuerza y energ&iacute;a potencial](../../img/osc_diatomic.png)

- Puntos de giro:
  * E<sub style="font-size:50%">c</sub> = `0`
  * U m&aacute;xima

---

## Oscilador arm&oacute;nico simple

![Oscilador arm&oacute;bico simple](../../img/osc_simple_harmonic.png)

---

## Oscilador arm&oacute;nico simple

Fuerza. Energ&iacute;a potencial

![Curvas de fuerza y potencial](../../img/osc_sh_dyn.png)

F<sub style="font-size:50%">x</sub>(x) = &minus;k(x &minus; x<sub style="font-size:50%">eq</sub>)

U(x) = &frac12;k(x &minus; x<sub style="font-size:50%">eq</sub>)<sup style="font-size:50%">2</sup>

---

## Oscilador arm&oacute;nico simple

- Ecuaci&oacute;n de movimiento

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
d&sup2;x
        </td></tr>
        <tr><td>
dt&sup2;
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle">
      +
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
k
        </td></tr>
        <tr><td>
m
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
      x = `0`
    </td>
  </tr>
</table>

x = x<sub style="font-size:50%">m</sub> cos(&omega;t + &phi;)

- Amplitud: x<sub style="font-size:50%">m</sub>
- Constante de fase: &phi;
- Frecuencia angular: no depende de la amplitud

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
&omega; = 2&pi; f =
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
2&pi;
        </td></tr>
        <tr>
          <td style="text-align:center">
T
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
 =
    </td>
    <td style="font-size:350%; vertical-align:top; padding:0px;">
&radic;
    </td>
    <td style="border-top: 2px solid; vertical-align: top; padding-left:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
k
        </td></tr>
        <tr><td>
m
        </td></tr>
      </table>
    </td>
  </tr>
</table>

---

## Comparaci&oacute;n de movimientos oscilatorios

![Diferencia de fase](../../img/osc_cmp_45phi.png)

- Diferencia de fase 45&deg;
- Igual amplitud

--

## Comparaci&oacute;n de movimientos oscilatorios

![Diferencia de fase](../../img/osc_cmp_2A.png)

- Diferencia de amplitud
- Igual fase

--

## Comparaci&oacute;n de movimientos oscilatorios

![Diferencia de fase](../../img/osc_cmp_2f.png)

- Diferencia de frecuencia
- Igual amplitud
- Igual constante de fase

---

## Cinem&aacute;tica del oscilador arm&oacute;nico simple

![Gr&aacute;ficas de variables cinem&aacute;ticas](../../img/osc_sh_kinematics.png)

v<sub style="font-size:50%">x</sub> = &minus;&omega; x<sub style="font-size:50%">m</sub> sin(&omega;t + &phi;)

a<sub style="font-size:50%">x</sub> = &minus;&omega;<sup style="font-size:50%">2</sup> x<sub style="font-size:50%">m</sub> cos(&omega;t + &phi;)

---

## Energ&iacute;a oscilador arm&oacute;nico simple

![Gr&aacute;ficas de energ&iacute;a](../../img/osc_sh_energy.png)

E = E<sub style="font-size:50%">c</sub> + U = &frac12;k x<sub style="font-size:50%">m</sub>&sup2;

E<sub style="font-size:50%">c</sub> = &frac12;mv<sub style="font-size:50%">x</sub>&sup2; = &frac12;kx<sub style="font-size:50%">m</sub>&sup2;sin&sup2;(&omega;t + &phi;)

U = &frac12;kx&sup2; = &frac12;k x<sub style="font-size:50%">m</sub>&sup2;cos&sup2;(&omega;t + &phi;)

--

## Velocidad vs desplazamiento

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
v<sub style="font-size:50%">x</sub> = &plusmn;
    </td>
    <td style="font-size:350%; vertical-align:top; padding:0px;">
&radic;
    </td>
    <td style="border-top: 2px solid; vertical-align: top; padding-left:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
k (x<sub style="font-size:50%">m</sub>&sup2; &minus; x&sup2;)
        </td></tr>
        <tr><td>
m
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
= &plusmn;&omega;
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
      <span style="padding-right: 0px">
&radic;
      </span>
      <span style="border-top: 2px solid; padding-left:0px">
(x<sub style="font-size:50%">m</sub>&sup2; &minus; x&sup2;)
      </span>
    </td>
  </tr>
</table>

---

## Oscilador de torsi&oacute;n

![Oscilador de torsi&oacute;n](../../img/osc_torsional.png)

- Torque por torsi&oacute;n del cable
- Ley de Hooke : &tau;<sub style="font-size:50%">z</sub> = &minus;&kappa;&theta;
  * Peque&ntilde;os valores de &theta;

--

## Oscilador de torsi&oacute;n

![Oscilador de torsi&oacute;n](../../img/osc_torsional.png)

- I : Momento de inercia de rotaci&oacute;n del disco sobre eje z

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
d&sup2;&theta;
        </td></tr>
        <tr><td>
dt&sup2;
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle">
      +
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
&kappa;
        </td></tr>
        <tr><td>
I
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
      &theta; = `0`
    </td>
  </tr>
</table>

---

## P&eacute;ndulo simple

![Din&aacute;mica del p&eacute;ndulo](../../img/pendulum_dyn.png)

- Part&iacute;cula suspendida de un hilo ligero e inextensible

---

## P&eacute;ndulo simple

![Din&aacute;mica del p&eacute;ndulo](../../img/pendulum_dyn.png)

- Sistema de coordenadas giratorio
  * Eje y : direcci&oacute;n del hilo
  * Eje x : Tangente a la trayectoria

F<sub style="font-size:50%">x</sub> = &minus; mg sin &theta;

--

## P&eacute;ndulo simple

![Din&aacute;mica del p&eacute;ndulo](../../img/pendulum_dyn.png)

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
<small>T = 2&pi;</small>
    </td>
    <td style="font-size:350%; vertical-align:top; padding:0px;">
&radic;
    </td>
    <td style="border-top: 2px solid; vertical-align: top; padding-left:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
<small>L</small>
        </td></tr>
        <tr><td>
<small>g</small>
        </td></tr>
      </table>
    </td>
    <td style="font-size:250%; vertical-align:middle; padding-left:0px; padding-right:0px">
(
    </td>
    <td style="vertical-align:middle; padding-left:0px">
<small>`1` +</small>
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
<small>`1`</small>
        </td></tr>
        <tr><td>
<small>`2`&sup2;</small>
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle">
<small>sin&sup2; &frac12;&theta;<sub style="font-size:50%; baseline-shift:sub">m</sub> +</small>
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
<small>`3`&sup2;</small>
        </td></tr>
        <tr><td>
<small>`2`&sup2;`4`&sup2;</small>
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-right:0px;">
<small>sin&sup2; &frac12;&theta;<sub style="font-size:50%; baseline-shift:sub">m</sub></small>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
<small>+ &hellip;</small>
    </td>
    <td style="font-size:250%; vertical-align:middle; padding-left:0px; padding-right:0px">
)
    </td>
  </tr>
</table>


---

## P&eacute;ndulo simple

![Din&aacute;mica del p&eacute;ndulo](../../img/pendulum_dyn.png)

- &Aacute;ngulos peque&ntilde;os sin &theta; &simeq; &theta;

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
F<sub style="font-size:50%">x</sub> = &minus; mg &theta; = &minus;
    </td>
    <td style="vertical-align: top">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
mg
        </td></tr>
        <tr>
          <td style="text-align:center">
L
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
x
    </td>
  </tr>
</table>

--

## P&eacute;ndulo simple

![Din&aacute;mica del p&eacute;ndulo](../../img/pendulum_dyn.png)

- &Aacute;ngulos peque&ntilde;os sin &theta; &simeq; &theta;

<table>
  <tr>
    <td style="vertical-align: top">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
d&sup2;x
        </td></tr>
        <tr>
          <td style="text-align:center">
dt&sup2;
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
+
    </td>
    <td style="vertical-align: top">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
g
        </td></tr>
        <tr>
          <td style="text-align:center">
L
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
x = `0`
    </td>
  </tr>
</table>

---

## P&eacute;ndulo f&iacute;sico

![Objeto que gira sobre un eje](../../img/pendulum_physical.png)

- Cuerpo r&iacute;gido que rota (sin fricci&oacute;n) en plano vertical
- Eje que pasa por un punto del cuerpo
- Equilibrio: centro de masas C en la vertical bajo P
  * <span style="border-top: 2px solid">PC</span> = d

--

## P&eacute;ndulo f&iacute;sico. Ecuaci&oacute;n de movimiento

![Objeto que gira sobre un eje](../../img/pendulum_physical.png)

&tau;<sub style="font-size:50%">z</sub> = &minus;mgd sin &theta;

---

## P&eacute;ndulo f&iacute;sico

![Objeto que gira sobre un eje](../../img/pendulum_physical.png)

&tau;<sub style="font-size:50%">z</sub> = &minus;mgd &theta;

- &Aacute;ngulos peque&ntilde;os sin &theta; &simeq; &theta;
  * Similar al p&eacute;ndulo de torsi&oacute;n con &kappa; = mgd
- El p&eacute;ndulo simple es un caso particular

--

## C&aacute;lculo de inercia rotacional

![Objeto que gira sobre un eje](../../img/pendulum_physical.png)

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
I =
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
T&sup2; mgd
        </td></tr>
        <tr>
          <td style="text-align:center">
4&pi;&sup2;
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

---

## Movimiento oscilatorio en fluidos

![Perturbaci&oacute;n en vasos comunicantes](../../img/osc_utube.png)

- l : longitud total del fluido en los dos tubos
- S : &aacute;rea de la secci&oacute;n transversal

---

## Movimiento oscilatorio en fluidos

![Perturbaci&oacute;n en vasos comunicantes](../../img/osc_utube.png)

Si S constante ...

- Masa de fluido: m = &rho;Sl
- Fuerza : F = -2x&rho;gS

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
d&sup2;x
        </td></tr>
        <tr><td>
dt&sup2;
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
+
    </td>
    <td style="vertical-align: top">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
2g
        </td></tr>
        <tr><td>
l
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
= `0`
    </td>
  </tr>
</table>

---

## Movimiento oscilatorio en fluidos

![Perturbaci&oacute;n en vasos comunicantes](../../img/osc_utube.png)

Si S no es constante ...

- Coordenada en equilibrio
  * s = `0` a la izquierda, `l` a la derecha
- S(s) &Aacute;rea transversal a lo largo del recipiente

--

## Movimiento oscilatorio en fluidos

![Perturbaci&oacute;n en vasos comunicantes](../../img/osc_utube.png)

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
&omega;&sup2; =
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
          <table>
            <tr>
              <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
g
              </td>
              <td style="font-size:250%; vertical-align:middle; padding-left:0px; padding-right:0px">
(
              </td>
              <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
1 +
              </td>
              <td style="vertical-align: top; padding-left:0px; padding-right:0px">
                <table>
                  <tr style="border-bottom: 2px solid white"><td>
S<sub style="font-size:50%">1</sub>
                  </td></tr>
                  <tr><td>
S<sub style="font-size:50%">2</sub>
                  </td></tr>
                </table>
              </td>
              <td style="font-size:250%; vertical-align:middle; padding-left:0px; padding-right:0px">
)
              </td>
            </tr>
          </table>
        </td></tr>
        <tr><td>
          <table>
            <tr>
              <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
S<sub style="font-size:50%">1</sub>
              </td>
              <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
<span style="font-size: 250%">&int;</span>
<sup style="font-size:50%; baseline-shift: top">l</sup>
<sub style="font-size:50%; baseline-shift: bottom; position: relative; left:-20px">0</sub>
          </td>
              <td style="vertical-align: top; padding-left:0px; padding-right:0px">
                <table>
                  <tr style="border-bottom: 2px solid white"><td>
ds
                  </td></tr>
                  <tr><td>
S(s)
                  </td></tr>
                </table>
              </td>
            </tr>
          </table>
        </td></tr>
      </table>
    </td>
  </tr>
</table>

---

## MAS vs movimiento circular uniforme

![Mediciones de Callisto por Galileo](../../img/galilei_callisto.png)

- El movimiento arm&oacute;nico simple puede ser descrito como la proyecci&oacute;n del movimiento circular uniforme a lo largo de un di&aacute;metro de un c&iacute;rculo

---

## Movimiento arm&oacute;nico amortiguado

![Oscilaci&oacute;n con fricci&oacute;n viscosa](../../img/osc_damped.png)

F<sub style="font-size:50%">fricci&oacute;n</sub> = &minus;b v<sub style="font-size:50%">x</sub>

<table>
  <tr>
    <td style="vertical-align:middle">
      m
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
d&sup2;x
        </td></tr>
        <tr><td>
dt&sup2;
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle">
      + b
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
dx
        </td></tr>
        <tr><td>
dt
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle">
      +
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
k
        </td></tr>
        <tr><td>
m
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
      x = `0`
    </td>
  </tr>
</table>

--

## Movimiento arm&oacute;nico amortiguado

Ecuaciones de movimiento

![Gr&aacute;ficas de posici&oacute;n](../../img/osc_damped_pos.png)

x(t) = x<sub style="font-size:50%">m</sub> e<sup style="font-size:50%">&minus;bt/2m</sup> cos (&omega;' t + &phi;)

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
&omega;' =
    </td>
    <td style="font-size:350%; vertical-align:top; padding:0px;">
&radic;
    </td>
    <td style="border-top: 2px solid; vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
k
        </td></tr>
        <tr><td>
m
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; border-top: 2px solid">
&minus;
    </td>
    <td style="font-size:250%; vertical-align:middle; border-top: 2px solid; padding-left:0px; padding-right:0px">
(
    </td>
    <td style="border-top: 2px solid; vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
b
        </td></tr>
        <tr><td>
2m
        </td></tr>
      </table>
    </td>
    <td style="font-size:250%; vertical-align:middle; border-top: 2px solid; padding-left:0px; padding-right:0px">
)<sup style="font-size:30%; baseline-shift:top">2</sup>
    </td>
  </tr>
</table>

---

## Oscilaciones forzadas

![Tacoma Narrows bridge](../../img/bridge_tacoma_narrows.png)



<table>
  <tr>
    <td style="vertical-align:middle">
m
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
d&sup2;x
        </td></tr>
        <tr><td>
dt&sup2;
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle">
+ b
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
dx
        </td></tr>
        <tr><td>
dt
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle">
+ kx = F<sub style="font-size:50%">m</sub> cos &omega;'' t
    </td>
  </tr>
</table>

--

## Oscilaciones forzadas. Soluciones

<table>
  <tr>
    <td style="vertical-align:middle">
x(t) = 
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
F<sub style="font-size:50%">m</sub>
        </td></tr>
        <tr><td>
G
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle">
cos (w'' t - &beta;)
    </td>
  </tr>
</table>

G = <span style="font-size: 125%">&radic;</span> <span style="border-top: 2px solid">m&sup2;(&omega;''&sup2; - &omega;&sup2;)&sup2; + b&sup2;&omega;'&sup2;</span>


<table>
  <tr>
    <td style="vertical-align:middle">
&beta; = cos<sup style="font-size:50%">&minus;1</sup>
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
b &omega;''
        </td></tr>
        <tr>
          <td style="text-align:center">
G
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

---

## Resonancia

![Resonancia](../../img/resonance.png)

