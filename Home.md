## Project setup
FeatureHouse's (FH) examples and case studies are in separate git repository. To get them also, run `git submodule init` and `git submodule update`.

After cloning the project, the only thing You need to adapt is the execution of the build.xml file in subproject fstgen.

![build.xml setup](http://s7.directupload.net/images/140304/cjrjuhch.png)

There are a couple of run scripts in [fstcomp](https://github.com/joliebig/featurehouse/tree/master/fstcomp/run_configurations) and [fstmerge](https://github.com/joliebig/featurehouse/tree/master/fstmerge/run_configurations) for convenience.


## Adding a new language
To add a new language to the FH framework, the following steps have to be performed:

1. Add an appropriate grammar (JavaCC) to the fstgen subproject (folder test). If You start with a new fresh grammar, there is a large number of examples already available ([Java](https://github.com/joliebig/featurehouse/blob/master/fstgen/test/java15_fst.gcide), [C](https://github.com/joliebig/featurehouse/blob/master/fstgen/test/capprox_fst.gcide), [Haskell](https://github.com/joliebig/featurehouse/blob/master/fstgen/test/haskell_fst.gcide), ...). 
2. To generate a parser from the grammar specification, extend the ant [build.xml](https://github.com/joliebig/featurehouse/blob/master/fstgen/test/build.xml) script with a new build target. The best way is to copy and edit one of the existing rules. Afterwards select the new build target from the context menu and run ant. To simplify grammar development, each grammar usually comes with a test (as part of the build process using ant or in the form of dedicated JUnit tests). We encourage developers of new languages to the FH framework to add test cases for the generated parsers. They will be checked automatically as part of continuous integration (see [travis-ci](https://travis-ci.org/joliebig/featurehouse) website).
3. Within the fstcomp (for language composition) and the fstmerge (for language merging), You need to add builder and printer classes for the new language. Finally, You need to register the new language in the [FSTGenProcessor](https://github.com/joliebig/featurehouse/blob/master/fstcomp/composer/FSTGenProcessor.java) class.

Good luck. In case of problems contact someone of us.