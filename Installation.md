### through Conda (recommended)

The most easiest way to install Phyling is through Conda.

```sh
conda install bioconda::phyling
```

### from latest stable release

Alternatively, you can download the source code from the [latest stable
release](https://github.com/stajichlab/Phyling/releases/latest) and decompress it.

Go into the Phyling folder and install the package through pip.

```sh
cd Phyling-2.X.X
pip install .
```

However, some of the Phyling dependencies do not available on pip, so you need to install them manually or through Conda as well.

### git clone the project

You can also directly `git clone` the main or other branches.

ssh

```sh
git clone git@github.com:stajichlab/Phyling.git
```

or https

```sh
git clone https://github.com/stajichlab/Phyling.git
```

Note that the source code on main and other branches may still under development. Please use it cautiously.

### Setup folder for marker sets