[Contents](../Contents.md) \| [Previous (9.2 Third Party Packages)](02_Third_party.md) \| [Next (The End)](TheEnd.md)

# 9.3 Distribution

At some point you might want to give your code to someone else, possibly just a co-worker.
This section gives the most basic technique of doing that.   For more detailed
information, you'll need to consult the [Python Packaging User Guide](https://packaging.python.org).

### Creating a pyproject.toml file

Add a `pyproject.toml` file to the top-level of your project directory.
This is the modern standard for configuring Python packages (PEP 621).

```toml
# pyproject.toml
[project]
name = "porty"
version = "0.0.1"
description = "Practical Python Code"
requires-python = ">=3.12"

[build-system]
requires = ["setuptools"]
build-backend = "setuptools.build_meta"
```

*Note: You may see older projects using a `setup.py` file instead.
The `pyproject.toml` file is the current standard and is preferred
for new projects.*

### Reading configuration with tomllib

Python 3.11+ includes `tomllib` in the standard library for reading
TOML files.  You can use it to read your own project configuration:

```python
>>> import tomllib
>>> with open('pyproject.toml', 'rb') as f:
...     config = tomllib.load(f)
...
>>> config['project']['name']
'porty'
>>> config['project']['version']
'0.0.1'
>>>
```

### Creating a source distribution

To create a distribution of your code, use the `build` module.  First install it:

```
bash % python -m pip install build
```

Then build your package:

```
bash % python -m build
```

This will create a `.tar.gz` and a `.whl` file in the directory `dist/`.
These files are something that you can now give away to others.

### Installing your code

Others can install your Python code using `pip` in the same way that they do for other
packages.  They simply need to supply the file created in the previous step.
For example:

```
bash % python -m pip install porty-0.0.1.tar.gz
```

### Commentary

The steps above describe the absolute most minimal basics of creating
a package of Python code that you can give to another person.  In
reality, it can be much more complicated depending on third-party
dependencies, whether or not your application includes foreign code
(i.e., C/C++), and so forth.  Covering that is outside the scope of
this course.  We've only taken a tiny first step.

## Exercises

### Exercise 9.5:  Make a package

Take the `porty-app/` code you created for Exercise 9.3 and see if you
can recreate the steps described here.  Specifically, add a `pyproject.toml`
file to the top-level directory.
Create a source distribution file by running `python -m build`.

As a final step, see if you can install your package into a Python
virtual environment.

[Contents](../Contents.md) \| [Previous (9.2 Third Party Packages)](02_Third_party.md) \| [Next (The End)](TheEnd.md)






