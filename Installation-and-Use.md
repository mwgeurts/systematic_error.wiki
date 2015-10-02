The following sections provide instructions on installing, configuring, and running the TomoTherapy&reg; Failure Modes and Effects Analysis (FMEA) Tool.

## Contents

* [Installation](#installation)
* [Compatibility](#compatibility)
* [Global Variables](#global-variables)
* [Reference Data](#reference-data)
* [Application Use](#application-use)

## Installation

To install the TomoTherapy FMEA Simulation Tool, copy all MATLAB .m, .fig files, and submodules ([dicom_tools](https://github.com/mwgeurts/dicom_tools), [tomo_extract](https://github.com/mwgeurts/tomo_extract), [structure_atlas](https://github.com/mwgeurts/structure_atlas), and [gamma](https://github.com/mwgeurts/gamma)) into a directory with read/write access. If using git, execute the following command:

```
git clone --recursive https://github.com/mwgeurts/systematic_error
```

Next, copy the following beam model files in a folder named `GPU` in the same directory.  These files will be copied to the computation server along with the plan files at the time of program execution.  To change the location of this folder, edit the line `modeldir = './GPU';` in the function `AutoSystematicError()`.

* dcom.header
* lft.img
* penumbra.img
* kernel.img
* fat.img

The TomoTherapy FMEA Simulation Tool must be configured to either calculate dose locally or communicate with a dose calculation server.  If using local calculation, `gpusadose` must be installed in an execution path available to MATLAB. If using a remote server, open `CalcDose()`, find the statement `ssh2 = ssh2_config('tomo-research', 'tomo', 'hi-art');`, and enter the IP/DNS address of the dose computation server (tomo-research, for example), a user account on the server (tomo), and password (hi-art).  This user account must have SSH access rights, rights to execute `gpusadose`, and finally read/write acces to the temp directory.  See Accuray Incorporated to see if your research workstation includes this feature.  For additional information, see the [tomo_extract](https://github.com/mwgeurts/tomo_extract) submodule.

When using the 3D [gamma analysis](https://github.com/mwgeurts/gamma) metric, if the Parallel Computing Toolbox is enabled, `CalcGamma()` will attempt to compute the three-dimensional computation using a compatible CUDA device.  To test whether the local system has a GPU compatible device installed, run `gpuDevice(1)` in MATLAB.  All GPU calls in this application are executed in a try-catch statement, and automatically revert to an equivalent (albeit longer) CPU based computation if not available or if the available memory is insufficient.

## Compatibility

Refer to the [[Software Compatibility]] wiki page for more information on Operating System and MATLAB version compatibility.

## Global Variables

Global configuration variables such as Gamma criteria and the expected beam on time can be modified by changing the values in `AutoSystematicError()` prior to execution. A full list of variables is provided in the following table.

| Global&nbsp;Variable | Default&nbsp;Value | Description |
|-----------------|---------------|-------------|
| anon | false | Anonymous flag.  If true, only the archive XML SHA1 signature and MVCT UID will be stored, and no additinal patient identifying information will be included in the results |
