* Do not leave new line between end of proof and `\end{proof}`.
* Include appropriate punctuation at the end of display equations.
* Make sure the text makes sense without the parenthetical equation numbers, e.g. 
  * "By (17) we have..." (bad)
  * "By equation (17) we have..." (good)
  * "By the inequality (17) we have..." (better) 
  * "By the conditional Markov inequality (17) we have..." (best)
* Use macros for mathematical notation, like `\R` for `\mathbb R` or `\convdp` for `\overset{d,p} \longrightarrow`
* Use `\citet{}` for citations that are not parenthetical and `\citep{}` for citations that are parenthetical.
* Avoid using `$$...$$` for equations, as it does not allow adding a label. Use `\begin{equation*}...\end{equation*}` instead.
* Use the `~` to avoid hanging theorem numbers, e.g. `Theorem~\ref{thm:clt}` rather than `Theorem \ref{thm:clt}`
* Use `\equiv` instead of `=` for equalities that follow from definitions rather than from derivations.
* Follow standard rules of grammar, punctuation, capitalization, and so on. 
* All references should be given via citation commands, as opposed to written in text like "Van der Vaart's book"