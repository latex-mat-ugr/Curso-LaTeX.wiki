Supongamos que queremos cambiar el número que aparece en la etiqueta de una ecuación, y que aparezca una letra o un símbolo. Para ello lo más fácil es utilizar el paquete `amsmath` o `mathtools` tal y como se indica en esta [solución](http://tex.stackexchange.com/questions/12026/label-equation-with-a-symbol) dada en stackexchange.

```latex
\[\label{ecuacion}\tag{E}
x^2+x+1=0.
\]
```

Para hacer referencia a esta ecuación más adelante, utilizaremos `\eqref{ecuacion}`.