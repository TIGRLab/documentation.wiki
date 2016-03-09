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

White Matter Analysis
=====================

This page documents how we're using Lauren O'Donnell's [whitematteranalysis](http://github.com/ljod/whitematteranalysis) tract clustering tool on our data. 

You should probably read the documents on her wiki to get started: 
http://github.com/ljod/whitematteranalysis/wiki

### Converting PickTracts group files to Model Hierarchies in a MRML file

That's a mouthful, but roughly the situation is this: 

1. The [PickTracts](https://github.com/ljod/whitematteranalysis/wiki/Installing-Pick-Tracts) Slicer module allows you to interactively select clusters from a MRML scene file and group them. 
2. Unfortunately, to run any statistics on these groups (e.g. find mean FA per tract) we need to have the groups of clusters represented using the Models plugin. 
3. The Models plugin *does not* let you group clusters interactively by pointing and clicking on the image. So that sucks. 

Solution: @pipitone has written a helpful script that takes a PickTracts group file, and MRML scene file, and spits out a MRML scene file with the groups represented as Model Hierarchies. 

The script is here online: 
https://github.com/pipitone/whitematteranalysis/blob/picktracts-converter/bin/picktracts_converter.py

To use it on the TIGR lab machines, you run: 
```bash
$ module load whitematteranalysis/latest
$ export PATH=$PATH:/projects/jp/whitematteranalysis/bin/
```

Run `picktracts_converter.py --help` for usage info.
