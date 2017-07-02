The majority of typesetting and formatting is handled by the parent documents, however here I will detail a few minor formatting pointers.  

## Main Body
* Chapter titles should use capitalisation appropriately, for example "Properties of Matter". However, (sub)sections should _only_ capitalise the first letter.  

* If a particular word is to be emphasised, the `\emph{}` command should be used rather than `\textit{}`- which should be reserved for specifically italic text. If chapters are referred to by title, they should be written using the 'teletype' `\texttt{}` command. Also, `\textbf{}` should be used for software names/programming languages.  

* Care should be taken in LaTeX to use
     ` ... '
for inverted commas rather than 
     ' ... '
(the same applies for quotation marks - 
     `` ... '').

## Mathematics
* For calligraphic (curly) font symbols (e.g Mach number, Lagrangian, Finesse), the `\mathcal{}` command should be used.

* In inline math mode, the `\flatfrac{}` command should be used for fractions rather than simply `/`.

* Any mathematical quantities that are expressed in the text should be written in inline math mode e.g "`force, \(F\)`" as the font is automatically adjusted.