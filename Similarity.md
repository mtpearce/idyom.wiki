## Modelling musical similarity

This app uses IDyOM to estimate the dissimilarity between pairs of compositions using compression distance. Roughly speaking, one composition is used to train a model and the resulting model is then used to estimate how well it predicts another composition. If the second composition is well predicted by the first, then the two are treated as more similar.

For more information see:

> Pearce, M. T., & Müllensiefen, D. (2017). [Compression-based modelling of musical similarity.](https://doi.org/10.1080/09298215.2017.1305419) _Journal of New Music Research_.

The top-level function is <code>similarity:idyom-dissimilarity</code>. It has four required arguments. These are positional arguments and should be supplied in the following order:

* <code>dataset-ids-1</code>: a list of dataset ids designating the first set of compositions
* <code>dataset-ids-2</code>: a list of dataset ids designating the second set of compositions
* <code>target-viewpoints</code>: a list of basic viewpoints to predict
* <code>source-viewpoints</code>: a list of viewpoints used in prediction

Each composition in the first set is compared with each composition in the second set. The function returns a list of rows containing the composition ids, descriptions and similarity values. If <code>:output-path</code> is supplied, the same information is also written to a file.

Useful optional parameters are:

* <code>output-path</code>: a directory in which to write the output file
* <code>overwrite</code>: whether an existing output file should be overwritten (default <code>t</code>); if <code>nil</code>, an existing file is preserved
* <code>ltmo</code>, <code>stmo</code>: model options for the long- and short-term models
* <code>symmetric</code>: if <code>t</code> (the default), the distance is made symmetric by comparing the two directions and taking the larger value; if <code>nil</code>, only the first-to-second direction is used
* <code>normalised</code>: if <code>t</code>, a normalised compression distance is returned; if <code>nil</code> (the default), the unnormalised distance is returned

The following is an example:

This compares every composition in dataset 0 with every composition in dataset 1. The model predicts <code>cpitch</code> and uses the source viewpoints <code>cpintfref</code> and <code>cpint</code> in doing so.

```
CL-USER> (similarity:idyom-dissimilarity '(0) '(1) '(cpitch) '(cpintfref cpint))
```

The following example writes normalised symmetric distances to a file:

In this case, the same pair of datasets is compared, but the distances are normalised, made symmetric and written to <code>/tmp/</code>.

```
CL-USER> (similarity:idyom-dissimilarity '(0) '(1) '(cpitch) '(cpintfref cpint)
                                         :normalised t :symmetric t :output-path "/tmp/")
```
