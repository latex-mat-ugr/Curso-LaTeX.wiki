# Instalar TeXLive en Ubuntu o Debian

Podéis instalar directamente desde la línea de comandos con 

```bash
sudo apt-get install texlive
```

o bien si queréis sólo la instalación básica

```bash
sudo apt-get install texlive-base
```

Si queréis usar `babel` con la opción `spanish` debéis instalar también el paquete de español

```bash
sudo apt-get install texlive-lang-spanish
```

En cuanto a los editores, se aplica lo mismo prácticamente que en el caso de windows. 

Por defecto, ubuntu trae `gedit` y hay plugins para LaTeX. También es muy versátil el uso de `emacs` con `auctex`.