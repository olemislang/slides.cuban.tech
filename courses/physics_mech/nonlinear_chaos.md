                    
# Din&aacute;mica no lineal. Teor&iacute;a del caos

 F&iacute;sica &dash;  Mec&aacute;nica

---

## Agenda

- Soluciones exactas a problemas 
  * Sistemas oscilatorios no lineales

---

## P&eacute;ndulo simple

![Din&aacute;mica del p&eacute;ndulo](../../img/pendulum_dyn.png)

- [Aproximadamente lineal](oscillations.html)
  * Valores peque&ntilde;os de &theta; 
  * sin &theta; &simeq; &theta;

---

## Linearidad de la sinusoide

![Linearidad del ](../../img/sin_linear_aprox.png)

- No linealidad marcada
  * e.g. error &simeq; 11% para &frac14;&pi; (i.e. 45&deg;)

---

## Referencia de potencial

![Din&aacute;mica del p&eacute;ndulo](../../img/pendulum_dyn.png)

- U = `0` en posici&oacute;n de equilibrio

---

## Energ&iacute;a del p&eacute;ndulo simple

![Din&aacute;mica del p&eacute;ndulo](../../img/pendulum_dyn.png)

U = mgL(`1` - cos &theta;) = `2` mgL sin&sup2; &frac12;&theta;

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
E<sub style="font-size:50%">c</sub> = &frac12;I&omega;&sup2; = &frac12;mL&sup2;
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
d&theta;
        </td></tr>
        <tr>
          <td style="text-align:center">
dt
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align:top; padding-left:0px; padding-right:0px">
&sup2;
    </td>
  </tr>
</table>

---

## Cinem&aacute;tica del p&eacute;ndulo simple

- En el extremo de la oscilaci&oacute;n
  * E<sub style="font-size:50%">c</sub>(&theta; = &theta;<sub style="font-size:50%">m</sub>) = `0`
  * U(&theta; = &theta;<sub style="font-size:50%">m</sub>) = `2`mgL sin&sup2; &frac12;&theta;<sub style="font-size:50%">m</sub>
- El sistema es conservativo
  * E<sub style="font-size:50%">c</sub> + U = E<sub style="font-size:50%">c</sub>(&theta; = &theta;<sub style="font-size:50%">m</sub>) + U(&theta; = &theta;<sub style="font-size:50%">m</sub>)

<br/>

<table>
  <tr>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
d&theta;
        </td></tr>
        <tr>
          <td style="text-align:center">
dt
          </td>
        </tr>
      </table>
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
= &frac12;
    </td>
    <td style="font-size:250%; padding-left:0px; padding-right:0px">
&radic;
    </td>
    <td style="border-top:2px solid; vertical-align: top; padding-left:0px; padding-right:0px">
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
    <td style="border-top:2px solid; vertical-align:middle; padding-left:0px; padding-right:0px">
(sin&sup2; &frac12;&theta;<sub style="font-size:50%">m</sub> - sin&sup2; &frac12;&theta;)
    </td>
  </tr>
</table>

--

## Resolviendo para el tiempo

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
&frac14;T = <span style="font-size:250%">&int;</span>
<sub style="font-size:50%; baseline-shift:bottom">0</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-15px">
  &theta;<sub style="font-size:50%">m</sub>
</sup> dt = &frac12;
    </td>
    <td style="font-size:250%; padding-left:0px; padding-right:0px">
&radic;
    </td>
    <td style="border-top:2px solid; vertical-align: middle; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
L
        </td></tr>
        <tr>
          <td style="text-align:center">
g
          </td>
        </tr>
      </table>
    </td>
    <td style="padding-left:0px; padding-right:0px">
<span style="font-size:250%">&int;</span>
<sub style="font-size:50%; baseline-shift:bottom">0</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-15px">
  &theta;<sub style="font-size:50%">m</sub>
</sup>
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white">
          <td style="text-align:center">
d&theta;
          </td>
        </tr>
        <tr>
          <td style="text-align:center">
<span style="font-size:125%;">&radic;</span><span style="border-top:2px solid">
  sin&sup2; &frac12;&theta;<sub style="font-size:50%">m</sub> - sin&sup2; &frac12;&theta;
</span>
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
T = `4`
    </td>
    <td style="font-size:250%; padding-left:0px; padding-right:0px">
&radic;
    </td>
    <td style="border-top:2px solid; vertical-align: middle; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
L
        </td></tr>
        <tr>
          <td style="text-align:center">
g
          </td>
        </tr>
      </table>
    </td>
    <td style="padding-left:0px; padding-right:0px">
<span style="font-size:250%">&int;</span>
<sub style="font-size:50%; baseline-shift:bottom">0</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-15px">1</sup>
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white">
          <td style="text-align:center">
dz
          </td>
        </tr>
        <tr>
          <td style="text-align:center">
<span style="font-size:125%;">&radic;</span><span style="border-top:2px solid">
  (`1` - z&sup2;)(`1` - k&sup2;z&sup2;)
</span>
          </td>
        </tr>
      </table>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">
k = sin &frac12;&theta;<sub style="font-size:50%">m</sub>
    </td>
    <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">
z =
    </td>
    <td style="vertical-align: top; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 1px solid white"><td>
sin &frac12;&theta;
        </td></tr>
        <tr><td>
sin &frac12;&theta;<sub style="font-size:50%">m</sub>
        </td></tr>
      </table>
    </td>
  </tr>
</table>


---

## P&eacute;ndulo simple

Per&iacute;odo de oscilaci&oacute;n

<table>
  <tr>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
T = 2&pi;
    </td>
    <td style="font-size:350%; vertical-align:top; padding:0px;">
&radic;
    </td>
    <td style="border-top: 2px solid; vertical-align: top; padding-left:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
L
        </td></tr>
        <tr><td>
g
        </td></tr>
      </table>
    </td>
    <td style="font-size:250%; vertical-align:top; padding-left:0px; padding-right:0px">
(
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
`1` + 
    </td>
    <td style="vertical-align:middle; padding-left:0px; padding-right:0px">
<span style="font-size:250%">&Sigma;</span>
<sub style="font-size:50%; baseline-shift:bottom">i=1</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-25px">&infin;</sup>
    </td>
    <td style="vertical-align: middle; padding-left:0px; padding-right:0px">
      <table>
        <tr style="border-bottom: 2px solid white"><td>
<span style="font-size:125%">&Pi;</span> 
<sub style="font-size:50%; baseline-shift:bottom">j=1</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-25px">i</sup>
(`2`j &minus; `1`)&sup2;
        </td></tr>
        <tr><td>
<span style="font-size:125%">&Pi;</span> 
<sub style="font-size:50%; baseline-shift:bottom">j=1</sub>
<sup style="font-size:50%; baseline-shift:top; position:relative; left:-25px">i</sup>
(`2`j)&sup2;
        </td></tr>
      </table>
    </td>
    <td style="vertical-align:middle">
sin<sup style="font-size:50%">2i</sup> &frac12;&theta;<sub style="font-size:50%; baseline-shift:sub">m</sub>
    </td>
    <td style="font-size:250%; vertical-align:top; padding-left:0px; padding-right:0px">
)
    </td>
  </tr>
</table>

---

