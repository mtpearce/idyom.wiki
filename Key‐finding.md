## Estimating musical key

This app implements the Krumhansl-Schmuckler key-finding algorithm. It estimates the key of a composition by computing a duration-weighted pitch-class distribution and comparing that distribution with stored major and minor key profiles.

This can be useful for corpora imported into the database without key information (e.g., from MIDI files). The key can be estimated and recorded in the database before running IDyOM to allow tonal viewpoints to be used.

For an extension of IDyOM to estimate key via Bayesian inference see [Jackdaw](https://github.com/experiencedlisteners/jackdaw-tutorial/blob/master/3-complex-models.md#inferring-key). 

## Usage

Two top-level functions are provided:

* <code>key-finding:find-key</code>: estimate the key of a single composition
* <code>key-finding:find-keys</code>: estimate the keys of all compositions in a dataset and compare the estimates with the keys stored in the database

The function <code>key-finding:find-key</code> takes a <code>dataset-id</code> and a <code>composition-id</code>. These are positional arguments and should be supplied in that order. It returns a list of four values:

* <code>keysig</code>: the estimated key signature
* <code>mode</code>: <code>0</code> for major or <code>9</code> for minor
* <code>tonic</code>: the estimated tonic as a pitch class
* <code>coefficient</code>: the correlation coefficient for the best-fitting key profile

The optional <code>:method</code> parameter determines which set of key profiles is used. The default is <code>:temperley</code>. If a value other than <code>:temperley</code> is supplied, the Krumhansl-Kessler profiles are used.

The following is an example:

This estimates the key of composition 0 in dataset 0 and returns the estimated key signature, mode, tonic and correlation coefficient.

```
CL-USER> (key-finding:find-key 0 0)
```

The function <code>key-finding:find-keys</code> applies the same procedure to every composition in a dataset. It prints any compositions whose estimated key does not match the key stored in the database, and then prints an overall score.

Useful optional parameters are:

* <code>method</code>: the key profile set to use (default <code>:temperley</code>)
* <code>update-db?</code>: if <code>t</code>, update the key signature and mode stored in the database; if <code>nil</code> (the default), only report the estimates

For example:

This processes every composition in dataset 0 using the Temperley profiles, prints any disagreements with the stored keys, and then prints an overall score.

```
CL-USER> (key-finding:find-keys 0 :method :temperley)
```
