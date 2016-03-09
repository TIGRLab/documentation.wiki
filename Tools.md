Civet
=====
A freesurfer alternative.

+ [Atlas Labels](http://www.bic.mni.mcgill.ca/ServicesSoftware/VisualGuides)

ENIGMA DTI
==========

Improper Labels
---------------
via http://enigma.ini.usc.edu/protocols/dti-protocols/:

> **An important note **in the analysis is that the ROI labeled “IFO” is actually different that the same ROI under the most current FSL JHU Atlas label. This was different in the older JHU atlas used to create the template and make the protocols. Please note this will not play a role in ENIGMA-DTI GWAS as we will not be using this ROI for GWAS (it is very small) but it may be considered for disorder studies.

> If groups choose to use these measures for their own analysis, please be advised that this should be uncinate according to the current atlas. To avoid confusion, we will NOT switch the labels back, but we will keep this warning so you can carefully examine your data.

This shows up in the file ENIGMA_look_up_table.txt as:

45      IFO-R           Inferior fronto-occipital fasciculus right
46      IFO-L           Inferior fronto-occipital fasciculus left
47      UNC-R           Uncinate fasciculus right
48      UNC-L           Uncinate fasciculus left

whereas in the FSL JHU-labels.xml we have:

<label index="45" x="55" y="127" z="54">Uncinate fasciculus R</label>
<label index="46" x="123" y="125" z="58">Uncinate fasciculus L</label>
<label index="47" x="60" y="78" z="86">Tapetum R</label>
<label index="48" x="117" y="76" z="87">Tapetum L</label>

This means our enigma values as already computed are mislabeled. :-D
