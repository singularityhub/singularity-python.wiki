# Classify your container

Singularity python provides functions for comparing your container to other containers, and deriving lists of content. Examples are [provided](https://github.com/singularityhub/singularity-python/tree/master/examples/reproducibility).

## Get software tags
We provide an example within python to [derive tags](https://github.com/singularityhub/singularity-python/blob/master/examples/classify/classify_image/derive_tags.py). If you do this programatically, you can change the folder(s) that are included, meaning that you could get a custom list of software (eg, libraries in `lib`, or python packages in `site-packages`).

See [more examples here](https://github.com/singularityware/singularity-python/tree/master/examples/). If you have an idea for an analysis please don't hesitate to open an issue.