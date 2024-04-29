# [EnTAP](https://onlinelibrary.wiley.com/doi/full/10.1111/1755-0998.13106)

Using EnTAP, we will finalize our functional annotation pipeline.

See the [EnTAP Docs](https://entap.readthedocs.io/en/v0.8.1-beta/introduction.html) for more detail on the options used here.

Here, the file `proteins.fa` is equivalent to the `braker.aa` file from the [BRAKER results](braker.md). And the file passed to `--ini` is [this file](https://github.com/petertandy/tandy_EPP531_AGA/blob/074e8b575d6953ebac09228b63671eb7e0fca92a/Module-3%3A-Lab-4/entap_config_Oct2023.ini) that has been uploaded to this wiki for posterity.

``` bash
# create and enter a new folder for this analysis
mkdir entap
cd entap

# load dependencies
spack load diamond
spack load rsem
spack load interproscan
spack load transdecoder

/sphinx_local/software/EnTAP-1.0.0/bin/EnTAP --runP -i proteins.fa --ini /sphinx_local/software/EnTAP-1.0.0/entap_config_Oct2023.ini -d /sphinx_local/software/EnTAP-1.0.0/bin/uniprot_sprot.dmnd -t 5
```
