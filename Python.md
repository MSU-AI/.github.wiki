- [Installation](#installation)
  - [Choosing a version](#choosing-a-version)
  - [Operating Systems](#operating-systems)
- [Learning Resources](#learning-resources)
  - [Beginners](#beginners)
  - [Intermediate/Advanced](#intermediateadvanced)

---

Python has become the most popular language for machine learning in recent years. It is also a common language for people who have just started learning programming in general.


<details><summary><h1>Installation</h1></summary>

You can find a rather comprehensive installation guide (unofficial) at https://realpython.com/installing-python/. Here, we make some remarks to complement what the webpage did not mention, update, or emphasize very well.


## Choosing a version

The latest version is usually good enough for most purposes. Just be aware that some libraries may not catch up with the latest version right after the release. For example, Tensorflow only started supporting Python 3.10 a few months after the release (read more [here](https://discuss.tensorflow.org/t/support-python-3-10/124)). You can always visit the library homepage to check it.

Of course, do not also install Python version that is too old, or soon to expire, e.g. support for Python 3.7 has been scheduled on 2023-06-27, meaning that any bugs found after that date will no longer be fixed.


## Operating Systems

Pick your poison:


<details><summary><h3>Windows</h3></summary>

Python does not come directly with Windows OS.

There are at least two popular ways of getting Python installed on a Windows machine - through the [Anaconda distribution](https://www.anaconda.com/products/distribution) or the full official [installer](https://www.python.org/downloads/). For whatever reasons, Anaconda has become quite popular at MSU in various CS classes. But here we would recommend against it for now (see [here](virtual-environment) for its downsides).

Also, pay attention to whether you are downloading the 32-bit version or the 64-bit version. Most likely, you are using a 64-bit machine.
<img width="400" alt="image" src="https://user-images.githubusercontent.com/21100851/188505342-6815cbd9-d90f-4ceb-921b-10bf271c4da0.png">

</details>


<details><summary><h3>Mac OS</h3></summary>

Mac OS typically comes with Python. So you may or may not need to install it again. Use your terminal to check the current version installed (see [here](https://realpython.com/installing-python/#how-to-check-your-python-version-on-a-mac)).

There are at least three popular ways of getting Python installed on a Macbook - through the [Anaconda distribution](https://www.anaconda.com/products/distribution), the [Homebrew](https://brew.sh/) package manager, or the full official [installer](https://www.python.org/downloads/). For whatever reasons, Anaconda has become quite popular at MSU in various CS classes. But we would recommend against it for now (see [here](virtual-environment) for its downsides). Homebrew is usually fine if you are already familiar with it. Otherwise, just stick to the official installer. See [here](https://realpython.com/installing-python/#how-to-install-from-the-official-installer) for instructions.

Also, pay attention to the chip that your Macbook is using. That will determine whether you should get the universal installer or the Intel-only installer. Read [here](https://lifehacker.com/the-difference-between-universal-and-intel-apps-and-wh-1847613701).
<img width="400" alt="image" src="https://user-images.githubusercontent.com/21100851/188505673-2a3c14aa-5d68-482a-9628-1a6eec4f3868.png">


</details>


<details><summary><h3>Linux</h3></summary>

Many distros already come with Python installed. If it is already the version you need, then you don't have to install it anymore.

There are many ways to get Python installed on a Linux machine. Downloading through the [Anaconda distribution](https://www.anaconda.com/products/distribution) is certainly one way, but we would recommend against it for now (see [here](virtual-environment) for its downsides). Other than that, please check out https://realpython.com/installing-python/#how-to-install-python-on-linux.

</details>

</details>


<details><summary><h1>Learning Resources</h1></summary>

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
