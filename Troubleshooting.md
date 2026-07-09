## Editing text files

If you use a text editor like Textedit (on MacOS) to edit lisp code (e.g., in the <code>.sbclrc</code> or <code>.emacs</code> files), it can insert non-ascii characters for things like curved quotation marks (smart quotes) which won't work. This is one reason (of many) to use Emacs as an editor. You never know, you might find you like it! (Vim, nano, ed etc. will serve equally well depending on personal preference.)

## Using SBCL within Emacs

SBCL can be used in a terminal window (simply type 'sbcl') but programming this way is tiresome (e.g., SBCL will not expand '~' into your home directory, give you access to previous commands, give you keyboard shortcuts for compiling files etc.). It is much, much easier to use lisp from within Emacs, which provides an Integrated Development Environment (IDE) for Lisp.

Used within Emacs, SBCL will do pathname completion (using TAB) and expansion of "~" into your home directory and other useful things. You can also get previous commands easily.

See [here](http://common-lisp.net/project/slime/) for more on Slime, the Emacs library which achieves this (it is automatically installed by Quicklisp).

## The lisp debugger

If you find yourself with something like this:

```
* (/ 1 0)

debugger invoked on a DIVISION-BY-ZERO:
  arithmetic error DIVISION-BY-ZERO signalled
Operation was SB-KERNEL::DIVISION, operands (1 0).

Type HELP for debugger help, or (SB-EXT:EXIT) to exit from SBCL.

restarts (invokable by number or by possibly-abbreviated name):
  0: [ABORT] Exit debugger, returning to top level.

(SB-KERNEL::INTEGER-/-INTEGER 1 0)
0] 
```

Then you have typed something that lisp doesn't like. Be sure to read the information and the restart options and enter the appropriate restart number - usually this is the one labelled <code>[ABORT]</code> but, depending on the situation, <code>[CONTINUE]</code> may also be useful.

## SBCL running out of memory

If SBCL dies with a message like "Heap exhausted during garbage collection." or "Heap exhausted, game over. Welcome to LDB, a low-level debugger for the Lisp runtime environment. ldb>" (if you are using Emacs this will appear in the *inferior-lisp* buffer).

You can adjust the dynamic-space-size argument for SBCL to reflect the amount of physical memory on your machine (in bytes). 

Here is an example of how to edit the line calling SBCL in the ~/.emacs file for 16GB of physical memory:

```
  (setq inferior-lisp-program "/usr/local/bin/sbcl --dynamic-space-size 16384")
```

See also the [SBCL Manual](https://www.sbcl.org/manual/#Runtime-Options-1) and [this Stack Overflow post](https://stackoverflow.com/questions/31821799/scbl-exception-heap-exhausted-during-garbage-collection). 

## Removing cached long-term models and resampling configurations

If you have changed the data corresponding to a given dataset id (e.g., deleted the dataset and imported a different collection of music with the same dataset id), then you will need to regenerate the cached resampling configuration and long-term models. The easiest way to do this is simply to delete the old files, as they will be regenerated on the next run. The cached long-term models are stored in the directory <code>~/idyom/data/models/</code> while the resampling sets are stored in <code>~/idyom/data/resampling/</code>. Remember to save your resampling sets if you ever want to recreate exactly the same results as the data are randomly assigned to different folds in n-fold cross-validation when the resampling set is generated.

## Updating or reinstalling IDyOM

To update IDyOM simply remove the previously installation from the <code>.../quicklisp/local-projects/</code> directory and unzip the new version. Then restart Emacs/SBCL/IDyOM as described above.

## Using different SQL database systems

You may use different kinds of databases. For example, to create an SQLite database called 'example.db' in directory <code>DIR</code>:

```
(clsql:connect '("DIR/example.db") :if-exists :old :database-type :sqlite3)
```

Alternatively, to connect to an existing local MySQL database:

```
(clsql:connect '("localhost" "example-database" "username" "password") :if-exists :old :database-type :mysql)
```

See the [CLSQL documentation](http://clsql.kpe.io/manual/) for more on [connect](http://clsql.kpe.io/manual/connect.html) and [supported databases](http://clsql.kpe.io/manual/prerequisites.html#idp8251808).

## Problems loading foreign database libraries

Depending on how your system is configured, <code>clsql:connect</code> may give a "Couldn't load foreign libraries" error.  In this case, you
need to [tell CLSQL where it can find these libraries](http://clsql.kpe.io/manual/appendix.html#foreignlibs). For example: 

```
(clsql:push-library-path "/usr/local/mysql/lib/")
```

The exact path will depend on your system.  Note that, for some database installations these libraries may not have been installed, and you should consult the database documentation. See also the following post on Stack Overflow: 

http://stackoverflow.com/questions/9430575/clsql-on-centos-installation