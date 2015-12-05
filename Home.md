The README should contain basically all of the information necessary for running the code.  Additional information is available in the code's documentation.  The following are FAQs:

## ** What output files are generated? ** ##

The ```Folder=``` option in the configuration specifies where output will be stored.  By default after every round of convergence the model will print a human readable version of the the generative distributions used by the model.  In addition, lexical distributions will have a second version with the suffix ```.lex.gz``` which are conditional distributions.  Other files generated include the grammar ```Grammar.gz```, the induced lexicon ```Lexicon.gz```, the serialized models ```model#``` and any output from testing ```Test.#.#.JSON.gz```.  


## ** Can I turn off printing human readable distributions? ** ##

Yes, this verbose printing can be turned off by setting the configuration flag ```printModelsVerbose=False```

## ** UIUC Instructions ** ##
Load Java and Maven modules (these can be added to your .bash_profile
```
module load sun-jdk/1.8.0
module load apache-maven/3.0.5
```

If you have not registered your SSH-Keys with Bitbucket, set terminal to ask for password
```
unset SSH_ASKPASS
```

### ** What do all the parameters mean? ** ###
[Default Configuration File](https://bitbucket.org/ybisk/hdpccg/wiki/Default%20Configuration%20File)