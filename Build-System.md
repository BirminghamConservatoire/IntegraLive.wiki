# Integra Live Build System

# Notes

-   We need to have a simple build system that is easy to maintain

# Directory Structure of Built Components

Both the Mac and Windows build systems should build or copy all
components and dependencies into a similar directory structure. This
structure can then be used for testing and debugging, on development
machines. It is also an exact copy of the structure which will be used
by the platform-specific installers for deployment as an installed
application.

The structure should be located in an output directory called
**build/**, underneath the **IntegraLive** directory. This directory is
not to be added to SVN, as it is an output of the build process.

Here is how the output directory should be structured:

-   **host/** *this is a renamed 'PD extended' directory, and should
    contain the normal entire directory within a PD extended
    distribution. In addition it should contain the following files:*
    -   **extra/**
        -   **Integra\_Host.pd** *copied from
            host/trunk/Pd/Integra\_Host.pd*
        -   **integra/**
            -   *modules should be copied here from modules
                runk\\implementations\\pd\\integra*

-   **gui/** *this is where the user interface should be compiled to, as
    a 'signed application with captive runtime'. In addition it should
    contain the following directories:*
    -   **BlockLibrary/** *copied from
        modules/trunk/XML/collections/blocks*
    -   **ModuleControlLayouts/** *copied from
        modules/trunk/XML/layouts*

-   **server/** *the following files should either be compiled or copied
    into this location:*
    -   **IntegraServer** executable
    -   **libIntegra** library
    -   **bridge library(s)** *osc bridge, dummy bridge*
    -   **CollectionSchema.xsd** *copied from
        modules/trunk/XML/schemas/CollectionSchema.xsd*
    -   3rd party runtime dependencies (for libxmlrpc, libxml, pthread,
        zlib, iconv)
    -   json files *these can be downloaded from
        [http://db.integralive.org/admin/](http://db.integralive.org/admin/ "http://db.integralive.org/admin/")<filename\>.json
        as part of the build process*

-   **documentation/** *this is where all documentation should be
    placed*
    -   **html/** *markdown files should be compiled here from
        documentation/trunk/markdown, retaining same directory
        structure*
    -   **page-images/** *image files should be copied here from
        documentation/trunk/page-images*

# Installer

Integra Live should be deployed by means of OS-specific installers. Each
OS-specific installer has the following responsibilities:

-   Copying the entire directory structure created under **build/** (as
    described above) into the target destination
-   Associating the file extensions .ixd, .tixd, .bixd and .mixd with
    the application, and with the Integra Live document icon.
-   Creating startup shortcuts in the normal manner for the OS being
    targeted.

Built installers should be located in an output directory called
**install/**, underneath the **IntegraLive** directory. This directory
is not to be added to SVN, as it is an output of the build process.

# Versioning

-   We have one version number that is applied across everything. This
    consists of <major version\>.<minor version\>.<svn revision\>
-   <minor version\> may increment up to 2 digits. This is a user-facing
    version, so anything more than x.99 is too much
-   This number would be applied to the GUI, the complete application
    (installer), libIntegra, and the module library
-   For a given Integra Live version, we specify dependency versions in
    terms of \>=, e.g. Integra Live requires liblo \>= 0.26

## How the version number is applied to built components

-   The base version number (X.X) is stored in a text file called
    BASEVERSION, located at the root of the SVN tree.

-   A copy of the base version number with svn revision number
    (X.X.XXXX) is stored in a text file called FULLVERSION, also located
    at the root of the SVN tree.

-   A copy of the version number is also stored in the file
    gui/trunk/src/IntegraLive-app.xml

-   The automated build system will update the file FULLVERSION, and the
    copy in IntegraLive-app.xml

-   The build systems for Windows and OS-X will each take responsibility
    for copying these version numbers into all built components and
    OS-specific installers.

# Building in Windows

## Setting up a windows development machine

-   Install Visual Studio 2010
-   Install the Wix Toolset v3.5
-   Install Flash Builder 4.6
-   Install pandoc
    [http://johnmacfarlane.net/pandoc/installing.html](http://johnmacfarlane.net/pandoc/installing.html "http://johnmacfarlane.net/pandoc/installing.html").
    When prompted by the installer, be sure to allow pandoc to be added
    to the PATH environment variable
-   Install python
    [http://www.python.org/getit/](http://www.python.org/getit/ "http://www.python.org/getit/").
    Manually create an entry in your system PATH variable for python's
    executable

-   Download source tree from SVN
    [https://integralive.svn.sourceforge.net/svnroot/integraLive](https://integralive.svn.sourceforge.net/svnroot/integraLive "https://integralive.svn.sourceforge.net/svnroot/integraLive")

-   Download and extract 'libIntegra\_dependencies.zip' directory from
    [http://integralive.org/incoming/](http://integralive.org/incoming/ "http://integralive.org/incoming/")
    *External Dependencies should be located with same parent directory
    as source tree for example c:\\IntegraLive (source tree) and
    c:\\libIntegra\_dependencies (dependencies)*

-   Download PD-extended. We're currently using the latest build which
    is at
    [http://autobuild.puredata.info/auto-build/latest/Pd-0.43.4-extended-windowsxp-i386.zip](http://autobuild.puredata.info/auto-build/latest/Pd-0.43.4-extended-windowsxp-i386.zip "http://autobuild.puredata.info/auto-build/latest/Pd-0.43.4-extended-windowsxp-i386.zip").
    unzip into IntegraLiveuild\\Debug\\host and
    IntegraLiveuild\\Release\\host

(so that pd directories 'bin', 'doc' etc are directly underneath 'host')

-   Download our own build of the latest development version of the
    mediasettings external, from
    [http://integralive.org/incoming/mediasettings.zip](http://integralive.org/incoming/mediasettings.zip "http://integralive.org/incoming/mediasettings.zip").
    Extract the contents to replace the contents of the existing
    mediasettings directories under IntegraLiveuild\\Debug\\host\\extra
    and IntegraLiveuild\\Release\\host\\extra and

-   Open Flash Builder, choose File → Import → Flash Builder → Flash
    Builder Project → Project Folder and choose the directory gui/trunk.

## Using a windows development machine

### Building

#### Building the gui

-   In Flash Builder and choose Project → Export Release Build.
-   Set “Export to Folder” to <svnroot\>/build/Debug/
-   Set “Base Filename” to 'gui'
-   Set “Export As” to signed application with captive runtime.
-   The wizard will require you to create a digital certificate, which
    you can store anywhere on your machine for later use.
-   Repeat this process, this time with “Export to Folder” set to
    <svnroot\>/build/Release/

#### Building the backend

-   To build all c components (libIntegra, integra server and bridge
    dlls), and to recreate the built directory structure described
    above, open IntegraBackend.sln in Visual Studio and hit build. If
    you set the configuration to Release Build, a windows-specific
    installer should also be created.

### Debugging

-   To debug the gui, just start a debug session in Flash Builder. It
    should automatically startup the debug version of the backend to
    test against.

-   To debug the backend, either start a debug session of the gui in
    Flash builder, or simply execute a built version of the gui from
    build/debug/gui. Then in Visual Studio choose Debug → Attach to
    Process and select the integra server process, to attach Visual
    Studio's debugger to integra server.
    -   Note that this technique will not allow debugging of the
        backend's startup process, as it will have already started up by
        the time the debugger is attached! In order to debug the
        backend's startup process, simply start the backend in Visual
        Studio's debugger. Ensure that all necessary commandline
        parameters are provided.

# Building on Mac OS

This tutorial assumes you have a basic knowledge of how to use the OS X
GUI, and some experience using bash commands from the Terminal. For a
good introduction to the command line see [this
introduction](http://lifehacker.com/5633909/who-needs-a-mouse-learn-to-use-the-command-line-for-almost-anything "http://lifehacker.com/5633909/who-needs-a-mouse-learn-to-use-the-command-line-for-almost-anything").

The [Xcode developer
tools](https://developer.apple.com/technologies/tools/ "https://developer.apple.com/technologies/tools/")
are also required. To confirm if these are on your machine open a
Terminal and type **gcc**. If the terminal displays ”-bash: gcc: command
not found”, you \*do not\* have developer tools, and need to install
them before continuing.

## Download and Install Flex SDK

Download the Adobe Flex SDK from the following location and extract it
to /Library/Frameworks/:

-   Adobe Flex:
    [http://www.adobe.com/devnet/flex/flex-sdk-download.html](http://www.adobe.com/devnet/flex/flex-sdk-download.html "http://www.adobe.com/devnet/flex/flex-sdk-download.html")

## Check Out Integra SVN

Create a folder called integra\_svn.

Open a Terminal, change directory to integra\_svn and then type the
following:

    svn co http://integralive.svn.sf.net/svnroot/integralive

This will take a few minutes. At the end of your process, you should end
up with a directory called integralive containing the Integra svn tree.

## Add Local Configurations

### GUI Build Configuration

Most of Integra's build system is common to all platforms, but some
configuration needs to added locally.

Change directory to the GUI folder within the integrative svn tree, from
the terminal:

    cd <path>/<to>/integralive/gui/trunk/src

Now create a file called **Make.config**

    nano Make.config

And in the text editor, copy and paste the following text, replacing
**flex\_sdk\_4** with the name of your Flex SDK folder if necessary:

    FLEX_SDK_PATH=/Library/Frameworks/flex_sdk_4
    AIR_SDK_PATH=$(FLEX_SDK_PATH)

Now save the file, by typing ctrl-x, and type:

    make app-config.xml

This should generate a file called **app-config.xml**.

### libIntegra Build Configuration

Configuring libIntegra requires **autotools**. If you are running Xcode
4.3 or later on 10.7 or later, you will need to install it. The easiest
way is to use Homebrew.

-   Install Homebrew:
    [https://github.com/mxcl/homebrew/wiki/installation](https://github.com/mxcl/homebrew/wiki/installation "https://github.com/mxcl/homebrew/wiki/installation")

Type the following:

    brew install autoconf automake libtool

To generate the libIntegra platform-specific configuration, navigate to
integrative/library/trunk and run the autogen.sh script.

    cd <path>/<to>/integralive/library/trunk
    sh autogen.sh

### Global Build Configuration

To add the global build configuration settings, navigate to
integralive/autobuild/macos and create a new Make.config:

    cd <path>/<to>/integralive/autobuild/macos
    nano Make.config

Copy in the following text. You should be able to leave it unchanged
unless you have XMLRPC-C installed somewhere other than /usr/local/lib
(the default):

    PD_BASE_URL=http://autobuild.puredata.info/auto-build/latest
    PD_VERSION_NAME=Pd-0.43.1-extended-macosx105-i386
    XMLRPCDIR=/usr/local/lib

Type **ctrl-x** to save the file.

## Build The Application

To build Integra Live navigate to integralive/autobuild/macos, and type
**make release**:

    cd <path>/<to>/integralive/autobuild/macos
    make release

This should create a directory called Integra\\ Live.app. You can now
run the application by typing:

    open Integra\ Live.app

### Making A Debug Build

To make a build with debugging symbols included in the binary files, and
assertions enabled, use **make debug** instead of **make release**.
**make clean** will remove all existing build files and build from
scratch.

    make clean
    make debug

## Running under the debugger

The most straightforward way to debug Unix applications is using the gdb
command line debugger. A gdb primer can be found
[here](http://cengiz.akinli.org/gdbprimer.htm "http://cengiz.akinli.org/gdbprimer.htm").

To debug Integra Live, the 'backend' (server and host), and GUI must be
started separately. To prevent the GUI from opening the backend
automatically, first edit the GUI config file

    cd <path>/<to>/integralive/gui/trunk/src/assets
    nano IntegraLiveConfig.xml

Comment out the line that contains the Mac server command by inserting
<!-- and --\>.

    <!-- <serverpath>server/bin/integra_server</serverpath> -->

Now save the file by typing ctrl-x, and rebuild Integra Live as shown
[here](/../../bin/doku.php?id=build_system&&#build_the_application "build_system").

To start the backend under the debugger:

    cd Integra\ Live.app/Contents/Resources/server/bin
    gdb --args integra_server -bridge=../lib/integra/integra_osc_bridge.so -xmlrpc_server_port=8000 -osc_server_port=8001 -osc_client_port=8002 -osc_client_url=127.0.0.1 -iid_paths=../share/libintegra/interfaces/ -host=../../host/bin/pd -hostargs Integra_Host.pd

The debugger should open and you can add a breakpoint e.g.

    break server.c:100

And start the backend by typing “r”.

To run the GUI, open another Terminal, and navigate to the GUI
executable:

    cd <path>/<to>/integralive/autobuild/macos/Integra\ Live.app/Contents/MacOS
    ./Integra\ Live
