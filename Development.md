# Development
On this page you can find information how to set up your development environment and some other useful stuff.

## Setting Up The Development Environment
Install the following packages (package names were picked from the repository list of openSUSE Leap 42.1)
```
python3 python3-virtualenv python3-pip git
```

Just clone the repository now (if it's not done yet) and change to the directory. Now you need to create a virtual environment. This can be done with:
```
pyvenv daps-buildenv
```

Now you need to source the virtual environment activation file:
```
source daps-buildenv/bin/activate
```

Install all required development tools:
```
pip install -r requirements
```