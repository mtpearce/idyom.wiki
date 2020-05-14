IDyOM (Information Dynamics of Music) is a system for constructing multiple-viewpoint, variable-order Markov models for predictive modelling of probabilistic structure in symbolic, sequential auditory domains such as music. IDyOM acquires information about a domain through statistical learning and generates conditional probability distributions representing the estimated likelihood of each event in a sequence, plus associated information-theoretic measures, given the preceding context and prior short- and long-term training of the model.

This wiki provide documentation for IDyOM users and developers.

## User documentation

The IDyOM documentation assumes a basic knowledge of [Common Lisp](http://www.gigamonkeys.com/book/), and familiarity with the system's purpose and underlying theory.  For more information, see [Pearce (2005)](http://webprojects.eecs.qmul.ac.uk/marcusp/papers/Pearce2005.pdf) (thesis.pdf in the distribution) and [other related publications](http://webprojects.eecs.qmul.ac.uk/marcusp/index.php?page=1).

* [[Installing and loading IDyOM and its prerequisites|Installation]]
* [[Database management]]
* [[Working with viewpoints|viewpoints]]
    - [[List of viewpoints|viewpoint-list]]
* [[Running IDyOM|idyom]]
    - [[IDyOM Output|output]]
* [[Troubleshooting|troubleshooting]]

## Developer documentation

This documentation is designed to help with the development of IDyOM.

* [[Code Architecture|code]]
* [[Development roadmap|roadmap]]
* Specific modules:
    - Viewpoints: [[Adding new viewpoints|adding-viewpoints]]
    - Interface to the [[ppm-star]] package
    - The [[resampling]] package
    - The [[viewpoint-selection]] package


