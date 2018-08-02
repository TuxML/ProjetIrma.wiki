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

Once your modifications have been done, you are ready to run `TPDIM.py`

```
./TPDIM.py -a debian -t dev
```

The `-a` stands for 'all': generate, build, push to Docker image.
The `debian` stands for the image do update (there is only debian for now).
The `-t` stands for 'tag'.
The `dev` is for the Docker tag chosen, it can be 'dev' or 'prod', "dev" is the one to update when you develop, "prod" is the one to update only when you have a stable version. The "prod" image should match with the Master branch of the project.

/!\ `./TPDIM.py -a debian -t prod` must be used only when a new release is made and the Master branch is updated.

## How to update the IGRIDA Debian image?

On IGRIDA, we reproduce the behavior of the debian Docker image we made by using a customize debian image without Docker.

You will need to upload the new file you want to add in the location you need in the [Core Repository](https://github.com/TuxML/Core). This repository should have the exact same content as the debian Docker image. When you update one, you need to update the other. If you update the debian Docker image, you need to do the same manually in the Core repository and the opposite too.

On IGRIDA, connect to the path where the image is (currently /temp_dd/igrida-fs1/alemasle/images/TuxMLDebian.qcow2)
```
cd /temp_dd/igrida-fs1/alemasle/images/TuxMLDebian.qcow2
```
Then use:
```
oarsub -I -p "virt='YES'"
```
Now you are redirected on the new node, run:

```
module load veertuosa/0.0.1
veertuosa_launch --name tuxml --image /temp_dd/igrida-fs1/alemasle/images/TuxMLDebian.qcow2 --persistent
ssh-vm tuxml
```
(Do not forget the --persistent to keep the changes) <br />
You are now connected on the debian image on a virtual machine.

You can now update the directory:
```
cd /TuxML
git pull
```
You debian image on IGRIDA is now up-to-date.

## How to pre-set some options (specialization)?

## How to compute make tinyconfig?

## How to (re-)compile a specific configuration?

## Where is the code to instrument/investigate incremental compilation?

## Let's say we want to launch a new campaign on another version of the Linux kernel. What's the impact on the overall code?




[Return Home](https://github.com/TuxML/ProjetIrma/wiki)