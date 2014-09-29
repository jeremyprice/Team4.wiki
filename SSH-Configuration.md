SSH can be used by the team to interact with the development boxes, deployment boxes, and other infrastructure in the system.

A good [tutorial](http://support.suso.com/supki/SSH_Tutorial_for_Windows) on setting up the PuTTY SSH client under windows.  [PuTTY](http://www.putty.org/) is a great tool under Windows because it wraps all the major SSH functionality into one nice package.

Another option for SSH is [MobaXterm](http://mobaxterm.mobatek.net/).  It also allows for multiple terminals and other fancy features.

The infrastructure boxes will be configured to have the proper public keys from the team members to allow for logins.  Once those public keys are in place, the team can use the development boxes as test, verification, and development machines.

In addition to raw terminal access, JetBrains' [PyCharm](http://www.jetbrains.com/pycharm/) IDE has [SSH support](http://www.jetbrains.com/pycharm/webhelp/running-ssh-terminal.html).  It can be used to have direct SSH terminal access, or to allow for remote interpreter interaction.