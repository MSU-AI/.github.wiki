- [Installation](#installation)
  * [Choosing a version](#choosing-a-version)
  * [Operating Systems](#operating-systems)
- [Package management](#package-management)
  * [Package manager](#package-manager)
  * [Python Package Index](#python-package-index)
- [Virtual Environment](#virtual-environment)
  * [The `venv` package](#the-venv-package)
- [Learning Resources](#learning-resources)
  * [Beginners](#beginners)
  * [Intermediate/Advanced](#intermediate-advanced)

---

Python has become the most popular language for machine learning in recent years. It is also a common language for people who have just started learning programming in general.


<details open><summary>

# Installation
</summary>

You can find a rather comprehensive installation guide (unofficial) at https://realpython.com/installing-python/. Here, we make some remarks to complement what the webpage did not mention, update, or emphasize very well.


## Choosing a version

The latest version is usually good enough for most purposes. Just be aware that some libraries may not catch up with the latest version right after the release. For example, Tensorflow only started supporting Python 3.10 a few months after the release (read more [here](https://discuss.tensorflow.org/t/support-python-3-10/124)). You can always visit the library homepage to check it.

Of course, do not also install Python version that is too old, or soon to expire, e.g. support for Python 3.7 has been scheduled on 2023-06-27, meaning that any bugs found after that date will no longer be fixed.


## Operating Systems

Pick your poison:


<details>
<summary>

### Windows 🪟
</summary>

Python does not come directly with Windows OS.

There are at least two popular ways of getting Python installed on a Windows machine - through the [Anaconda distribution](https://www.anaconda.com/products/distribution) or the full official [installer](https://www.python.org/downloads/). For whatever reasons, Anaconda has become quite popular at MSU in various CS classes. But here we would recommend against it for now (see [here](virtual-environment) for its downsides).

Also, pay attention to whether you are downloading the 32-bit version or the 64-bit version. Most likely, you are using a 64-bit machine.

<img width="400" alt="image" src="https://user-images.githubusercontent.com/21100851/188505342-6815cbd9-d90f-4ceb-921b-10bf271c4da0.png">

</details>


<details><summary>

### Mac OS 🍎
</summary>

Mac OS typically comes with Python. So you may or may not need to install it again. Use your terminal to check the current version installed (see [here](https://realpython.com/installing-python/#how-to-check-your-python-version-on-a-mac)).

There are at least three popular ways of getting Python installed on a Macbook - through the [Anaconda distribution](https://www.anaconda.com/products/distribution), the [Homebrew](https://brew.sh/) package manager, or the full official [installer](https://www.python.org/downloads/). For whatever reasons, Anaconda has become quite popular at MSU in various CS classes. But we would recommend against it for now (see [here](virtual-environment) for its downsides). Homebrew is usually fine if you are already familiar with it. Otherwise, just stick to the official installer. See [here](https://realpython.com/installing-python/#how-to-install-from-the-official-installer) for instructions.

Also, pay attention to the chip that your Macbook is using. That will determine whether you should get the universal installer or the Intel-only installer. Read [here](https://lifehacker.com/the-difference-between-universal-and-intel-apps-and-wh-1847613701).

<img width="400" alt="image" src="https://user-images.githubusercontent.com/21100851/188505673-2a3c14aa-5d68-482a-9628-1a6eec4f3868.png">


</details>


<details><summary>

### Linux 🐧
</summary>

Many distros already come with Python installed. If it is already the version you need, then you don't have to install it anymore.

There are many ways to get Python installed on a Linux machine. Downloading through the [Anaconda distribution](https://www.anaconda.com/products/distribution) is certainly one way, but we would recommend against it for now (see [here](virtual-environment) for its downsides). Other than that, please check out https://realpython.com/installing-python/#how-to-install-python-on-linux.

</details>

</details>

---

<details open><summary>

# Package management
</summary>

When using Python, you almost always want to import some packages to save time and effort. Consider a simple example of computing the [sample standard deviation](https://en.wikipedia.org/wiki/Standard_deviation) for a given list `x_list = [2, 3, 5, 7]`, which can be implemented without importing any libraries as below:
```python
n = len(x_list)
x_mean = sum(x_list) / n
x_stdev = (sum([(x - x_mean)**2 for x in x_list]) / (n - 1))**0.5 # 2.217355782608345
```
But unless this is your home assignment, why would you want to waste your time reinventing the wheel? 🦽

During actual development, we almost always prefer to use code written by other people, which has probably been optimized and tested for numerous times. In the Python standard library, there exists a package called [`statistics`](https://docs.python.org/3/library/statistics.html), in which we can import and calculate the sample standard deviation with ease:
```python
import statistics
x_stdev = statistics.stdev(x_list) # 2.217355782608345
```

## Package manager

Once you have Python installed, you are already equipped with more than 100 packages that be readily imported from the [standard library](https://docs.python.org/3/library/index.html). But to create artificial intelligence apps, we often need many more specialized libraries or packages, i.e. the third-party libraries. This is when a package manager can be helpful.

There are at least three popular package managers used by Python developers: [pip](https://pip.pypa.io/en/stable/), [conda](https://docs.conda.io/en/latest/), and [brew](https://brew.sh/). We will only focus on pip, the standard package manager for Python. When a package is created or updated, pip almost always has the latest version, whereas the other two would depend on if the package authors are active on those platforms as well. Also, starting from Python 3.4 (~2014), pip is already included with the standard installer. If you have Python, most likely you have already have pip installed too. 😄

## Python Package Index

The Python Package Index ([PyPI](https://pypi.org/)) is where all Python packages can be installed from and published to. Let's take [pytest](https://docs.pytest.org/), a popular Python testing tool, for example.

<a href="https://pypi.org/project/pytest/"><img width="600" alt="image" src="https://user-images.githubusercontent.com/21100851/188531151-4b2d2af8-9e1b-49c4-9b99-9e9f0619c959.png"></a>

To install, simply open up your terminal and type
```console
pip install pytest
```

Depending on the package you are installing, the installation can take anywhere from a few seconds to hours (very rarely). Assuming there are no any errors, this one single line of "pip install something" is all you need. But before you go crazy and start installing a hundred packages with pip, please read the next section about [Virtual Environment](#virtual-environment). Otherwise, you are at your own risk. 💀

> 🚨 Because literally anyone could publish to PyPI, sometimes it is not clear which is the official download page. For example, could you easily tell which one is the official pytest package among all the search results?
> 
> <a href="https://pypi.org/search/?q=pytest"><img width="570" alt="image" src="https://user-images.githubusercontent.com/21100851/188532300-a70ee229-c060-4410-8bc5-577ab8a0d47b.png"></a>
> 
> There are three ways to counter this:
> 1. The real one usually looks nicer, with logos, links, description, etc. :trollface:
> 2. Don't use the search engine within PyPI. Use something like Google.
> 3. Visit the package's homepage, e.g. pytest at [here](https://docs.pytest.org/en/7.1.x/getting-started.html), and they will tell you how to install.

To read more, visit https://realpython.com/what-is-pip/.

</details>


---


<details><summary>

# Virtual Environment

</summary>

We have already explained the usefulness of packages in Python development in previous [section](#package-management). When developing a real project, you will often find yourself installing numerous packages. Occasionally, some of these packages can only work well with one another for some particular versions.

So here is a hypothetical scenario: You have two projects, project A and project B. Project A, for whatever reason, can only work with pandas of version 1.3 or above. On the other hand, project B can only work with an older version of pandas, version 1.1. How can you deal with this? Use virtual environments!


## The `venv` package

[To be written]

To read more, visit https://realpython.com/python-virtual-environments-a-primer/.

</details>


---


<details open><summary>

# Learning Resources
</summary>

## Beginners
- Python Tutorial for Beginners: https://youtube.com/playlist?list=PL-osiE80TeTskrapNbzXhwoFUiLCjGgY7
- Python for Beginners: https://youtu.be/kqtD5dpn9C8

## Intermediate/Advanced
- The Python Language Reference (official): https://docs.python.org/3/reference/index.html
- The Python Standard Library (official): https://docs.python.org/3/library/index.html
- Python OOP Tutorials: https://youtube.com/playlist?list=PL-osiE80TeTsqhIuOqKhwlXsIBIdSeYtc
- NumPy for beginners: https://youtu.be/lLRBYKwP8GQ
- Pandas tutorials: https://youtube.com/playlist?list=PL-osiE80TeTsWmV9i9c58mdDCSskIFdDS

</details>
