Welcome to the docbookrx wiki!

## Installing Daps and additional requirements(novdoc and geekodoc) for doc development on Leap 42.3
1. #### Add the following repositories to your openSUSE Leap installation:

```
sudo zypper ar http://download.opensuse.org/repositories/Documentation:/Tools/openSUSE_Leap_42.3/ doc-tools 
sudo zypper ar http://download.opensuse.org/repositories/Publishing/openSUSE_Leap_42.3/ doc-publishing
```

2. #### Ensure the package `java-1_8_0-openjdk-devel` is installed:
```
sudo zypper in java-1_8_0-openjdk-devel
```

3. #### Install Daps: 
```
sudo zypper in daps
```

4. #### Uninstall the conflicting font when the error occurs by selecting option (1) deinstallation.

5. #### Install novdoc and geekodoc:
```
sudo zypper in novdoc geekodoc
```

6. #### Check daps version from the command line with:
```
daps --version
```
_This concludes installation of documentation tools and packages._

## Installing Asciidoctor
1. #### Open a terminal and type the following command: (you may need sudo depending on your ruby env.)
```
gem install asciidoctor
```

2. #### If the asciidoctor gem installed  successfully, the asciidoctor command line interface(CLI) will be available on your PATH. To confirm that is is available execute:
```
asciidoctor --version
```

## Using Asciidoctor to output Docbook 5 XML

## Using Daps to convert Docbook XML => PDF and HTML
