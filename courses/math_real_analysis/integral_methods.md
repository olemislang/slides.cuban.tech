
# M&eacute;todos de c&aacute;lculo de integrales

An&aacute;lisis matem&aacute;tico

<small>Funciones reales de una sola variable</small>

---

## Agenda

- Integrales indefinidas de funciones elementales
- Integraci&oacute;n por descomposici&oacute;n
- Integraci&oacute;n por partes
- Integraci&oacute;n por sustituci&oacute;n

---

## Integrales indefinidas elementales

![Tabla de integrales indefinidas](../../img/integrals.jpg)

---

## Linearidad
Integraci&oacute;n por descomposici&oacute;n

- Sean
  * [`a`, `b`] un intervalo finito
  * `c` &isin; &reals;
  * f : [`a`, `b`] &rarr; &reals; y g : [`a`, `b`] &rarr; &reals; dos funciones integrables en [`a`, `b`] seg&uacute;n el criterio de Riemann
- ... entonces
  * &int;<sub style="font-size:50%">[a, b]</sub> (f + g) = &int;<sub style="font-size:50%">[a, b]</sub> f + &int;<sub style="font-size:50%">[a, b]</sub> g
  * &int;<sub style="font-size:50%">[a, b]</sub> `c` f = `c` &int;<sub style="font-size:50%">[a, b]</sub> f

---

## Integraci&oacute;n por partes

- Sean
  * I = [`a`, `b`] un intervalo finito
  * F : I &rarr; &reals; y G : I &rarr; &reals; funciones
    +  derivables en I
    + integrables en I seg&uacute;n criterio de Riemann
- ... entonces
  * &int;<sub style="font-size:50%">[a, b]</sub> F G' = F(b) G(b) - F(a) G(a) - &int;<sub style="font-size:50%">[a, b]</sub> F' G
- ... o lo que es lo mismo
  * &int;<sub style="font-size:50%">[a, b]</sub> F G' = (F(x) G(x))&#124;<sup style="font-size:30%">b</sup><sub style="font-size:30%">a</sub> - &int;<sub style="font-size:50%">[a, b]</sub> F' G

---

## Cambio de variable
Integraci&oacute;n por sustitu&oacute;n

- Sean
  * I = [`a`, `b`] un intervalo finito
  * &Phi; : [`a`, `b`] &rarr; [&Phi;(`a`), &Phi;(`b`)] una funci&oacute;n continua y mon&oacute;tona creciente
  * f : [&Phi;(`a`), &Phi;(`b`)] &rarr; &reals; una funci&oacute;n integrable en [&Phi;(`a`), &Phi;(`b`)] seg&uacute;n el criterio de Riemann
- ... entonces
  * f &ordm; &Phi; : [`a`, `b`] &rarr; &reals; es integrable seg&uacute;n criterio de Riemann en [`a`, `b`]
  * &int;<sub style="font-size:50%">[a, b]</sub> f &ordm; &Phi; d&Phi; = &int;<sub style="font-size:50%">[&Phi;(a), &Phi;(b)]</sub> f

---

## Cambio de variable (alt.)

- Sean
  * I = [`a`, `b`] un intervalo finito
  * &Phi; : [`a`, `b`] &rarr; [&Phi;(`a`), &Phi;(`b`)] una funci&oacute;n diferenciable y mon&oacute;tona creciente, tal que
    + &Phi;' es integrable seg&uacute;n criterio de Riemann
  * f : [&Phi;(`a`), &Phi;(`b`)] &rarr; &reals; una funci&oacute;n integrable en [&Phi;(`a`), &Phi;(`b`)] seg&uacute;n el criterio de Riemann
- ... entonces
  * (f &ordm; &Phi;) &Phi;' : [`a`, `b`] &rarr; &reals; es integrable en [`a`, `b`] seg&uacute;n criterio de Riemann 
  * &int;<sub style="font-size:50%">[a, b]</sub> (f &ordm; &Phi;) &Phi;' = &int;<sub style="font-size:50%">[&Phi;(a), &Phi;(b)]</sub> f

---

## Integraci&oacute;n de fracciones algebraicas

- Sean N(x) y D(x) dos polinomios se trata de calcular

<table>
  <tr>
    <td style="font-size: 250%; padding-left:0px; padding-right:0px">&int;</td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
N(x)
        </td></tr>
        <tr><td>
D(x)
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">dx</td>
  </tr>
</table>

- Para denominador de grado 2 se reduce a

<table>
  <tr>
    <td style="font-size: 250%; padding-left:0px; padding-right:0px">&int;</td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">Q(x) + </td>
    <td style="font-size: 250%; padding-left:0px; padding-right:0px">&int;</td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
`m` x + `n`
        </td></tr>
        <tr><td>
`a` x<sup style="font-size: 50%">2</sup> + `b` x + `c`
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">dx</td>
  </tr>
</table>
- ... donde
  * Q(x) es el polinomio cociente de la divisi&oacute;n
  * `a`, `b`, `c`, `m`, `n` &isin; &reals;

---

## Integraci&oacute;n de fracciones algebraicas (cont.)

- Se puede reescribir como

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
1
        </td></tr>
        <tr><td>
`a`
        </td></tr>
      </table>
    </td>
    <td style="font-size: 250%; padding-left:0px; padding-right:0px">(</td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">`m` F(x) + `n` G(x)</td>
    <td style="font-size: 250%; padding-left:0px; padding-right:0px">)</td>
  </tr>
</table>

---

## Integraci&oacute;n de fracciones algebraicas (cont.)

- ... con F(x)

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
    <td style="font-size: 450%; padding:0px;">&int;</td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td></td>
          <td></td>
          <td></td>
          <td style="align: center">
x
          </td>
          <td>dx</td>
        </tr>
        <tr>
          <td style="font-size: 250%; padding-left:0px; padding-right:0px">(</td>
          <td style="vertical-align: middle; padding-left:0px; padding-right:0px">
x +
          </td>
          <td style="vertical-align: top; padding-left:0px; padding-right:0px">
            <table>
              <tr style="border-bottom: 2px solid white"><td>
`b`
              </td></tr>
              <tr><td>
`2 a`
              </td></tr>
            </table>
          </td>
          <td style="font-size: 250%; padding-left:0px; padding-right:0px">
            )<sup style="vertical-align:top;font-size: 20%">2</sup></td>
          <td style="vertical-align: middle">
+
          </td>
          <td style="vertical-align: top; padding-left:0px; padding-right:0px">
            <table>
              <tr style="border-bottom: 2px solid white"><td>
`c`
              </td></tr>
              <tr><td>
`a`
              </td></tr>
            </table>
          </td>
          <td style="vertical-align: middle">
-
          </td>
          <td style="vertical-align: top; padding-left:0px; padding-right:0px">
            <table>
              <tr style="border-bottom: 2px solid white"><td>
`b`<sup style="font-size: 30%">2</sup></td>
              </td></tr>
              <tr><td>
`4 a`<sup style="font-size: 30%">2</sup></td>
              </td></tr>
            </table>
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

- ... y G(x)

<table>
  <tr>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
    <td style="font-size: 450%; padding:0px;">&int;</td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td></td>
          <td></td>
          <td></td>
          <td>dx</td>
        </tr>
        <tr>
          <td style="font-size: 250%; padding-left:0px; padding-right:0px">(</td>
          <td style="vertical-align: middle; padding-left:0px; padding-right:0px">
x +
          </td>
          <td style="vertical-align: top; padding-left:0px; padding-right:0px">
            <table>
              <tr style="border-bottom: 2px solid white"><td>
`b`
              </td></tr>
              <tr><td>
`2 a`
              </td></tr>
            </table>
          </td>
          <td style="font-size: 250%; padding-left:0px; padding-right:0px">
            )<sup style="vertical-align:top;font-size: 20%">2</sup></td>
          <td style="vertical-align: middle">
+
          </td>
          <td style="vertical-align: top; padding-left:0px; padding-right:0px">
            <table>
              <tr style="border-bottom: 2px solid white"><td>
`c`
              </td></tr>
              <tr><td>
`a`
              </td></tr>
            </table>
          </td>
          <td style="vertical-align: middle">
-
          </td>
          <td style="vertical-align: top; padding-left:0px; padding-right:0px">
            <table>
              <tr style="border-bottom: 2px solid white"><td>
`b`<sup style="font-size: 30%">2</sup></td>
              </td></tr>
              <tr><td>
`4 a`<sup style="font-size: 30%">2</sup></td>
              </td></tr>
            </table>
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

---

## Integrales &uacute;tiles

<table>
  <tr>
    <td style="font-size: 250%; padding-left:0px; padding-right:0px">&int;</td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align: center">
dx
          </td>
        </tr>
        <tr><td>
x<sup style="font-size: 50%">2</sup>
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">
      = -
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align: center">
`1`
          </td>
        </tr>
        <tr><td>
x
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">
+ C
    </td>
  </tr>
</table>

<table>
  <tr>
    <td style="font-size: 250%; padding-left:0px; padding-right:0px">&int;</td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align: center">
x
          </td>
        </tr>
        <tr><td>
x<sup style="font-size: 50%">2</sup> &plusmn; `a`<sup style="font-size: 50%">2</sup>
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">
      dx = &frac12; ln &#124; x<sup style="font-size: 50%">2</sup> &plusmn; `a`<sup style="font-size: 50%">2</sup> &#124; + C
    </td>
  </tr>
</table>

<table>
  <tr>
    <td style="font-size: 250%; padding-left:0px; padding-right:0px">&int;</td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align: center">
dx
          </td>
        </tr>
        <tr><td>
x<sup style="font-size: 50%">2</sup> + `a`<sup style="font-size: 50%">2</sup>
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle">
      =
    </td>
    <td style="vertical-align: top; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align: center">
`1`
          </td>
        </tr>
        <tr><td>
`a`
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle; padding-right:0px">
arctg
    </td>
    <td style="font-size:250%; padding-left:0px; padding-right:0px">
(
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align: center">
x
          </td>
        </tr>
        <tr><td>
`a`
        </td></tr>
      </table>
    </td>
    <td style="font-size:250%; padding-left:0px; padding-right:0px">
)
    </td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">
+ C
    </td>
  </tr>
</table>

<table>
  <tr>
    <td style="font-size: 250%; padding-left:0px; padding-right:0px">&int;</td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align: center">
dx
          </td>
        </tr>
        <tr><td>
x<sup style="font-size: 50%">2</sup> - `a`<sup style="font-size: 50%">2</sup>
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle">
      =
    </td>
    <td style="vertical-align: top; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align: center">
`1`
          </td>
        </tr>
        <tr><td>
`2 a`
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle; padding-right:0px">
ln
    </td>
    <td style="font-size:250%; padding-left:0px; padding-right:0px">
&#124;
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align: center">
x - `a`
          </td>
        </tr>
        <tr><td>
x + `a`
        </td></tr>
      </table>
    </td>
    <td style="font-size:250%; padding-left:0px; padding-right:0px">
&#124;
    </td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">
+ C
    </td>
  </tr>
</table>

---

## Integrales incalculables

- No pueden ser expresadas mediante un n&uacute;mero finito de operaciones que involucren funciones elementales

--

## [Funci&oacute;n de error de Gauss](https://mathworld.wolfram.com/Erf.html)

<div style="display:inline-block; background-color:white">
![Gr&aacute;fico de funci&oacute;](../../img/function_Erf.svg)
</div>

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
erf(z) =
    </td>
    <td style="vertical-align: top">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
2
        </td></tr>
        <tr><td style="text-align: center">
&radic;<span style="border-top: 2px solid">&pi;</span>
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
<span style="font-size:150%">&int;</span>
<sub style="font-size:50%; baseline-shift:bottom">0</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-15px">z</sup>
e<sup style="font-size:70%">-x<sup style="font-size:70%">2</sup></sup> dx
    </td>
  </tr>
</table>

--

## [Seno integral](https://mathworld.wolfram.com/SineIntegral.html)

<div style="display:inline-block; background-color:white">
![Gr&aacute;fico de funci&oacute;](../../img/function_SinIntegral.svg)
</div>

<table>
  <tr>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">
Si(z) =
    </td>
    <td style="padding-left:0px; padding-right:0px">
<span style="font-size: 250%">&int;</span>
<sub style="font-size:50%; baseline-shift:bottom">0</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-15px">z</sup>
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
sin x
        </td></tr>
        <tr><td style="text-align: center">
x
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">dx</td>
  </tr>
</table>

--

## [Coseno integral](https://mathworld.wolfram.com/CosineIntegral.html)

<div style="display:inline-block; background-color:white">
![Gr&aacute;fico de funci&oacute;](../../img/function_CosIntegral.svg)
</div>

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
Ci(z) = &minus;
    </td>
    <td style="padding-left:0px; padding-right:0px">
<span style="font-size: 250%">&int;</span>
<sub style="font-size:50%; baseline-shift:bottom">z</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-15px">&infin;</sup>
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
cos x
        </td></tr>
        <tr><td style="text-align: center">
x
        </td></tr>
      </table>
    </td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">dx</td>
  </tr>
</table>

--

## [Logarithmo Integral](https://mathworld.wolfram.com/LogarithmicIntegral.html)

<div style="display:inline-block; background-color:white">
![Gr&aacute;fico de funci&oacute;](../../img/function_LogIntegral.svg)
</div>

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
li(z) =
    </td>
    <td style="padding-left:0px; padding-right:0px">
<span style="font-size: 250%">&int;</span>
<sub style="font-size:50%; baseline-shift:bottom">0</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-15px">z</sup>
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align: center">
dx
        </td></tr>
        <tr><td style="text-align: center">
ln x
        </td></tr>
      </table>
    </td>
  </tr>
</table>

--

## Logaritmo integral (cont.)

![Gr&aacute;fico de funci&oacute;](../../img/function_sgn_li.png)

<table>
  <tr>
    <td style="padding-left:0px; padding-right:0px">
<span style="font-size: 250%">&int;</span>
<sub style="font-size:50%; baseline-shift:bottom">0</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-15px">z</sup>
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white">
          <td style="text-align: center">
dx
        </td></tr>
        <tr><td style="text-align: center">
ln &#124; x &#124;
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
= sgn(z) li(z) 
    </td>
  </tr>
</table>



