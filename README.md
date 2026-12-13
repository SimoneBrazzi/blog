# How to setup a post dir

This is a short guide on how to setup an R and Python dir. Lots of the information comes from interaction with Claude, but lots of the information comes from previous testing with `renv`; less experience with `uv`, which is in this case a substitute of `pyenv` and `pyenv-virtualenv`.

Considering usually visualization are reserved to R and the blog is rendered using `knitr`, this README will consider both the setups.

# R

R env is based on `renv`. This is the list of files you are going to have in the post dir:

- DESCRIPTION
- .Rprofile
- renv.lock
- renv/

## DESCRIPTION

This files comes from best practice for R packages development. It contains basic information about the package using `Debian Control File` format.
For the specific use in the blog, there are just 2 fields:

1. `Type`, usually an optional fields. Here the field is just for human-readable use, so I decided to use `project`.
2. `Import`, a list of packages whose namespaces are imported from, but which does not need to be attached.

## .Rprofile

This files has 2 function: activate the `renv` and the Python env. Here the content for it:

```
# .Rprofile runs before reticulate and any chunks
# activate renv and R first
source("renv/activate.R")
# relative path for reproducibility and portability
# RETICULATE_PYTHON turns off reticulate's automatic setup
Sys.setenv(RETICULATE_PYTHON = file.path(getwd(), ".venv", "bin", "python"))
```

## renv/ dir

This dir stores 3 files:

1. `activate.R`, bootstraps renv on a new machine.
2. `setting.json`, stores information about the renv settings, for example the `snapshot.type = "explicit"`.
3. `library/`, link to global cache library, link to global cache library.

## Workflow

- Create the `DESCRIPTION` file. No extension, just the Type and the Import.

```
Type: project
Imports:
    tidyverse,
    gt,
    reticulate,
    plotly,
    RColorBrewer,
    wordcloud,
    downlit,
    xml2,
    reticulate
```

- Using the terminal:

```
R

renv::init(bare = TRUE)
renv::settings$snapshot.type("explicit")
renv::install()
renv::snapshot()
renv::status()
```

> [!NOTE]
> Here `renv::install()` installs everything in DESCRIPTION.

# Python

Python env was based on `pyenv`, but after an emudrha security incident and the evolution of venv management, the posts are based on `uv`. Here, files to expect on the dir are:

- pyproject.toml
- uv.lock
- .python-version
- .venv/

All of them are created using `uv`. The main idea is to create a bare env with a pinned version, to be sure the post is reproducible.

```
uv init --bare --python 3.XX --pin-python
```

By default `uv` creates a project for an application. The `--bare` option skip creating a `.python-version` file, a README and any source dir or files. This is why the `--pin-python`, to create the `.python-version`.

Be aware: the bare build creates the `pyproject.toml` with just the `[project]` metadata, no author or description.

Consider it is also possible to create the post dir and project doing a simple

```
uv init post-name
```

and the result will be

```
├── .git/
├── .gitignore
├── .python-version
├── pyproject.toml
├── README.md
└── src
    └── hello_world
        └── __init__.py
```

The difference is that doing so creates more files then needed.

Right now there is only a venv, with no dependencies. To add them:

```
uv add pandas
# or with version contains
uv add 'pandas==2.0.0'
# or from a requirements.txt files
uv add -r requirements.txt -c
```

`uv` creates a `uv.lock` file, which is a lockfile with the exact versions for the project environment, next to the `pyproject.toml`, which specifies the broad requirements of the project.

# That's all, folks

For now at least, there is nothing more to add to
