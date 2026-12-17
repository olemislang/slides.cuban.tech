
# C&aacute;lculo diferencial

An&aacute;lisis matem&aacute;tico

<small>Funciones reales de una sola variable</small>

---

## Agenda

- Definici&oacute;n de derivada.
- Sentido geom&eacute;trico.
- F&oacute;rmulas. Reglas de c&aacute;lculo.
- Teorema del valor medio.
- Diferencial.
- Derivadas y diferenciales de &oacute;rden superior.
- Sentido f&iacute;sico.

---

## Definici&oacute;n de derivada.

- Sea f: &reals; &rarr; &reals; una funci&oacute;n
  * definida en el entorno de x<sub style="font-size:50%">0</sub> &isin; &reals;
- Derivada

<table>
  <tr>
    <td style="border-bottom:none; vertical-align: middle; padding-left:0px; padding-right:0px">
f'(x<sub style="font-size:50%">0</sub>) = lim<sub style="font-size:50%">x &rarr; x<sub style="font-size:50%">0</sub></sub>
    </td>
    <td style="border-bottom:none; vertical-align: top; padding-left:0px; padding-right:0px">
      <table style="margin-left: 10px">
        <tr style="border-bottom: 2px solid white"><td>
f(x) - f(x<sub style="font-size:50%">0</sub>)
        </td></tr>
        <tr>
          <td style="text-align:center">
x - x<sub style="font-size:50%">0</sub>
          </td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td style="border-bottom:none; vertical-align: middle; text-align:right; padding-left:0px; padding-right:0px">
= lim<sub style="font-size:50%">&Delta;x &rarr; 0</sub>
    </td>
    <td style="border-bottom:none; vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
f(x<sub style="font-size:50%">0</sub> + &Delta;x) - f(x<sub style="font-size:50%">0</sub>)
        </td></tr>
        <tr>
          <td style="text-align:center">
&Delta;x
          </td>
        </tr>
      </table>
    </td>
  </tr>
  <tr>
    <td style="border-bottom:none; vertical-align: middle; text-align:right; padding-left:0px; padding-right:0px">
= lim<sub style="font-size:50%">&Delta;x &rarr; 0</sub>
    </td>
    <td style="border-bottom:none; vertical-align: top; padding-left:0px; padding-right:0px">
      <table style="margin-left: 10px">
        <tr style="border-bottom: 2px solid white"><td>
&Delta;f
        </td></tr>
        <tr>
          <td style="text-align:center">
&Delta;x
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

---

## Derivadas de funciones elementales

![Tabla de derivadas](../../img/diff_ex1.jpg)

---

## Diferencial.

- Sea f : &reals; &rarr; &reals; una funci&oacute;n
- Diferencial
  * dy = f'(x) dx
- Diferenciabilidad en x<sub style="font-size:50%">0</sub> &isin; &reals;
  * Necesario y suficiente: f'(x<sub style="font-size:50%">0</sub>)
    + existe
    + es finita 
  * Implica continuidad

---

## Sentido geom&eacute;trico.

![Derivada y tangente](../../img/diff_geom.png)

- Pendiente de la tangente a la curva de la funci&oacute;n

y = f'(x<sub style="font-size:50%">0</sub>) (x - x<sub style="font-size:50%">0</sub>) + f(x<sub style="font-size:50%">0</sub>)

---

## Linearidad de la derivada

- Sean
  * f<sub style="font-size:50%">1</sub>, f<sub style="font-size:50%">2</sub> : &reals; &rarr; &reals;
- ... entonces

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
d(f<sub style="font-size:50%">1</sub> + f<sub style="font-size:50%">2</sub>)
        </td></tr>
        <tr>
          <td style="text-align:center">
dx
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align: middle">
=
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
df<sub style="font-size:50%">1</sub>
        </td></tr>
        <tr><td>
dx
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle">
+
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
df<sub style="font-size:50%">2</sub>
        </td></tr>
        <tr><td>
dx
        </td></tr>
      </table>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
d(f<sub style="font-size:50%">1</sub> &middot; f<sub style="font-size:50%">2</sub>)
        </td></tr>
        <tr>
          <td style="text-align:center">
dx
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align: middle">
= f<sub style="font-size:50%">1</sub>
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
df<sub style="font-size:50%">2</sub>
        </td></tr>
        <tr><td>
dx
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle">
+
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
df<sub style="font-size:50%">1</sub>
        </td></tr>
        <tr><td>
dx
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle">
f<sub style="font-size:50%">2</sub>
        </td>
  </tr>
</table>

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
d
        </td></tr>
        <tr>
          <td style="text-align:center">
dx
          </td>
        </tr>
      </table>
    </td>
    <td style="font-size:250%; vertical-align: middle; padding-left:0px; padding-right:0px">
(
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
f<sub style="font-size:50%">1</sub>
        </td></tr>
        <tr>
          <td style="text-align:center">
f<sub style="font-size:50%">2</sub>
          </td>
        </tr>
      </table>
    </td>
    <td style="font-size:250%; vertical-align: middle; padding-left:0px; padding-right:0px">
)
    </td>
    <td style="vertical-align: middle">
=
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
f<sub style="font-size:50%">2</sub> &middot; df<sub style="font-size:50%">1</sub>/dx &minus; f<sub style="font-size:50%">1</sub> &middot; df<sub style="font-size:50%">2</sub>/dx
        </td></tr>
        <tr>
          <td style="text-align:center">
f<sub style="font-size:50%">2</sub>&sup2;
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

--

## Corolarios de linearidad

- &forall;c &isin; &reals;, f : &reals; &rarr; &reals;

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
d(c &middot; f)
        </td></tr>
        <tr>
          <td style="text-align:center">
dx
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align: middle">
= c
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
df
        </td></tr>
        <tr><td>
dx
        </td></tr>
      </table>
    </td>
  </tr>
</table>

- &forall;c<sub style="font-size:50%">1</sub>, c<sub style="font-size:50%">2</sub> &hellip; c<sub style="font-size:50%">n</sub> &isin; &reals;, &forall;f<sub style="font-size:50%">1</sub>, f<sub style="font-size:50%">2</sub> &hellip; f<sub style="font-size:50%">n</sub> : &reals; &rarr; &reals;

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
d(
<span style="font-size:125%">&Sigma;</span>
<sub style="font-size:50%; baseline-shift:bottom">i=1</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-25px">n</sup>
c<sub style="font-size:50%">i</sub> &middot; f<sub style="font-size:50%">i</sub>
)
        </td></tr>
        <tr>
          <td style="text-align:center">
dx
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align: middle">
= 
<span style="font-size:125%">&Sigma;</span>
<sub style="font-size:50%; baseline-shift:bottom">i=1</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-25px">n</sup>
c<sub style="font-size:50%">i</sub>
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
df<sub style="font-size:50%">i</sub>
        </td></tr>
        <tr><td>
dx
        </td></tr>
      </table>
    </td>
  </tr>
</table>

---

## Derivada de la funci&oacute;n inversa

- Sean
  * x<sub style="font-size:50%">0</sub> &isin; &reals;
  * f: &reals; &rarr; &reals; tal que
    + es estrictamente mon&oacute;tona en un entorno de x<sub style="font-size:50%">0</sub>
    + cuando x = x<sub style="font-size:50%">0</sub>, existe la derivada df(x<sub style="font-size:50%">0</sub>)/dx &ne; `0`
  * y<sub style="font-size:50%">0</sub> = f(x<sub style="font-size:50%">0</sub>)
  * f<sup style="font-size:50%">&nbsp;&minus;1</sup>: &reals; &rarr; &reals; la funci&oacute;n inversa de f tal que
    + f<sup style="font-size:50%">&nbsp;&minus;1</sup>(y) &equiv; x &#124; f(x) = y
    + i.e. &forall;x f(f<sup style="font-size:50%">&nbsp;&minus;1</sup>(x)) = x
- ... entonces

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
df<sup style="font-size:50%">&nbsp;&minus;1</sup>(y<sub style="font-size:50%">0</sub>)
        </td></tr>
        <tr>
          <td style="text-align:center">
dy
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align: middle">
=
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white">
          <td style="text-align:center">
`1`
          </td></tr>
        <tr>
          <td style="text-align:center">
df(x<sub style="font-size:50%">0</sub>)/dx
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

---

## Derivada de una funci&oacute;n compuesta

- Sean
  * x<sub style="font-size:50%">0</sub>, yx<sub style="font-size:50%">0</sub> &isin; &reals;
  * f, F, &Phi;: &reals; &rarr; &reals; tales que
    + existe df(x<sub style="font-size:50%">0</sub>)/dt
    + y<sub style="font-size:50%">0</sub> = f(x<sub style="font-size:50%">0</sub>)
    + existe dF(y<sub style="font-size:50%">0</sub>)/dt
    + &Phi;(x) = F(f(x))
- ... entonces

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
d&Phi;(x<sub style="font-size:50%">0</sub>)
        </td></tr>
        <tr>
          <td style="text-align:center">
dx
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align: middle">
=
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
dF(y<sub style="font-size:50%">0</sub>)
        </td></tr>
        <tr>
          <td style="text-align:center">
dy
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align: middle">
&middot;
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
df(x<sub style="font-size:50%">0</sub>)
        </td></tr>
        <tr>
          <td  style="text-align:center">
dx
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
d(F o f)(x<sub style="font-size:50%">0</sub>)
        </td></tr>
        <tr>
          <td style="text-align:center">
dx
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align: middle">
=
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
dF( f(x<sub style="font-size:50%">0</sub>) )
        </td></tr>
        <tr>
          <td style="text-align:center">
dy
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align: middle">
&middot;
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
df(x<sub style="font-size:50%">0</sub>)
        </td></tr>
        <tr>
          <td  style="text-align:center">
dx
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

---

## Derivada de orden superior

- Sea
  * f : &reals; &rarr; &reals;
- Derivada de orden n &isin; &naturals;

<table>
  <tr>
    <td style="vertical-align: middle">
f<sup style="font-size:50%">(n)</sup>(x<sub style="font-size:50%">0</sub>) = lim
<sub style="font-size:50%">&Delta;x &rarr; 0</sub>
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
f<sup style="font-size:50%">(n&minus;1)</sup>(x<sub style="font-size:50%">0</sub> + &Delta;x) &minus; f<sup style="font-size:50%">(n&minus;1)</sup>(x<sub style="font-size:50%">0</sub>)
        </td></tr>
        <tr>
          <td style="text-align:center">
&Delta;x
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align: middle">
&nbsp;&nbsp;&nbsp;
    </td>
  </tr>
</table>

- Diferencial de orden n &isin; &naturals;

d<sup style="font-size:50%">n</sup>f = f<sup style="font-size:50%">(n)</sup>(x) dx<sup style="font-size:50%">n</sup>

---

## Teorema del valor medio.

---

## Derivadas y diferenciales de &oacute;rden superior.

---

## Sentido f&iacute;sico.

- Derivada de primer &oacute;rden
  * Magnitud de la velocidad de la variaci&oacute;n de la variable

