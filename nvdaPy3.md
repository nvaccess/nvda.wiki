This document outlines rationale and steps for moving NVDA from Python 2.7 to 3.x.

IMPORTANT: this document is a draft document that can change periodically.

## Background

Python is one of the popular programming languages for various projects. Its ease of learning, extensive standard library modules and third-party extensions, as well as extensive documentation and clear syntax makes it an ideal choice for scripting.

Currently there are two major branches of Python: 2.x, released in early 2000's, and 3.x, first released in 2008. At first glance, Python 3 may seem similar to Python 2, but there are numerous deeper differences, including extensive Unicode support in Python 3, module renames and so on.

## Rationale

When NVDA began in 2006, it used python 2.4. Over the years, NvDA and its add-ons were written in Python 2.7. By moving to Python 3, NVDA project seeks to provide improvements in Unicode support, improved performance in various operations and other benefits, which goes beyond just the screen reader.

## Advantages of moving to Python 3

* Better Unicode support, thus leading to improved internationalization efforts.
* Using newer techniques for screen reading purposes.
* Major overhaul of NVDA's code base.

## Drawbacks of moving to Python 3

* Many add-ons not updated will no longer work.
* Renamed modules.
* Being careful about syntax differences.

## Transition workflow

The following is a roughh overview of Python 2 to 3 transition for NVDA screen reader. As this is in draft stage, this is subject to change.

### Notable issues and solutions:

* Renamed modules in Python 3 such as _winreg -> winreg, SocketServer -> socketserver, Queue -> queue and so forth.
	* Try using Python 3 version before falling back to Python 2 names.
* Reorganized modules in Python 3, including urllib and io.
	* Try loading specific attributes from reorganized modules.
* Absolute versus relative imports, especially when aliasing is involved (imports of the form 'from mod import *", observed mostly in app modules).
	* Use relative imports of the form "from .mod import attr/*".
* Replacement of some private attributes of logging module.
	* These should be changed on a case-by-case basis.
* Inability to print a meaningful log text to log file.
	* Investigate streaming/file handler/redirection issue.
* Use of "async" in Python 3, which affects nvwave.playWaveFile(async=True) as this raises syntax error.
	* Rename the keyword to "asynchronous".
* Division differences (/ versus //), most notably in nvwave.WavePlayer.
	* Standardize around floor division (//) for integer values, regular division (/) for floats.
* Bytes versus strings caused by encoding.
	* Try unifying under Unicode.

### Needed dependencies:

* Python 3.7.0 32-bit
* Visual Studio 2017 (Community, Professional, Enterprise)
* Windows 10 SDK (build 17134)
* wxPython 4.0.3 for Python 3.x
* Six 1.11.0
* SCons 3.0.1
* comtypes 1.1.7
* Pywin32 extensions build 223 for Python 3.x
* pyserial for Python 3.x
* Configobj 5.1.0
* Any other dependencies advertising support for Python 2.x in one package or a separate release for Python 3.x
* A replacement for py2exe for binary distribution

### Before the transition:

1. An NVDA version with wxPython 4 must be released. This is needed, as wxPython 4 supports Python 3, which is a stepping stone for Python 3 transition.
2. Source code level dependencies must be satisfied. This includes not only wxPython 4, but also ConfigObj, Comtypes, Pyserial, Pywin32 and others.
3. Transition issues must be researched and documented (see above for known issues and proposed workarounds).
4. If needed, create pull requests dealing with pre-transition workflow such as making NVDA source code Python 2 and 3 aware (imports, for instance).

Ideal completion: between NVDA 2018.4 and 2019.1 releases.

### Transition:

1. A group of developers (code contributors, add-on developers, Python programmers outside of NVDA project and others) should work on transforming NVDA's source code to Python 3.
	* Do not run 2to3 and tell the script to replace files, as further tweaking will be required.
	* For each transformation iteration, test the source code to make sure functionality are identical (or almost identical) with older NVDA releases.
2. Issues related to transition must be documented.
	* Issues must be labeled as "Python 3" in GitHub.
	* If needed, proposed solutions and workarounds should be documented in the issue tracker.
3. Source code developers must test NVDA and add-ons to make sure no major issues are encountered while working on python 3 transition. During this phase, binary builds will not be released until the below condition is met.
	* Gather dependencies and make sure they are compatible with Python 3.
	* Try running SCons under Python 3 to make sure source code is prepared.
	* If features are working, compare it against latest stable NVDA release in hopes of catching regressions.
4. A suitable binary distribution packager must be found, tested, and documented. A series of binary builds must be created to make sure the combination of NVDA's own python 3 code, dependencies, binary packagers, and others work seamlessly.
	* Py2exe was considered, but it does not support Python 3.7.
	* A promising alternative is cx_freeze.
5. Members of the public should be invited to test a series of try builds meant to test transition work, test add-ons, documentation purposes, community outreach and other steps.

Estimated completion: four to six months after pre-transition steps are completed.

### After transition:

1. A beta of NVDA powered by python 3 must be released.
2. Members of the public should provide beta-level feedback.
3. Add-on developers are asked to start porting their add-ons to Python 3.
4. A stable version of NVDA powered by Python 3 is released.
5. Post-transition evaluation should take place, including documenting issues found during field testing, more community outreach and other activities.

Estimated completion date: no later than twelve to fifteen months after pre-transition activities are completed.

## Transition progress

1. Before transition (in progress):
	1. July 17, 2018: NVDA alpha snapshot powered by wxPython 4.0.3 is released.
	2. August 17, 2018: NVDA 2018.3 beta 3, the first beta release powered by wxPython 4.0.3, is released.
2. Transition: Not yet begun.
3. After transition: not yet begun.

## Notes for various audiences

### For code contributors:

### For add-on developers:

### For testers:

### For translators:

### For users:

### For organizations:

### For Python community:

