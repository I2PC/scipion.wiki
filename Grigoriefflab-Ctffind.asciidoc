image::https://github.com/biocompwebs/scipion/wiki/images/scipion_logo.gif[Scipion Logo, width=300]
***

[[grigoriefflab---ctffind]]
grigoriefflab - ctffind
-----------------------

With this protocol you can estimate the CTF for a set of micrograph
using http://grigoriefflab.janelia.org/ctf[ctffind], either with version
3 or 4. The latest is almost 10 times faster. This protocol estimate the
PSD (Power Spectral Density) of the micrographs and the parameters of
the CTF (defocus U, defocus V, defocus angle, etc).

[[form-and-parameters]]
Form and parameters
^^^^^^^^^^^^^^^^^^^

<img alt="ctffind form"
src="https://raw.githubusercontent.com/biocompwebs/scipion-doc/master/tutorial_betagal/images/06.CTFFind.png"
width="500" />

To estimate the CTF you will need to select first the **Input
micrographs**, that can be any `SetOfMicrographs` produced in previous
steps. Then you can select the frequency region to be analyzed and if
you want to ctfffind 3 or 4. The limiting frequencies must be such that
all zeros of the PSD are contained within those frequencies. There is a
wizard, shown in the following figure that helps in choosing those
frequencies.

<img alt="ctffind wizard"
src="https://raw.githubusercontent.com/biocompwebs/scipion-doc/ca680c0f3c820f3ed7ff6ce89b7a52c0ecff4aa4/tutorial_betagal/images/07.CTFWizard.png"
width="500" />

[[analyzing-the-results]]
Analyzing the results
^^^^^^^^^^^^^^^^^^^^^

The CTFs of good micrographs typically have multiple concentric rings.
Bad micrographs may lack rings or have very few rings that hardly extend
from the image center. A reason to discard micrographs may be the
presence of strongly asymmetric rings (astigmatism) or rings that fade
in a particular direction (drift).

When the protocol is finished you may click on the *Analyze Results*
button to show the list of micrographs and their PSD as shown in the
following figure:

<img alt="ctffind results"
src="https://raw.githubusercontent.com/biocompwebs/scipion-doc/ca680c0f3c820f3ed7ff6ce89b7a52c0ecff4aa4/tutorial_betagal/images/08.CTFResult.png"
width="700" />

To discard micrographs with bad CTFs you may click with the mouse right
button and press__Disable__. Once you finish the selection, press on the
*+Micrographs* button to create a subset of micrographs with only the
enabled ones.

Sometimes the CTF estimation algorithm may fail to find the rings even
if they can be seen by eye. If this is the case, you may help the
algorithm to find the rings by clicking on the image with the mouse
right-button and choosing _Recalculate CTF_ on the menu that appears. A
graphical interface will help you to correctly identify the CTF. You
must provide the first CTF zero and the search range, and then press OK.
When you finish, press the *Recalculate CTFs* button.

In the case of ctffind4, t is also possible to analyze the CTF fitting
by right-click on a micrograph row and selecting the _Display CTF
fitting_ option. A plot should appears with the 1D profiles calculated
by ctffind4. This is an interactive plot that can be zoomed to specific
regions among other things.

<img alt="ctffind fitting"
src="https://raw.githubusercontent.com/biocompwebs/scipion-doc/ca680c0f3c820f3ed7ff6ce89b7a52c0ecff4aa4/tutorial_betagal/images/10.CTFFitting.png"
width="500" />

[[advanced-parameters]]
Advanced parameters
^^^^^^^^^^^^^^^^^^^

<img alt="ctffind form"
src="https://raw.githubusercontent.com/biocompwebs/scipion-doc/master/tutorial_betagal/images/06.CTFFindAdvanced.png"
width="500" />
