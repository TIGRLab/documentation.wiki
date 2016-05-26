DTI (pre)processing is an opinionated process with many opinions on exactly what to do. Here are some ideas. 

## Preprocessing with FSL

Certainly look to the [FDT user guide](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT/UserGuide).

### Rotate your bvecs? 

When you run `eddy_correct` on your image, you end up rotating your volumes to align them in some way. It's an open question as to whether you should also then rotate the associated bvecs. See [our discussion](https://github.com/TIGRLab/admin/issues/508) on the topics.

