## Summary

1. Download [Steel Bank Common Lisp (SBCL)](http://www.sbcl.org/platform-table.html) and [install it](http://www.sbcl.org/getting.html).
2. Install Emacs (available [here](http://emacsformacosx.com/) for MacOS).
3. Install [Quicklisp](http://www.quicklisp.org/beta/), a library manager for Common Lisp (essentially download [<code>quicklisp.lisp</code>](http://beta.quicklisp.org/quicklisp.lisp) and follow the instructions [here](http://www.quicklisp.org/beta/#installation)).
4. (Optional) Install an SQL database - I recommend  [SQLite](http://www.sqlite.org/) which is already installed on most recent flavours of MacOS and Linux. See the [CLSQL Manual](http://clsql.b9.com/manual/) for information on other database systems you can use and how to access them from Common Lisp.
5. Install and setup the IDyOM code itself.

The following is a detailed description of each of these steps tested on MacOS 10.7.5 and Ubuntu 14.04 (GNU/Linux 3.13.0-24-generic x86_64). IDyOM has been successfully installed on Windows following a variation on the same basic steps but I don't have a Windows machine for verification (an alternative is to use a Linux distribution such as Ubuntu on a virtual machine such as Virtual Box).

## 1. Install SBCL

1. download SBCL for your OS and processor (e.g., for MacOS 10, choose the AMD64 version) here: http://www.sbcl.org/platform-table.html
2. on MacOS make sure you have the Xcode developer tools installed from the DVD that came with your Mac (required for GNU make)
3. install SBCL by following the instructions here: http://www.sbcl.org/getting.html (Basically: unpack the downloaded tar.bz2 file, open a terminal window, change directory (<code>cd</code>) into the unpacked directory and type <code>sudo sh install.sh</code>).

## 2. Download and install Emacs

MacOS: Universal binaries available here: http://emacsformacosx.com/

Linux: <code>sudo apt-get install emacs</code>

## 3. Install Quicklisp

**NB:** the full, original instructions are here http://www.quicklisp.org/beta/#installation. The following is a summary.

1. make a new folder in your home directory called 'quicklisp'
2. download the file http://beta.quicklisp.org/quicklisp.lisp and put it into the new folder
3. open a terminal window and type 'sbcl' to start sbcl
4. type each of the following lines followed by enter, changing the path to match the location of your quicklisp folder (note that SBCL run in the terminal does not expand a '~' into your home directory path):

```
(load "/Users/marcusp/quicklisp/quicklisp.lisp")
(quicklisp-quickstart:install :path "/Users/marcusp/quicklisp/")
(ql:add-to-init-file)
(ql:quickload "quicklisp-slime-helper")
```

5. Remember to follow the instructions given by each of these commands. *In particular*, the final command prints some lines of code to copy and paste into the emacs configuration file called <code>.emacs</code> in your home directory. You must create this file and it is best to use Emacs as other text editors (e.g., TextEdit on MacOS) automatically insert non-ascii characters such as 'smart quotes' which won't work (see [[Troubleshooting]]). Also remember to replace "sbcl" with the full path to the SBCL program as shown in the example below (e.g., "/usr/local/bin/sbcl" by default on MacOS and Linux). I would recommend also setting the dynamic-space-size argument to reflect the amount of physical memory on your machine (in bytes). The code snippet below gives an example for 16GB of physical memory.

```
To use, add this to your ~/.emacs:
    
  (load (expand-file-name "~/quicklisp/slime-helper.el"))
  ;; Replace "sbcl" with the path to the SBCL program
  (setq inferior-lisp-program "/usr/local/bin/sbcl --dynamic-space-size 16384")
```

6. open (or restart) Emacs, press Alt-x and type slime - you should now be running SBCL from within Emacs

## 4. Install an SQL database

MacOS: No action required, Sqlite is already installed (unless you prefer a different database system, see below).
Linux: <code>sudo apt-get install sqlite libsqlite3-dev</code>

## 5. Install IDyOM

1. download the latest release of the IDyOM code from https://github.com/mtpearce/idyom/releases
2. unzip the zip file into the folder 'local-projects' within the 'quicklisp' folder (e.g., '/Users/marcusp/quicklisp/local-projects/')
3. **(Only required for releases prior to v1.1. In later versions, these directories are created the first time they are accessed when the code is run.)** create a folder in your home directory called 'idyom'. Within that folder make two further folders, one called 'db', the other called 'data'. Within the 'data' folder make three further folders called 'cache', 'models' and 'resampling'.
4. using Emacs or another text editor open the file called '.sbclrc' in your home directory and add the following lines to the end of the file (the file should already have some lisp code in it), changing the paths to match the location of the 'idyom' folder you created in step 3:

```
;;; Load CLSQL by default
(ql:quickload "clsql")
    
;;; IDyOM
(defun start-idyom ()
   (defvar *idyom-root* "/Users/marcusp/idyom/")
   (defvar *idyom-message-detail-level* 1)
   (ql:quickload "idyom")
   (clsql:connect '("/Users/marcusp/idyom/db/database.sqlite") :if-exists :old :database-type :sqlite3))
```
**On Windows only**, also add the line <code>(pushnew :windows *features*)</code> to the top of the '.sbclrc' file.

5. Restart Emacs, run Slime again (<code>Alt-x slime</code>) and type <code>(start-idyom)</code> at the prompt, <code>CL-USER></code>, to load IDyOM. The first time you run this, it will also download all the required third-party lisp libraries. See the [[Troubleshooting page|troubleshooting#Problems-loading-foreign-database-libraries ]] if you have a problem connecting to the database.
6. The first time you run IDyOM, you must initialise the database by issuing the following command at the prompt (<code>CL-USER></code>):

```
(idyom-db:initialise-database)
```

**NB:** if you run this command later it will delete all the contents of your database, so only run it once.

## Starting IDyOM

Having installed IDyOM as described above, you can start it by:

1. launching Emacs
2. typing <code>Alt-x slime</code> 
3. entering <code>(start-idyom)</code> at the Lisp prompt, <code>CL-USER></code>