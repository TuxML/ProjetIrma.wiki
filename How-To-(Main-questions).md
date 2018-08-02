## Summary

1. [Introduction](https://github.com/TuxML/ProjetIrma/wiki)
2. [Installation](https://github.com/TuxML/ProjetIrma/wiki/Installation)
3. [Quick Start](https://github.com/TuxML/ProjetIrma/wiki/Quick-Start)
4. How To (Main questions)

# **How To (Main questions)**

## How to use TUXML (in one command line)?

To use TuxML in one commande line, you need to use `MLfood.py`, this is the script which run the compilation process and send the result to the database.$
You can use it like:
```
./MLfood.py 100 --dev
```
in order to run 100 new compilations on a machine with the development image.

Further information in the [Quick Start](https://github.com/TuxML/ProjetIrma/wiki/Quick-Start) and the [Manuals](https://github.com/TuxML/DocInterne/tree/master/Rapports%20S2%202017-2018), the [README.md](https://github.com/TuxML/ProjetIrma/blob/dev/README.md) and the `--help` `./MLfood.py --help`.

## How to update the Docker image?

To update the Docker image, you will need to download the script `TPDIM.py`. It has been written to update easily the debian image for Docker used in TuxML.

Two cases comes:
* To add a new package/dependence to the debian Docker image, you need to add the package name at the end of the line in the "dependencies.txt" file.
* To add a file (script, txt, ...) to the debian Docker image, you will need to edit the script itself [at this line](https://github.com/TuxML/ProjetIrma/blob/dev/TPDIM.py#L168) in the write() method. Inside, there are all the `ADD xxx` where `ADD` is the Docker keyword to add the file in the Docker image. To add a file name `foobar.txt` in the TuxML directory in the Docker image, you will need to edit this line and add at the beginning: `ADD foobar.txt /TuxML/foobar.txt\n`.


## How to update the IGRIDA Debian image?

## How to pre-set some options (specialization)?

## How to compute make tinyconfig?

## How to (re-)compile a specific configuration?

## Where is the code to instrument/investigate incremental compilation?

## Let's say we want to launch a new campaign on another version of the Linux kernel. What's the impact on the overall code?




[Return Home](https://github.com/TuxML/ProjetIrma/wiki)