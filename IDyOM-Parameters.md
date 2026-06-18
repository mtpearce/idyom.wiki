## <code>*idyom:idyom*</code> 

The top-level point of entry is <code>idyom:idyom</code>, which has three required arguments and a number of optional keyword arguments.

### Required parameters

* `dataset-id`: a dataset id, (an integer, e.g., 0)
* `target-viewpoints`: a list of basic viewpoints to predict, e.g. '(cpitch) or '(cpitch onset)
* `source-viewpoints`: a list of viewpoints to use in prediction, e.g. '((cpintfref cpint) ioi) to use two viewpoints: cpintfref linked with cpint and ioi; or '(cpintfref cpint ioi) to use three unlinked viewpoints: cpintfref, cpint, and ioi

**NB:** passing <code>:select</code> will trigger viewpoint selection (see further options below).

See the [[List of viewpoints]] for a description of the various viewpoints available in IDyOM.  

A simple call to IDyOM would be:

```
CL-USER> (idyom:idyom 18 '(cpitch) '(cpitch))
3.4519181
(3.7459166 3.7913148 3.5499783 3.2027783 3.5338237 3.4903128 3.4759412 2.8252819)
((3.586735 3.8160942 6.8622913 3.3496706 3.3494937 2.0084002 2.4969249 6.04035
  2.5135455 3.611938 5.617945 4.6973023 3.1194212 4.153834 2.328312 2.863982
  3.5802953 2.198141 4.9777308)
 (3.7181098 6.350471 4.8110385 4.712717 3.4230165 3.5964172 1.7951053 1.3934463
  5.252618 3.8527348 3.8151293 1.9286131 6.499048 4.1175685 1.8474439
  3.5475667)
 (4.031454 2.9693763 4.0899825 2.9261 1.24961 4.785756 2.1267474 2.8533628
  3.0932114 4.859682 3.4375515 3.6497543 5.485611 5.512378 3.1457896 2.5832813)
 (3.8783064 4.2615805 3.4476812 3.516016 3.12956 3.3235698 2.8970401 4.3073235
  3.7609475 2.2025976 3.6883376 2.3482933 1.623888 1.1030108 3.648819
  4.1074767)
 (3.8407595 4.2985744 4.4947147 4.7583337 4.5309863 3.1522655 3.7750213
  5.0408797 3.7760868 3.78026 2.1053405 4.7487717 3.6750562 3.6836185 1.5774668
  4.2355194 2.109648 2.879462 1.1504707 2.2890074 4.3080635)
 (3.7692716 3.8107364 4.005191 2.9590254 1.5087044 1.722277 4.741388 4.64542
  1.9565314 4.9309998 4.805511 3.6190488 3.2736812 1.834998 3.5858262 5.5998607
  3.7004514 2.1804154 1.924814 4.200107 4.5223045)
 (3.8725564 4.1996803 3.89821 3.8978398 2.9178553 1.5882304 1.413055 2.2741494
  3.9745965 3.4585989 7.8948627 2.3402674 2.172695 6.2782865 3.0781124
  1.6451169 1.7057719 5.9570546)
 (3.9283562 1.877443 2.0237117 4.214842 4.316505 2.8062139 2.4793828 2.6004548
  5.554006 2.514725 1.8137112 1.560705 2.7592404 2.4539397 3.0249727 1.2541932
  1.048938 1.128769 6.32025))
```

This predicts the pitch values in dataset 18 (containing 8 short melodies), based on previous pitches (i.e., the target and source viewpoints are both <code>cpitch</code>). IDyOM computes the information content (IC) for each note, and by default returns three values: the first is a mean note IC for the whole dataset, the second a list of mean ICs for the individual compositions, the third is a list of lists containing the IC values for each note in each composition. The <code>:detail</code> parameter controls the detail of the output, while the <code>:output-path</code> parameter allows the user to generate a spreadsheet containing detailed model output (see below for further details).

### Statistical modelling parameters

See [Pearce (2005, chapter 6)](http://webprojects.eecs.qmul.ac.uk/marcusp/papers/Pearce2005.pdf) for further description and explanation of these parameters.

* `models`: the type of IDyOM model to use.  Options are:
    - `:stm` - short-term model only, trained on the current composition.
    - `:ltm` - long-term model only, trained on the pretraining and resampling training data.
    - `:ltm+` - the long-term model, with additional incremental training on the test set;
    - `:both` - a combination of :stm and :ltm;
    - `:both+` -  a combination of :stm and :ltm+ (this is the default).

The LTM and STM can be configured using the `ltmo` and `stmo` parameters.  These accept a property list with the following properties - the defaults are used if a property is omitted or no parameter list is supplied:

* `:order-bound`: an integer indicating the bound on the order of the model, i.e. the number of past events used by the model.  The default is `nil`, no bound.
* `:mixtures`: whether to use mixtures for the model. (Default `t`).
* `:update-exclusion`: whether to use update exclusion. (LTM default `nil`, STM default `t`.)
* `:escape`: the model's escape method.  One of `:a :b :c :d :x`.  (LTM default `:c`, STM default `:x`.)

For example, the following command would combine the STM and LTM, without incremental training for the latter and an STM order bound of 4:

```
CL-USER> (idyom:idyom 1 '(cpitch) '(cpitch) :models :both :stmo '(:order-bound 4))
```

### Training parameters

When using IDyOM to estimate note IC for a given dataset, the long-term models can be trained on other datasets (pretraining) and/or on the current dataset, i.e. via resampling (cross-validation).  In the latter case, the dataset is partitioned into a training set (used to train the LTMs) and a test set (for which note IC is computed).  This split is called a fold, and the modelling process can be repeated with a number of different folds in order to model the entire dataset.

* `pretraining-ids`: a list of dataset ids used to pretrain the long-term models (done before resampling). Note that if pretraining-ids are supplied for an STM (i.e., <code> :models :stm</code>) the pretraining datasets are used to set the viewpoint domains (alphabet) for the models although not for training the models themselves (because they are short-term models).
* `k`: the number of resampling (cross-validation) folds to use.  The default value is 10.
    - `1` = no resampling, but also no training set unless the models are pretrained; 
    - `:full` = as many folds as there are compositions in the dataset
* `resampling-indices`: a list of numbers designating which resampling folds to use, i.e. a subset of `[0, 1, ..., k - 1]`.  By default, all folds are used.

**NB:** cross-validation only applies to the dataset being analysed (i.e., the one specified by the <code>dataset-id</code> argument). If a value of k=1 is supplied, the long-term models are not trained, unless a pretraining set is used.

### Texture parameters

The <code>texture</code> parameter determines whether IDyOM models a monophonic melody or a sequence of harmonic slices.

* `texture`: one of `:melody` or `:harmony`. The default is `:melody`.
   - `:melody` extracts a melody (using the Skyline algorithm if necessary)
   - `:harmony` extracts a sequence of harmonic slices using full expansion
* `voices`: a list of voice numbers to use. If this is `nil` (the default), IDyOM extracts the melody corresponding to the voice of the first event when <code>:texture :melody</code> is used, or uses all voices when <code>:texture :harmony</code> is used.

For example, the following command models harmony rather than melody:

```
CL-USER> (idyom:idyom 0 '(h-cpitch) '(root-pc pc-set) :texture :harmony)
```

See the [[List of viewpoints]] for the harmony viewpoints that are available with <code>:texture :harmony</code>.

### Viewpoint selection parameters

Instead of specifying the source viewpoints directly, IDyOM will undergo automatic viewpoint selection when the source viewpoint supplied is <code>:select</code>. This triggers a hill-climbing procedure that identifies the combination of source viewpoints which minimizes the mean information content of the specified dataset. The following parameters only have an effect when the source viewpoint supplied is <code>:select</code>. 

* `basis`: Identifies a set of viewpoints to be used in viewpoint selection, i.e. it will attempt to find the 'best' viewpoint system combining these, including by linking them. If :basis is excluded, the default (:auto) basis set is used. The parameter can be a list or one of the following keywords:
   - `:pitch-full` - The basis is a list of viewpoints useful for predicting pitch in Western music: cpitch, cpitch-class, tessitura, cpint, cpint-size, cpcint, cpcint-size, contour, newcontour, cpintfip, cpintfref, inscale.
   - `:pitch-short` - A shorter version of the above: cpitch, cpint, contour, cpintfref.
   - `:bioi` - For predicting Inter-Onset Interval (IOI): bioi, bioi-ratio, bioi-contour.
   - `:onset` - For predicting onset: onset, ioi, ioi-ratio, ioi-contour, metaccent
   - `:auto` - the basis is chosen to be the set of viewpoints that are defined in terms of one or more of the target viewpoints.  This is the default.
* `dp`: the number of decimal places to use when comparing information contents in viewpoint selection.  Full floating point precision is used if this is `nil` (the default)
* `max-links`: the maximum number of links to use when creating linked viewpoints in viewpoint selection.  The default is 2. It should not be lower than 2. 
* `min-links`: the minimum number of links to use when creating linked viewpoints in viewpoint selection.  The default is 2. It should not be lower than 2 (e.g., :max-links 3 :min-links 3 would consider only links of three viewpoints, no more and no less). 
* `viewpoint-selection-output`: a filepath to write output for every viewpoint system considered during viewpoint selection. The default is nil meaning that no files are written.

### Output parameters

* <code>output-path</code>: a string indicating a directory in which to write the output 
   - see [[IDyOM output]] for an explanation of the output files
   - if a value of <code>nil</code> is given, information content (IC) is written to the console (see example below)
* <code>detail</code>: an integer which determines how the information content is averaged in the output: 
   - 1: averaged over the entire dataset 
   - 2: and also averaged over each composition 
   - 3: and also with raw IC values for each event in each composition
* <code>overwrite</code>: whether to overwrite an existing output file if it exists. Default is not to overwrite (<code>nil</code>), pass 
<code>t</code> to overwrite output files.

* <code>separator</code>: a string defining the character to use for delimiting columns in the output file (default is " ", use "," for CSV)

### Caching parameters

* <code>use-resampling-set-cache?</code> a Boolean (t/nil) to specify whether to cache resampling sets
    - default: t (so that the random division of the dataset into k-folds is stored and reused)
* <code>use-ltms-cache?</code> a Boolean (t/nil) controlling whether long-term models are stored and reused
    - default: t
