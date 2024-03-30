Termux uses apt and dpkg for package management, similar to Ubuntu or Debian.

== Limitations ==

Termux does not support use of packages from the Debian, Ubuntu and other Linux distribution repositories. For this reason do not attempt put these ones into your sources.list or manually installing their .deb files. See [[Differences from Linux]] to learn why.

Additional restrictions:
* Only single architecture is supported at the moment. You can't have both 64 and 32 bit packages installed at the same time.
* Apt usage under root is restricted to prevent messing up ownership and SELinux labels on Android /data partition.
* Downgrading is not supported. In order to reclaim disk space, we do not keep history of package versions.

== Using the package manager ==

We strongly recommend to use a <code>pkg</code> utility instead of <code>apt</code> directly. It is a wrapper that performs a number of tasks:
* Provides command shortcuts. Use "pkg in" instead of "pkg install" or "apt install".