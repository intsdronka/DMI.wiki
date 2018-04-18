\documentclass[12pt]{article}
\usepackage[utf8]{inputenc}
\usepackage{tikz}
\usetikzlibrary{patterns}

\usepackage[document]{ragged2e}
\usepackage{microtype}
 \usepackage{vwcol}  
\usepackage{geometry}
 \geometry{
 a4paper,
 total={180mm,257mm},
 left=20mm,
 top=20mm,
 }
\usetikzlibrary{datavisualization.formats.functions}
\usetikzlibrary{hobby}
\usepackage[english]{babel}
\usepackage[document]{ragged2e}
\usepackage{multicol}
\begin{document}
\begin{multicols}{2}
    \begin{tikzpicture}[use Hobby shortcut,closed=true]
        \draw  plot[smooth, tension=.10] coordinates {(-1,3) (0,3.2) (1.8,3.2) (2.4,2.9) (3.1,2) (2.6,1) (0.3,1.9) (-1.8,1) (-2,2) (-1,3)};
        \draw (-1.4,2) .. controls (0,3.2) and (2.5,1.8) .. (2.6,1.4);
        \foreach \Point/\PointLabel in {(2.6,1.5)/y}
        \draw [fill=black] (2.6,1.5) circle (1.5pt) node[above right] {$\PointLabel$};
        \foreach \Point/\PointLabel in {(-1.4,2)/x}
        \draw [fill=black] (-1.4,2) circle (1.5pt) node[above left] {$\PointLabel$};
    \end{tikzpicture}\newline
    \textit{Figure 1.27. Arc-wise connectedness.}
    \begin{multicols}{2}
   
     \begin{tikzpicture}[use Hobby shortcut,closed=true]
        \draw  plot[smooth, tension=.9] coordinates {(-1,3) (0,3.2) (1.8,3.2) (2.4,2.9) (3.1,2) (2.6,1) (-1.8,1) (-2,2) (-1,3)};
    
        \draw (0.1,2) ellipse (20pt and 20pt);
    \end{tikzpicture}
    (a) simply connected
    \begin{tikzpicture}[use Hobby shortcut,closed=true]
        \draw  plot[smooth, tension=.9] coordinates {(-1,3) (0,3.2) (1.8,3.2) (2.4,2.9) (3.1,2) (2.6,1) (0.3,1.2) (-1.8,1) (-2,2) (-1,3)};
    \end{tikzpicture}
    (b) not simply conected
    \end{multicols}
    \textit{Figure 1.28.   The notion of simply con-\newline nected and non-simply connected sets.}
\end{multicols}
\begin{flushleft}
(v) The half-open interval [a,b] is neither open nor closed. It is however bounded and relativly compact.\paragraph{}
\textit{Example 2}(X=\textbf{R}$^2$): Let r>0. We set $$M := {(\Xi _1,\Xi_2) \in \textbf{R}^2 |\Xi^2_1 + \Xi^2_2 < r^2}.$$
Then M is the interior of a circle of radius r centered at the origin  (Figure 1.29(a)). \newline
One may check that the boundary and closure are given as follows:
$$\partial M = {(\Xi _1,\Xi_2) \in \textbf{R}^2 |\Xi^2_1 + \Xi^2_2 = r^2},$$
$$\overline{M} = {(\Xi _1,\Xi_2) \in \textbf{R}^2 |\Xi^2_1 + \Xi^2_2 \leq r^2}$$

\begin{multicols}{2}
    
(see Figure 1.29(b)).\newline
(i) The set M is open, bounded,arc-wise connected, simply connected and relatively compact.\newline
(ii) The set M is simply connected domain.\newline
(iii) The set Mis neither closed nor compact.\newline
(iv) The set $\overline{M}$ is closed, bounded, compact, arc-wise connected and simply connected.\newline
(v) The boundary $\partial M$ is closed, bounded, compact, and arc-wise connected, but not simply connected.\newline

\begin{multicols}{2}
\begin{tikzpicture}
\draw[thick,->] (-1.5,0) -- (1.5,0) node[anchor=north west] {$\Xi_1$};
\draw[thick,->] (0,-1.5) -- (0,1.5) node[anchor=south east] {$\Xi_2$};
\draw[dashed] (0,0) circle (1cm);
\foreach \Point/\PointLabel in {(2.6,1.5)/r}
 \draw [fill=black] (1,0) circle (1.5pt) node[above right] {$\PointLabel$};
\end{tikzpicture}
\centering(a) open circle M
\begin{tikzpicture}
\draw[thick,->] (-1.5,0) -- (1.5,0) node[anchor=north west] {$\Xi_1$};
\draw[thick,->] (0,-1.5) -- (0,1.5) node[anchor=south east] {$\Xi_2$};
\draw (0,0) circle (1cm);
\foreach \Point/\PointLabel in {(2.6,1.5)/r}
 \draw [fill=black] (1,0) circle (1.5pt) node[above right] {$\PointLabel$};
\fill[pattern=horizontal lines] (0,0) circle (1cm);
\end{tikzpicture}
\centering(b) $\overline{M} = M \cup \partial M$
\end{multicols}
\centering\textit{Figure 1.29.}
\end{multicols}

Example 3 (unit circle): The set R is unbounded with respect to the classical distance function, hence not compact (cf. Example 1 in 1.3.2.1).\newline
On the other hand, the metric space$ \textbf{R} \cup (\pm \infty) $ introduced in Example 4 of 1.3.2.1 is bounded and compact. This is the fact that one can handle finite and infinite limits in a uniform manner.\newline
The nations introduced above can be generalized to metric and topoligical spaces (see [212]).\paragraph{}

\section{1.3.3 Functions of several variables}
 Most of the functions which occur in application depend on more than one variable, for example space and time coordinates. We abbriviate this by writing $y=f(x)$ with $x=(\Xi_1,...,\Xi_N)$, where all $ \Xi_j$ are real variables.

\end{flushleft}
\end{document}