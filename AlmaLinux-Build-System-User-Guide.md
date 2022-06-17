## About the AlmaLinux Build System
The [AlmaLinux Build System](https://build.almalinux.org) enables transparency into the process of building AlmaLinux from packages from their source to the release into the public repositories. The project was created to automate the process of creating the distribution.

This Guide describes what build process information can be seen by every user.
> **Note:**
> Authorization via GitHub is required in order to see expanded information and options within the build system.

## Where do we source our sources from?  How do we build those sources?

The AlmaLinux Git Service [git.almalinux.org](https://git.almalinux.org/) uses git-listener to get sources from [git.centos.org](https://git.centos.org/). Git-listener automatically records data from the CentOS Git Service and creates a new project or updates an existing one. Blobs are uploaded to [sources.almalinux.org](https://sources.almalinux.org). The AlmaLinux Build System pulls in changes from the Git service.

## The Build Feed Screen

As an unauthorized user, one can see the Build System Feed. It contains the list of builds, including details like what package was built, the link to the project on the [AlmaLinux Git Server](https://git.almalinux.org/), build platforms, builds statuses, author and date-time. A build can also have additional information such as release status and build modules. 
The list is sorted by date-time:

[[https://github.com/AlmaLinux/build-system/blob/master/images/read-only-feed.png|alt=read-only-feed]]

> **Note:**
> Click on the project's *branch* or *tag* to open it on the Git Server.

If you click on the **Details** icon, you'll get more information about the build:

<img align="center" src="https://github.com/AlmaLinux/build-system/blob/master/images/read-only-build-example.png">

* Build ID, author and when the build was created
* The *Summary* field shows:
    * Project names with links to the branch or tags on the [AlmaLinux Git Server](https://git.almalinux.org/). If the project is created from the Git Server, it'll automatically pull changes from it.
    * Build status for each platform
        * `idle` - build has not started yet, it's in the queue
        * `build started` - build  has started and is currently in the process
        * `excluded` - build was cancelled/stopped 
        * `build done` - build has completed successfully 
        * `build failed` - build has completed unsuccessfully

> **Note:**
> The same status will appear while building tests. If you click on the status it will show you build and test logs.

* Beneath the *Summary* section you can see a few more details about the build:
    * Sign - will show you if the build was already signed and using what key
    * Linked build - will show extra builds used for this build
    * Mock options - will show mock options used for this build

<img align="center" src="https://github.com/AlmaLinux/build-system/blob/master/images/read-only-more-build-details.png">

* If you switch to any platform, you'll see what subpackages and repositories were used for the build, repository links, and available actions (for example, *restart build test task*). 

<img align="center" src="https://github.com/AlmaLinux/build-system/blob/master/images/read-only-build-platforms.png">

> **Note:**
> * Click on the repo link to open the repo.
> * Click on the build status to see the logs.
> * Click on the subpackage to start the download.

## How Can I Find a Build?

The search bar appears after clicking the **loupe** sign.

[[https://github.com/AlmaLinux/build-system/blob/master/images/read-only-search-bar.png|alt=read-only-search-bar]]

The AlmaLinux Build System offers you different options to find/filter a particular build. The more information you provide, the more specific your search will be. The options are:
* Build Author
* Project Name
* Git tag, branch or SRPM (source RPM)
* RPM package name
* RPM package epoch
* RPM package version
* RPM release release
* RPM package architecture 
* Platform
* Build task architecture 
You can also activate the `Build is released` option if needed for the search.

Then press **Apply** or **Reset** in case you need to sill new search options.

## Logs

There are two ways you can open the build and test logs:
* Click on the *status circle* 
* Click on the *build status* after going to the platform in **Details**

Both will show you all the build and test logs. Click on any *.log* file to open information. 

[[https://github.com/AlmaLinux/build-system/blob/master/images/read-only-build-logs.jpg|alt=read-only-build-logs]]

> **Note:**
> In case builds for each platform are failed you can only open logs for the `i686` platform. As it's the first platform to start builds if it fails - builds for other platforms will automatically fail too.

## Signing and releasing

Only AlmaLinux Packaging Team members can sign and release packages. Though an unauthorized user can see a successful or a failed status and what PGP key was used for signing.