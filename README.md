![zigi](https://user-images.githubusercontent.com/117615/69496216-051d1580-0ed0-11ea-9ea5-cf0d9153482c.png)

# Overview

`zigi` is the z/OS ISPF Git Interface, designed for experienced ISPF
developers who need to interact with Git-hosted source. To install
`zigi`, first download the installer unless you are using the CBTTape
file (997) or the `zigi` release XMIT file.

The next requirement is to install a ported version of `git` for z/OS.

There are currently three ported versions of Git for z/OS: Rocket
Software, the z/OS Open Tools project, and IBM Open Enterprise
Foundation (OEF). The sections below summarize the available setup
information for each.

# Step 1 - Installing Git

## Option 1 - Installing Git from Rocket Software

### Installation

Point your browser to https://www.rocketsoftware.com/ and create an account. Then install the Rocket installer `miniconda` and follow their instructions.
Then download Git, bash, gzip, and perl and bring all those files to one directory in z/OS UNIX.

Then head on over to https://gist.github.com/wizardofzos/897b243d4cbe9fbc471ec1396fbbe174 and stick that installer in the
same directory as the things you downloaded from rocket.

Run that script.

You should now have Git installed on your mainframe.

Clone this repository and run the installer via:

    git clone https://github.com/lbdyck/zigi.git
    cd zigi
    ./zginstall.rex

or

[![anaconda/dl](https://anaconda.org/zdevops/zigi/badges/installer/conda.svg)](https://anaconda.org/zdevops/zigi)

### Environment setup

Be sure to follow the instructions provided by Rocket Software to update the `PATH`, `LIBPATH`,  `MANPATH`, etc. in your `/etc/profile`.

## Option 2 - Installing Git from the zopen community

Another option is the Git port from the [zopen
community](https://zopen.community/) project. They provide an installer
called `zopen`; see the [zopen Quick Start](https://zopen.community/#/Guides/QuickStart)
for download and installation instructions.

Once the `zopen` installer is installed, execute the
`zopen-config` script found in the installation directory
`mountpoint/etc`. At that point you can run `zopen install git` and
follow the prompts to install `git` along with any pre-reqs and co-reqs.

### Environment setup

To make the z/OS Open Tools installed tools available you will need to update your `/etc/profile` to execute that `zopen-config` script.

Add the following to `/etc/profile`, replacing `/path/to/mountpoint` with
the path where zopen is installed:

    . /path/to/mountpoint/etc/zopen-config

If you copied, moved, or remounted the installed directory, use its new
path and update `ZOPEN_ROOTFS` in `zopen-config` to point to the
installation root.

Example: `ZOPEN_ROOTFS="/isv/zopen"`

Since you wish to use this with `zigi` there is one more step.

#### The zigi Environment File

The `zigi` interface to z/OS UNIX System Services (also called z/OS UNIX
or OMVS) uses
the REXX interface service `bpxwunix`, which does not run shell scripts
such as `zopen-config` from `/etc/profile`. When prompted in `zigi`,
enter the full path to `zopen-config`.

Here is an example:
![image](https://github.com/lbdyck/zigi/assets/42328411/71d465b5-d471-4268-8061-1a5e645c1570)

`zigi` will display this when it is started if it is unable to detect a version of `git` in the z/OS UNIX path. You can also display this ISPF Panel using the command `zigi /envr` when you start or once in `zigi` enter the command `gitenv`.

## Option 3 - Installing Git from IBM Open Enterprise Foundation for z/OS

### Availability and setup

IBM Open Enterprise Foundation for z/OS provides a comprehensive suite of open source UNIX-based development tools that are enabled to run natively on z/OS. These tools and libraries are designed to enhance the development and deployment experience on the z/OS platform.

It is included with IBM z/OS Service and Support at no additional charge.

For installation instructions and current product information, consult
the IBM documentation and product page below. Product information,
including planning and ordering, prerequisites, and related products,
is available in IBM Shopz for:
* IBM Open Enterprise Foundation for z/OS 1.1 (5655-OEF)
* IBM Open Enterprise Foundation for z/OS Subscription and Support (S&S) (5655-EFS)

### References
* Documentation: https://www.ibm.com/docs/en/oefzos
* Product page: https://www.ibm.com/products/open-enterprise-foundation-zos

----------

# Creating the z/OS ZIGI Datasets

If you installed from the release XMIT file, or from the CBT file, then the `zigi` datasets are already created.

## Make sure you are authorized to allocate the target datasets

Next you need to run the `zginstall.rex` command from either TSO OMVS or via the shell. This will allocate the `zigi` z/OS datasets and copy the contents to them for use.

# Suggested Tool

`zigi` will use the z/OS supplied `cp` command to copy datasets, and PDS members, between z/OS and z/OS UNIX *but* it is slow so not ideal if you have PDS datasets with more than a few dozen members. The Dovetail Technologies company has made available their ***Co:Z Toolkit***, which includes `getpds` and `putpds` tools that are lightning fast compared to `cp`, for ***free*** (although it is recommended that you support them by getting a support contract).

Visit the [Co:Z Toolkit downloads page](https://coztoolkit.com/downloads/coz/index.html)
and review the terms and conditions to determine whether your
installation qualifies for the free license and how to obtain a paid
support contract.

# Samples

The ZGBATCH exec is located in the ZIGI.SAMPLES dataset. Use it as an
example for creating a batch process to add, commit, and push updates
to a `zigi`-managed Git repository.

# Contributing to zigi

Contributions are welcome, including bug fixes, features, and
documentation improvements.

# Known issues and workarounds

## Certificate errors

For an error such as `SSL certificate problem: unable to get local
issuer`, configure Git to trust the appropriate CA certificate. Ask
your system administrator or Git hosting provider for the correct CA
certificate or bundle, then configure its path:

    git config --global http.sslCAInfo /path/to/ca-bundle.pem

Do not disable SSL verification; doing so prevents Git from verifying
server certificates.

## Text File Corruption

If a text file contains the following special characters they will be corrupted when copied from z/OS to OMVS:

       x'0D'  Carriage Return (CR)
       x'15'  New Line (NL)
       x'25'  Line Feed (LF)

This typically occurs in ISPF panels where special characters are used
as attribute characters.

The solution is to add these datasets, or PDS members, to the Git repository as binary elements.
