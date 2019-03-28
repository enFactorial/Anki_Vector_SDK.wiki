Welcome to the Anki_Vector_SDK wiki!

# Toolchain set-up

## Prerequisites
1) Ubuntu 18.04 Linux development environment (can be running in [VirtualBox](https://www.virtualbox.org/))
2) Python 3.6.7
3) Wifi with Internet connection.
4) Smartphone with access to Google Play (Android) or App Store (iOS)

## Instructions
1. Install Python 3.6.7 (most likely already  pre-installed with Linux distribution)
2. Install opencv (3.4.2.16) and helper packages for Python by running the following commands from a terminal:
```
$ pip3 install opencv-python==3.4.2.16
$ pip3 install opencv-contrib-python
$ pip3 install PyOpenGL
$ pip3 install Pillow
```
3. Install Anki's Vector Robot companion app on your phone ([Android](https://play.google.com/store/apps/details?id=com.anki.vector&hl=en_CA) or [iOS](https://itunes.apple.com/us/app/vector-robot/id1433999065?mt=8)).
4. Connect Anki Vector robot to app on your phone (follow the instructions in your Vector Robot app).
> NOTE: For the Toolchain set-up process ensure Anki Vector is connected to an WiFi network that has access to the Internet and that is also accessible from the computer you intend to do development on. This is necessary to obtain a developer license from Anki.

5. Install the Anki SDK following the instructions [here](https://developer.anki.com/vector/docs/install-linux.html#install-linux).
4. Download the Anki SDK examples from [here](https://developer.anki.com/vector/docs/downloads.html#github).

## Usage
* For documentation use the [Anki Vector Docs](https://developer.anki.com/vector/docs).

## Notes

* Once a license for operating Anki Vector is obtained the robots do not need to be on a network connected to the Internet to be controlled.
* Multiple robots can be controlled at the same time using the instructions [here](https://developer.anki.com/vector/docs/advanced-tips.html).
