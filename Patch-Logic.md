The goal of this document is to codify the logic used in various patch situations to provide transparency and consistency across patches in the project.

1. Handling Pending Restarts
2. Handling .NET Requirements (and other shared runtimes)
3. Handling Architecture

## Handling Pending Restarts

There are two primary scenarios where pending restarts come into play.

#### Content that requires a reboot to complete installation

Content that requires a reboot after installation is simply marked as requiring a restart. The name of the program or the hash of the installer will typically be used to mark the pending restart. 

a. If the program arbitrarily needs a restart it's likely the hash will be used. 
b. If the program only needs a restart before updating/removing/changing the program itself (for example you cannot update JAWS after deploying it without a reboot in between but this does not interfere with anything else on the system). Then the name of the application will be used to mark the pending restart.

#### Content that cannot install if there is a pending reboot

In the case that a piece of software does not install if there is a pending reboot then that will be marked in the description of the fixlet and enforced in the actionscript of the fixlet (not in the relevance).

This means that if the machine does have a pending restart the fixlet will fail instead of being not relevant.

This has pros and cons namely:

Pros:

1. A fixlet shows as relevant when the machine does not have the software

Cons:

1. The installation of the fixlet will fail if there is a pending restart.

## Handling .NET Requirements (and other shared runtimes)

There are many applications that require .Net to be installed. Many of these applications will download and install .Net if it is missing.

It is the preference of C3 Patch to never allow an application to install a shared runtime. This means that if an application requires Adobe AIR, Adobe Flash, Java, or a specific Microsoft .NET version then we codify that into the relevance of the content preferring for the administrator to be in control of the deployment of these runtimes and not get a surprise organizational-wide update to .NET 4.5 because they installed JAWS or Paint.NET.

If you notice an application installing/updating a shared runtime please file an issue!

## Handling Architecture

Whenever possible, content available in multiple architectures will be split into those available architectures. Vendors that provide an x86 and an x64 installer will have x86 and x64 Fixlets available for their software.

These Fixlets will be semi-restricted in the following fashion:

#### x86

x86 Deploy - Will deploy only on x86

x86 Update - Will update the x86 version on x86 and x64

x86 Uninstall - Will uninstall the x86 version from x86 and x64

#### x64

x64 Deploy - Will deploy only on x64

x64 Update - Will update the x64 version on x64 *Will update the x86 versions on x64 to the x64 version whenever possible.

x64 Uninstall - Will uninstall the x64 version from x64
