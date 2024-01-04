\begin{tabular}{lll}
\hline
       Name in Fortran & Name in Python & Details\\
%       &       & SCF              & Part &    Response           &  Part &       \\
%Name                       & Exchange functional      & $\alpha_1$             & $\alpha_1$ + $\beta_1$ & $\alpha_2$             & $\alpha_2$ + $\beta_2$   & Correlation functional                \\ 
\hline
\textbf{apply\_basis} &\textbf{oqp.apply\_basis} & Setting Up Basis Sets\\
\textbf{electric\_moments} & \textbf{oqp.electric\_moments} & Computing Electric Moments \\
\textbf{guess\_hcore} &\textbf{oqp.guess\_hcore} & Initial Guess with H core\\
\textbf{guess\_huckel} &\textbf{oqp.guess\_huckel} & Initial Guess with Huckel\\
\textbf{hf\_dft\_energy} &\textbf{oqp.hf\_dft\_energy} & SCF for both HF and DFT\\
\textbf{hf\_dft\_gradient} & \textbf{oqp.hf\_dft\_gradient} & Gradient for both HF and DFT\\
\textbf{tdhf\_energy} & \textbf{oqp.tdhf\_energy} & Energy of TDDFT\\
\textbf{tdhf\_grad} & \textbf{oqp.tdhf\_grad} & Gradient of TDDFT\\
\textbf{tdhf\_z\_vector} & \textbf{oqp.tdhf\_z\_vector} & Solving Z-Vector for TDDFT\\ 
\textbf{sf\_tdhf\_energy} & \textbf{oqp.sf\_tdhf\_energy} & Energy of SF-TDDFT\\
\textbf{sf\_grad} & \textbf{oqp.sf\_grad} & Gradient of SF-TDDFT\\
\textbf{sf\_tdhf\_z\_vector} & \textbf{oqp.sf\_tdhf\_z\_vector} & Solving Z-Vector for SF-TDDFT\\ 
\textbf{mrsf\_tdhf\_energy} & \textbf{oqp.mrsf\_tdhf\_energy} & Energy of MRSF-TDDFT\\
\textbf{mrsf\_grad} & \textbf{oqp.mrsf\_grad} & Gradient of MRSF-TDDFT\\
\textbf{mrsf\_tdhf\_z\_vector} & \textbf{oqp.mrsf\_tdhf\_z\_vector} & Solving Z-Vector for MRSF-TDDFT\\ 
\textbf{population\_analysis} & \textbf{oqp.population\_analysis} & Mulliken Population Analysis\\
\textbf{resp} & \textbf{oqp.resp} & Computing RESP Potentials\\
\chc{NAC and SOC Module???} & \\
%\\ \hline
\end{tabular}