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