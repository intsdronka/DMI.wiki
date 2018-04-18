\documentclass{beamer}
\usepackage[utf8]{inputenc}
\usepackage{circuitikz}


\setbeamersize{text margin left=15pt,text margin right=10pt}
\title{108-W6-P1}
\author{Ints Dronka }
\date{March 2018}

\begin{document}

\maketitle
\setbeamertemplate{footline}{
    \vspace{0.5cm}
}
\begin{frame}{Frame Title}
    

\begin{tabular}{|p{2cm}|p{2cm}|}
\hline
$x$ & $y$ \\\hline
$1$ & $2$ \\\hline
$2$ & $4$ \\\hline
$3$ & $9$ \\\hline
$\cdots$ & $\cdots$ \\\hline
$99$ & $9801$ \\\hline
\end{tabular}
\end{frame}
\begin{frame}
$$-1\cdot i_1+1\cdot i_2+0\cdot i_2-1\cdot i_S_2=0$$
$$0\cdot i_1+0\cdot i_2+1\cdot i_3+1\cdot i_S2=i_S$$
$$-1\cdot(i_1\cdot R_1)+1\cdot(i_2\cdot R_2) +0 +0 =U_S $$
$$ 0\cdot R_1+1\cdot(i_2\cdot R_2) +1\cdot(i_3\cdot R_3) +0 =U_S_2 $$;
\end{frame}
\begin{frame}
\begin{circuitikz}
\draw
(0,3) to [american voltage source,l_ = $U_s$] (0,0)
(0,3) to [european resistor, l=$R_1$] (3,3)
(3,3) to [european resistor, l_ =$R_2$] (3,0)
(3,3) to [american voltage source, l= $U_s_2$] (6,3)
(6,3) to [european resistor, l=$R_3$] (6,0)
(0,0) to [] (6,0)
(3,0) to [american current source, l_ =$i_s$] (6,3);
\end{circuitikz}
\end{frame}
\end{document}