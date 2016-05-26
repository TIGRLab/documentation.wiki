DTI (pre)processing is an opinionated process with many opinions on exactly what to do. Here are some ideas. 

## Preprocessing with FSL

Certainly look to the [FDT user guide](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT/UserGuide).

If you're using `eddy_correct` and `dtifit` to correct and generate your tensor, we have a simple script to do the appropriate steps for an image: [dtifit.sh](https://github.com/TIGRLab/datman/blob/master/assets/dtifit.sh)

### Rotate your bvecs? 

When you run `eddy_correct` on your image, you end up rotating your volumes to align them in some way. It's an open question as to whether you should also then rotate the associated bvecs. See [our discussion](https://github.com/TIGRLab/admin/issues/508) on the topics. FSL comes with a script to do this rotation based on the log files that `eddy_correct` makes: ` fdt_rotate_bvecs`.
