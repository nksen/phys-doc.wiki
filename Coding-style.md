Coding style should be uniform through the document in order to enable multiple users to make changes easily. 

## General formatting
Each sentence should start on a new line with the space occurring at the start of the new line so that mistakes are visible and avoided. If a new paragraph is required the command `\par`should be used.  
All new environments (`\begin{...}....\end{...}`) should be separated from the main body by a blank line that has been commented out. This includes before _and_ after the environment and applies to unlabelled out-of-line math mode. Similarly, (sub(sub))sections should be separated from the main body by one (for subsubsections), two (for subsections) or three (for sections) commented-out blank lines. Comments should be used where appropriate to labeql more complex and less easily understood sections of code, however it is unlikely that this will occur except in particular circumstances.  
### Labels and Cross-referencing
Due to the structure of the document, it is possible to refer to labelled items from different chapters. As a result, label names should be verbose and descriptive. The label should be structured as follows: `\label{[environment type]:[chapter]:[description]}` e.g `\label{fig:AP:planck_function}` would refer to a figure in the _Astrophysical Processes_ chapter that shows the Planck function.  
_Be aware that labels MUST NOT contain numbers._


## M``athematics
The preferred environments for inline and out-of-line math are `\( ... \)` and `\[ ... \]` respectively. Labelled equations should use the `\begin{equation}` or `\begin{align}` environments. Individual labels in the align environment can be suppressed using the `\nonumber` command next to the lines for which the label should be suppressed. Where possible the `physics` package commands should be used. Documentation for this package can be found [here](https://mirror.hmc.edu/ctan/macros/latex/contrib/physics/physics.pdf).