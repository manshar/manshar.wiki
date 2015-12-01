We are using [Postgres][Postgres] data base, and [PhantomJS][PhantomJS] as a part of testing the javascript application. In this document you will find the instructions for installing them besides [NodeJS][NodeJS].

####Table of contents:
* [OS X users](#OSX)
    * [Installing Postgres](#OSX-Postgres)
    * [Installing NodeJS](#OSX-Node)
    * [Installing PhantomJS](#OSX-Phantom)
* [Ubuntu users](#Ubuntu)
    * [Installing Postgres](#Ubuntu-Postgres)
    * [Installing NodeJS](#Ubuntu-Node)
    * [Installing PhantomJS](#Ubuntu-Phantom)
* [Windows users](#Windows)
    * [Installing Postgres](#Windows-Postgres)
    * [Installing NodeJS](#Windows-Node)
    * [Installing PhantomJS](#Windows-Phantom)

<a name="OSX"></a>
##For OS-X users:
This is very easy using [Homebrew](http://brew.sh/), Homebrew is the best package manager out there for OS X.
```sh
ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"
```
<a name="OSX-Postgres"></a>
###Install Postgres:
```sh
brew install postgresql
```
<a name="OSX-Node"></a>
###Install NodeJS:
```sh
brew install nodejs
```
<a name="OSX-Phantom"></a>
###Install PhantomJS
```sh
brew update && brew install phantomjs
```


<a name="Ubuntu"></a>
##For Ubuntu users:

<a name="Ubuntu-Postgres"></a>
###Install Postgres:
Ubuntu includes PostgreSQL by default. To install PostgreSQL on Ubuntu just type this command:
```sh
$ sudo apt-get install postgresql-9.3
```
You can find more useful information [here](https://help.ubuntu.com/community/PostgreSQL).

<a name="Ubuntu-Node"></a>
###Install NodeJS:
Follow [these](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager#ubuntu-mint) instructions:
```sh
$ sudo apt-get install python-software-properties python g++ make
$ sudo add-apt-repository ppa:chris-lea/node.js
$ sudo apt-get update
$ sudo apt-get install nodejs
```
Or if you're using a different Linux distribution, you can follow the instructions given [here](https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager).

<a name="Ubuntu-Phantom"></a>
###Install PhantomJS
Recommended: follow these steps: ```https://gist.github.com/julionc/7476620```

or

Use ```wget``` to fetch the correct package from [here](http://phantomjs.org/download.html).  

For example, if you're using a 64-bit architecture:
```sh
$ wget https://phantomjs.googlecode.com/files/phantomjs-1.9.2-linux-x86_64.tar.bz2
$ tar xvjf phantomjs-1.9.2-linux-x86_64.tar.bz2
$ cd phantomjs-1.9.2-linux-x86_64
$ sudo ln -sf `pwd`/bin/phantomjs /usr/local/bin/phantomjs
```


<a name="Windows"></a>
##For Windows users:
Windows.. easy, sometimes tricky!.

<a name="Windows-Postgres"></a>
###Install Postgres:
Download the installer from [here](http://www.postgresql.org/download/windows/), install it, done!.

<a name="Windows-Node"></a>
###Install NodeJS:
Just like Postgres, you can easily download the installer from [here](http://nodejs.org/download/).


<a name="Windows-Phantom"></a>
###Install PhantomJS:
Well, installing Phantom on Windows is a little tricky. But you can just follow these steps and everything will go well..
 1. Download the zip file from [here](http://phantomjs.org/download.html.
 2. Unzip it to any location. For example ```C:\phantomjs```.
 3. Add ```;C:\phantomjs\bin``` (or the correct path if you unzipped somewhere different) to the end of your PATH environment variable (you can find your environment variable following [these](http://support.microsoft.com/kb/310519) steps).



[Postgres]: http://www.postgresql.org/
[NodeJS]: http://nodejs.org/
[PhantomJS]: http://phantomjs.org/