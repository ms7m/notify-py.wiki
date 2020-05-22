Due to how macOS works, there isn't a way to add a custom icon on the fly. You'll need to bundle a customized version of the Notificator.

In order to do this, **you'll need a mac**.
***

**Clone the Notificator Repo**
```
git clone https://github.com/vitorgalvao/notificator
```
Follow the instructions in the README.md for adding a custom icon. 
You'll be given an ``.app``.
***

**Clone the notifypy app**.

```
git clone https://github.com/ms7m/notify-py
```

**Create your virtual environment.**
```
python -m venv venv
```

**Install dependencies to build.**
```
python3 -m pip install loguru
```
```
python3 -m pip install --user --upgrade setuptools wheel
```

Now that's done, copy the ``.app`` into the ``notifypy/os_notifiers/binary`` folder. 
The .app name **must be named as Notificator.app**

***

**Test before building.**

```python

import notifypy
n = notifypy.Notify()
n.send()
```

If everything works out, go ahead and run 
```
python3 setup.py sdist bdist_wheel
```

You'll be supplied with a .whl. How you distribute the wheel is on you, but it's probably easier to make a git repository, and add the git repository to your ``requirements.txt`` file.

