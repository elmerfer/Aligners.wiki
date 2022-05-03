It will install the STAR version compatible for the [ArribaR](https://github.com/elmerfer/ArribaR) gene fusion R platform member family as well as the Rsubread R package from Bioconductor. 
```
InstallAligners()
```
Both software will be installed in your machine and it will be available trhough this package.

Once installed, you will need to create the index for the stored genomes (see [GenomeDB](https://github.com/elmerfer/GenomeDB))
```
UpdateSTARindex()
UpdateRsubreadindex()
```
It should be done seperately since Rsubread may require more available memory space than STAR. If you only need to run STAR aligner, you may omit the second line and viceversa