# Classify your container

Singularity python provides functions for comparing your container to other containers, and deriving lists of content. If you are looking for more robust similarity metrics, see <a href="/singularity-python/reproducibility">reproducibility metrics</a>

## Get software tags
We provide an example within python at [classify_image/derive_tags.py](classify_image/derive_tags.py). If you do this programatically, you can change the folder(s) that are included, meaning that you could get a custom list of software (eg, libraries in `lib`, or python packages in `site-packages`).

See [more examples](https://github.com/singularityware/singularity-python/tree/master/examples/classify/classify_image)