
# LMMS Packager manual #

## Export ##

### A simple example ###

```
$ lmms-pkg --export my-project.mmp packaged-project/ 
$ lmms-pkg --pack my-project.mmp packaged-project/   # v0.3
$ lmms-pkg -p my-project.mmp packaged-project/       # v0.3
```

It generates *packaged-project.mmpk*. You can manipulate it as a ZIP file.


### SF2 ###

By default, in v0.2, SF2 files are exported, if you don't want your SoundFont file(s) to be exported, use `--no-sf2`.
In 0.3, SF2 files are not exported, if you want your SoundFont file(s) to be exported, use `--sf2`.

```
$ lmms-pkg --export my-project.mmp packaged-project/ --no-sf2 # v0.2
$ lmms-pkg --pack my-project.mmp packaged-project/ --sf2      # v0.3
```

In v0.3, SF2 files will not be exported by default. So you will have to indicate that you want to export those files too.
That is why `--no-sf2` will be removed and replaced by `--sf2`.

### No Zip ###

You can decide to not compress the package directory by using `--no-zip`

```
$ lmms-pkg --pack my-project.mmp packaged-project/ --no-zip
```

### Resource directory ###

Some of your samples may be located in the `LMMS_Data` directory, or in one of those sub-directories. You can tell the program to search for them into the repository with `--lmms-dir`.

In v0.3, `--lmms-dir` is replaced by `--rsc-dirs`.

```
$ lmms-pkg --export my-project.mmp packaged-project/ --lmms-dir /home/username/LMMS_Data/samples/ # v0.2
$ lmms-pkg --pack my-project.mmp packaged-project/ --rsc-dirs /home/username/LMMS_Data/samples/   # v0.3
```

On Windows, if your path contains spaces (for example `D:/Program Files/LMMS_Data/samples`) you have to specify the path in quotes like this:

```
$ lmms-pkg --export my-project.mmp package-directory/ --lmms-dir "D:/Program Files/LMMS_Data/samples"
```

### What about *.mmpz* files? ###

If you provide a *.mmpz* file, the program decompresses it into the *.mmp* file in the package by running `lmms -d inputfile.mmpz > output.mmp`.
This should work if LMMS is installed properly. By "properly", I mean the directory that contains the file is in the $PATH variable.
However, if you are using a development version that is not in the $PATH, or if you are using Windows, you may want to specify the path of the program with `--lmms-exe`.

```
$ lmms-pkg --export my-project.mmpz package-directory/ --lmms-exe path/to/lmms
```

On Windows, if your LMMS executable is in a path that contains spaces ("Program Files"), the program fails.

```
$ lmms-pkg --export my-project.mmpz package-directory/ --lmms-exe "D:/Program\ Files/LMMS/lmms.exe" # This does not work
```

Getting the path between quotes is not enough in this case, because the space is considered as a separator between arguments. In order to fix that, you have to escape those spaces with this:

```
$ lmms-pkg --export my-project.mmpz package-directory/ --lmms-exe "D:/Program\" \"Files/LMMS/lmms.exe"
```

or this

```
$ lmms-pkg --export my-project.mmpz package-directory/ --lmms-exe "\"D:/Program\" \"Files/LMMS/lmms.exe\""
```


## Import ##

It is very simple

```
$ lmms-pkg --import my-package.mmpk import-directory/ # v0.2
$ lmms-pkg --unpack my-package.mmpk import-directory/ # v0.3
$ lmms-pkg --u my-package.mmpk import-directory/      # v0.3
```

It decompresses it into `import-directory/`. The package contains:
- the project file (.mmp)
- the samples
- the soundfont files (SF2) if any

LMMS Packager sets the proper paths to the sample/SF2 files during the import so you can get the project configured and ready to be used.


## Check ##

Sometimes, you want to check if the package is valid.

```
$ lmms-pkg --check my-package.mmpk
$ lmms-pkg --c my-package.mmpk     # v0.3
```

It is more or less what you do with `zip`:

```
$ zip -T my-package.mmpk
```

but with extra checking. It checks if the compressed project file is valid and if the resources/ directory exists.

## Info (available in v0.3) ##

You can get information about a package.

```
$ lmms-pkg --info my-package.mmpk
$ lmms-pkg --i my-package.mmpk    # v0.3
```

It displays information about the project (name, version, time signature, BPM) and lists every samples contained in the package.

## Other things ##

- The program will not export a project in a directory that contains existing files.
- The program does not export VST plugins files. So if you import a project that uses VST instruments plugins, it is normal to have error messages due to missing plugins.
- If the project you want to export does not use external files, the *.mmpk* file is not generated.


