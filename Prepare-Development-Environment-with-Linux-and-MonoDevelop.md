Use Mono. Xamarin offer packages for the various Linux distributions, at http://www.mono-project.com/download/#download-lin

You can download MonoDevelop for Linux here: http://www.monodevelop.com/download/

Fedora even has uptodate packages within the release Fedora 23. See for details: https://developer.fedoraproject.org/tech/languages/csharp/mono-installation.html

Fedora 23
-----

    dnf install mono-core monodevelop xsp

Ubuntu 12.04
----

According to http://www.mono-project.com/docs/getting-started/install/linux/#debian-ubuntu-and-derivatives

```
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list
echo "deb http://download.mono-project.com/repo/debian wheezy-libtiff-compat main" | sudo tee -a /etc/apt/sources.list.d/mono-xamarin.list
sudo apt-get update
apt-get install mono-devel monodevelop
```

Please note that there is no WPF editor, so for the client UI section of the workshop you can experiment with GTK# instead!