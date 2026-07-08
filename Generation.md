## Generating melodies

This app generates new melodies using an IDyOM model trained on a dataset. A composition in the dataset is selected as a base sequence, the remaining compositions are used for training, and new notes are sampled so that the resulting melody is probable under the model.

The top-level function is <code>generation:idyom-generation</code>. It has four required arguments. These are positional arguments and should be supplied in the following order:

* <code>dataset-id</code>: the dataset containing the training material
* <code>base-id</code>: the composition id of the base melody used in generation
* <code>basic-attributes</code>: a list of basic attributes to generate
* <code>attributes</code>: a list of viewpoints used in prediction

The generation method is controlled by the <code>:method</code> parameter. The current options are:

* <code>:metropolis</code>: use Metropolis-Hastings sampling to alter notes in the base melody
* <code>:gibbs</code>: use Gibbs sampling
* <code>:random</code>: generate a melody by sampling directly from the predictive distributions

Useful optional parameters are:

* <code>models</code>: the model configuration to use (default <code>:both+</code>)
* <code>method</code>: the generation method (default <code>:metropolis</code>); use <code>:gibbs</code> for Gibbs sampling or <code>:random</code> for direct sampling from the predictive distributions
* <code>context-length</code>: the number of initial events to preserve; if <code>nil</code>, the method's default behaviour is used
* <code>iterations</code>: the number of sampling iterations
* <code>events</code>: for Metropolis sampling, stop when the specified proportion of events has changed
* <code>position</code>: for Metropolis sampling, choose events <code>:forward</code>, <code>:backward</code> or <code>:random</code>
* <code>pretraining-ids</code>: additional datasets used for pretraining
* <code>random-state</code>: a random state for replicable output
* <code>threshold</code>: restrict sampling to events above a given probability threshold; if <code>:max</code> is used, the most probable event is always chosen; if <code>nil</code> (the default), the full distribution is used
* <code>use-ltms-cache?</code>: whether to reuse cached long-term models; the default is <code>t</code>
* <code>output-path</code>: if supplied, export the generated melody as a MIDI file; if <code>nil</code>, return the generated sequence
* <code>output-filename</code>: the filename to use when exporting MIDI

If <code>output-path</code> is <code>nil</code>, the function returns the generated sequence. Otherwise it writes a MIDI file.

The following is an example:

This uses dataset 0, takes composition 0 as the base melody, generates the basic attribute <code>cpitch</code>, and predicts it using the source viewpoints <code>cpintfref</code> and <code>cpint</code>. The method is Metropolis-Hastings sampling with 100 iterations.

```
CL-USER> (generation:idyom-generation 0 0 '(cpitch) '(cpintfref cpint)
                                      :method :metropolis :iterations 100)
```

The following example writes the generated melody to a MIDI file:

This uses the same dataset, base composition and viewpoints, but switches to the <code>:random</code> method and writes the resulting melody as <code>idyom-generation.mid</code> in <code>/tmp/</code>.

```
CL-USER> (generation:idyom-generation 0 0 '(cpitch) '(cpintfref cpint)
                                      :method :random :output-path "/tmp/"
                                      :output-filename "idyom-generation.mid")
```
