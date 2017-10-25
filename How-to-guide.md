## Intro

Most of the time you need to tweak the _setup.iss_ file because of different Windows version checks and the inclusion of your required dependencies.

If a dependency (product) is not installed, the script checks if the product's setup exists inside the dependencies directory which is configurable in _products.iss_. By default, it is _.\MyProgramDependencies_. If it does not exist there, the script tries to download it (except for Windows service packs). This means a support for offline installing via CD or DVD is also possible. You can also package all dependency installers into the final setup.exe getting rid of external directories (for an example see _directxruntime.iss_).

The installation routine of the dependencies is automatic, and they run in quiet or semi quiet mode. Therefore no user interaction is needed (except for Internet Explorer 6).

This setup script uses _[CostumMessages]_ so that you can easily add multilanguage support to your setup and easily configure settings (like the offline dependencies directory) without looking at the _[Code]_ part.

## Environment

* First of all, you have to download [Inno Setup](http://www.jrsoftware.org/isinfo.php) installer itself
* Then, you have to [download](https://github.com/stfx/innodependencyinstaller/archive/master.zip) this repository or clone it

## Steps

* Open the _setup.iss_ file
* Comment out product defines to disable installing them and leave only products that need to be installed 
 
    `#define use_vc2015 <-- Visual C++ Redistributable 2015 will be attempted to install`  
    `;#define use_vc2015 <-- commented out and will not be attempted for installation`

    _Note: Please refer to the [supported products list](https://github.com/stfx/innodependencyinstaller/wiki/Supported-products-list) for details._

* Modify other sections like _[Setup] [Files] [Icons]_ as necessary

    _Note: Please refer to the [Inno Setup's help](http://www.jrsoftware.org/ishelp/) for details._

* Build setup using [Inno Setup](http://www.jrsoftware.org/isinfo.php) compiler.