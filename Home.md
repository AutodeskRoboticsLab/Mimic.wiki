# MIMIC

### What is this?

MIMIC is an open-source and intuitive plugin for [Autodesk Maya](https://www.autodesk.com/products/maya/overview)
that allows for the simulation, programming, and control of industrial robots.
Written in Python 2.7. 

*Until we reach Version 1.0, Mimic should be considered "in development". You are responsible for all safety procedures related to physical robots*

### Getting started

Download the latest [release](https://git.autodesk.com/RobotOverlords/Mimic/releases)
or clone this repository to get started. To install MIMIC, copy the contents of
the *Mimic-0.2/* folder into one of the following directories, depending on your
operating system:

    macOS   ~/Library/Preferences/Autodesk/maya/modules
    Windows ~/Documents/maya/modules

If the *modules* folder doesn't exist, create it.

When you're done, open Maya, click on the Mimic shelf, and click on the
Mimic icon; that's it!

### Join the community!

Help us out and contribute to this repository!
Submit an [issue](https://github.com/AutodeskRoboticsLab/Mimic/issues) or
open a [pull request](https://github.com/AutodeskRoboticsLab/Mimic/pulls)
for any bugs or improvements to this software. See [Developer Guide](https://github.com/AutodeskRoboticsLab/Mimic/wiki/Developer-Guide)
for programming guidelines.

Join the our [slack channel](https://slack.com/)! (details coming soon)

You may also contact us at [mimic@autodesk.com](mimic@autodesk.com).

### License

Mimic is licensed under the MIT license -- see [LICENSE file](LICENSE.md) for details.


### Notes

- Be careful out there! Mimic is not a safety certified monitoring tool.
  Users of this software are responsible for safe robot programming and operation.
  Developers of this software are not responsible for any result of its use.
- Developed to work with Autodesk Maya 2016, Autodesk Maya 2017, and Autodesk
  Maya 2018; Mimic may or may not be compatible with other versions.
- Developed to work with macOS and Windows; Maya will is not compatible with other
  operating systems but *most* of the Mimic backend is.
- Do not modify names or hierarchies internal to robot assets!
- Use Maya's default units: Centimeters, Degrees
- Use Maya's default coordinate system: Up axis - Y 
- Note that this repository does not include robot rigs or Maya scenes, though
  your application will require them.

For comments, questions, rigging requests, etc., please email mimic@autodesk.com

[[images/mimic_01.png]]
