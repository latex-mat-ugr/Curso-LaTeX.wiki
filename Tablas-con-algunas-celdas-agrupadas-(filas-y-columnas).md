Vamos a poner un ejemplo en el que tengamos varias celdas agrupadas, tanto en horizontal como en vertical. Además la primera celda (1,1) no tendrá borde superior ni izquierdo.

![Tabla](https://github.com/pedritomelenas/Curso-LaTeX-AMAT/blob/master/Imagenes/fig-tabla.png)

Usamos el paquete `multirow`
El código es el siguiente

```
\usepackage{multirow}

\begin{tabular}{|c|c|c|}
    \cline{2-3}
    \multicolumn{1}{c|}{} & \textbf{primer paso} & \textbf{segundo paso} \\ \hline
    \multirow{5}{*}{\textbf{intentos}} & caso A1 &  caso A2 \\ \cline{2-3}
                        &  \multicolumn{2}{c|}{caso B}   \\ \cline{2-3}
                        &  caso C1   &  caso C2  \\ \cline{2-3}
                        &  caso D1  &  caso D2  \\ \cline{2-3}
			& caso E1 &  caso E2 \\ \hline	
\end{tabular}
```
