# Tips for Reproducible Research

[Go to Erin's Lab meeting slide for on this topic](https://docs.google.com/presentation/d/1XhfGayWVvSP9IfOl-6UOyYEhznlx286NkwuP1sxTjBU/edit?usp=sharing)

## here are some links to useful tutorial sites on the topic

### Using Git

Jenny Bryan's Happy Git with R book is a super comprehensive book (still in draft more) that details how to use git for an R analysis project using the helper tools in rstudio. ([find it here](http://happygitwithr.com/))

For organising a python based analysis project. Check out this repo for tips ()

## Linking files

One way to cut down on the size of use of hard disk space, and to keep a nicer record of where your data is coming from is to create symbolic links instead of copying files. Here's some extra information on how to do that.

* this [Youtube video](https://www.youtube.com/watch?v=va4CedGgGo8)
* this [online tutorial](https://www.nixtutor.com/freebsd/understanding-symbolic-links/)
* `lndir` ([man page here](https://linux.die.net/man/1/lndir)) will let you create a "shadow" directory tree made entirely of symbolic links

## BIDS and BIDS apps

These papers do an excellent job of explaining the motivation behind these and how to use them.

* Gorgolewski, Krzysztof J., Tibor Auer, Vince D. Calhoun, R. Cameron Craddock, Samir Das, Eugene P. Duff, Guillaume Flandin, et al. 2016. “The Brain Imaging Data Structure, a Format for Organizing and Describing Outputs of Neuroimaging Experiments.” *Scientific Data* 3 (June):160044. [i.e. The BIDS paper](https://www.nature.com/articles/sdata201644)
* [The BIDS app paper]

For the current versions of the BIDS specification files see [http://bids.neuroimaging.io/].