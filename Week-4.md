\documentclass{report}
\usepackage[utf8]{inputenc}
\usepackage{pgfplots}
\title{108-W4-P4-171REB077}
\author{Ints Dronka}
\date{February 2018}

\begin{document}

\maketitle{\Large Sigmoid funkcija \par}

The sigmoid function and its derivative is defined as follows:
$$ \sigma(x) = \frac{1}{1 + e^{-x}} $$
As represented in the following graph, it has small output changes in (0,1) when the input varies in $(\infty,-\infty)$. Mathematically, the function in continuous. A typical sigmoid function is represented in the following graph: \cite{keras}\newline

 

\begin{tikzpicture}
\begin{axis}
\addplot[color=blue]{(1)/(1 + exp(-x)};
\end{axis}
\end{tikzpicture}\newline

A neuron can use the sigmoid function for computing the nonlinear function $\sigma(z=wx+b)$. Note that, if  z = wx + b  is very large and positive, then ${e^(-z)\to 0}$, so ${\sigma(z)\to 1}$, while  z = wx + b if is very large and negative ${e^(-z)\to \infty}$ so  ${\sigma(z)\to 0}$. In other words, a neuron with sigmoid activation has a behaviour similar ton the perception, but the changes are gradual and output values, such as 0.5539 or 0.123191, are perfectly legitimate. In this sense, a sigmoid neuron can answer \textit{maybe}.\cite{keras}\newline\newline

Sigmoid functions derivative is defined as follows:

$$ \frac{d\sigma}{dx} = \frac{e^{-x}}{(1 + e^{-x})^2} $$

\begin{tikzpicture}
\begin{axis}
\addplot[color=red]{(exp(-x))/((1 + exp(-x))^2};
\end{axis}
\end{tikzpicture}\newline\newline


\Large{Links uz manu github(wiki) - }
\large{https://github.com/intsdronka/DMI/wiki}

\medskip
 
\begin{thebibliography}{9}
\bibitem{keras}
Antonio Gulli, Sujit Pal.
\textit{Deep learning with Keras}.
\end{thebibliography}
\end{document}