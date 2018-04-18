\documentclass{beamer}
\usepackage[utf8]{inputenc}
\usepackage{pgfplots}
\usepackage{lipsum}

\title{108-W5-P4-171REB077}
\author{Ints Dronka }
\date{February 2018}
\setbeamersize{text margin left=15pt,text margin right=10pt}

\begin{document}

\begin{frame}{Sigmoid function}
The sigmoid function and its derivative is defined as follows:
$$ \sigma(x) = \frac{1}{1 + e^{-x}} $$
$$ \frac{d\sigma}{dx} = \frac{e^{-x}}{(1 + e^{-x})^2} $$
As represented in the following graph, it has small output changes in (0,1) when the input varies in $(\infty,-\infty)$. Mathematically, the function in continuous. A typical sigmoid function is represented in the following graph:
\end{frame}


\setbeamertemplate{footline}{
    \vspace{0.5cm}
}
\begin{frame}
\begin{tikzpicture}
\begin{axis}
\addplot[color=blue]{(1)/(1 + exp(-x)};
\addplot[color=red]{(exp(-x))/((1 + exp(-x))^2};
\end{axis}
\end{tikzpicture}


A neuron can use the sigmoid function for computing the nonlinear function $\sigma(z=wx+b)$. Note that, if  z = wx + b  is very large and positive, then ${e^(-z)\to 0}$, so ${\sigma(z)\to 1}$, while  z = wx + b if is very large and negative ${e^(-z)\to \infty}$ so  ${\sigma(z)\to 0}$.
\end{frame}

\begin{frame}
In other words, a neuron with sigmoid activation has a behaviour similar ton the perception, but the changes are gradual and output values, such as 0.5539 or 0.123191, are perfectly legitimate. In this sense, a sigmoid neuron can answer \textit{maybe}\cite{keras}
\end{frame}

\begin{frame}{ReLU function}
The sigmoid is not the only kind of smooth activation function used for neural networks. Recently, a very simple function called \textbf{rectified linear unit (ReLU)} became very popular because it generates very good experimental results. A ReLU is simply defined as $ f(x) =max(0,x)$, and the nonlinear function is represented in the following graph. As you can see in the following graph, the function is zero for negative values, and it grows linearly for positive values:\cite{keras}
\end{frame}

\begin{frame}
\begin{tikzpicture}
\begin{axis}[
    domain=-3:5,
    ]
\addplot+[mark=none,red,domain=-3:0] {0};
\addplot+[mark=none,red,domain=0:5] {x};
\end{axis}
\end{tikzpicture}
\end{frame}

\begin{frame}
\begin{thebibliography}{9}
\bibitem{keras}
Antonio Gulli, Sujit Pal.
\textit{Deep learning with Keras}.
\end{thebibliography}
\end{frame}

\end{document}