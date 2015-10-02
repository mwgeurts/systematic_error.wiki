The following content provides information to help users troubleshoot issues with this application as well as known resolutions to common problems.  If you continue to experience difficulties, contact the [author](mailto:mark.w.geurts@gmail.com) or submit your question or bug to the [Issues Tracker](../issues).

## Contents

* [Submodule Does Not Exist](#submodule-does-not-exist)
* [Toolbox Cannot be Found](#toolbox-cannot-be-found)
* [Application Log](#application-log)
* [NVIDIA Installation Notes](#nvidia-installation-notes)

## Submodule Does Not Exist

This application uses git submodules during execution.  If a submodule is not present, the application will throw an error similar to the following.  This commonly occurs if the application was installed by downloading the git archive or executing `git clone` without the `--recursive` flag.  To resolve this issue, reinstall the application according to the [[Installation and Use]] instructions.

```
The CalcGamma submodule does not exist in the search path. Use  git 
clone --recursive or git submodule init followed by git submodule 
update to fetch all submodules
```

## Toolbox Cannot be Found

This application requires several MATLAB Toolboxes (see [[Software Compatibility]] for a list of all required Toolboxes) and will throw an error similar to the following if not found.  To resolve this error, the prerequisite toolboxes must be installed and the application restarted.

```
The Statistics and Machine Learning Toolbox cannot be found and is 
required by this function.
```

## Application Log

This application records key input parameters and results to a log.txt file using the `Event()` function. The log is the most important route to troubleshooting errors encountered by this application. Each new event is appended to this file.  The log is formatted as three tab-separated columns; the first contains the local date and time (YYYY-MM-DD hh:mm:ss format), the second is the event type, and the third is the event text.  The event types are listed in the following table:

| Event | Description |
|------------|-------------|
| INIT | The first event logged when the application is first initialized. Includes the application name, version, author, operating system, MATLAB version, Java version, and GPU card information (if available) |
| INFO | Most events are informative events, which occur during regular execution of the application code. |
| WARN | Warning events log unexpected but recoverable actions that occur during application execution. |
| ERROR | Error events are accompanied with a MATLAB exception getting thrown.  The contents of an error log event typically include the file trace captured by the function call `getReport(MException, 'extended', 'hyperlinks', 'off')` |
| UNIT | Unit testing events record additional information captured during automated unit testing. These events do not occur during typical application use. |
| CHCK | Check code events are recorded when Code Analyzer Messages are identified during the `checkcode()` unit test. |
| CATCH | Error events that are caught during `AutoSystematicError` are automatically caught and logged using this type. The application then skips to the next plan. |

## NVIDIA Installation Notes

Download NVIDIA-Linux-x86_64-3331.79 driver for GTX 470
<pre>CD ~/Downloads</pre> 
<pre>chmod +x ./NVIDIA-Linux-x86_64-3331.79.run</pre>
Follow http://askubuntu.com/questions/451221/ubuntu-14-04-install-nvidia-driver to install
<pre>sudo apt-get remove nvidia*</pre>
<pre>sudo gedit /etc/modprobe.d/blacklist-nouveau.conf</pre>
<pre>blacklist nouveau
blacklist lbm-nouveau
options nouveau modeset=0
alias nouveau off
alias lbm-nouveau off
update-initramfs –u</pre>	
<pre>sudo reboot</pre>
<pre>sudo stop lightdm</pre>
CTRL-ALT-F1
<pre>sudo ./NVIDIA-Linux-x86_64-3331.79.run</pre>
Then follow instructions
<pre>sudo reboot</pre>

