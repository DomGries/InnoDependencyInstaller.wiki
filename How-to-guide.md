## Intro

Most of the time you need to tweak the _setup.iss_ file because of different Windows version checks and the inclusion of your required dependencies.

If a dependency (product) is not installed, the script checks if the product's setup exists inside the dependencies directory which is configurable in _setup.iss_ (default: _.\MyProgramDependencies_). If it does not exist there, the script tries to download it. This means a support for offline installing via external drive is possible. You can also package all dependency installers into the final setup.exe getting rid of external directories (for an example see _directxruntime.iss_).

The installation routine of the dependencies is automatic, and in quiet or semi quiet mode. Therefore no user interaction is needed.

This setup script uses _[CostumMessages]_ so that you can easily add multi-language support to your setup and easily configure settings (like the offline dependencies directory) without looking at the _[Code]_ part.

## Steps

1. Download and install [Inno Setup](https://www.jrsoftware.org/isinfo.php)
2. Download and extract [this repository](https://github.com/stfx/innodependencyinstaller/archive/master.zip) or clone it
3. Open the extracted _setup.iss_ file
4. Comment out product defines to disable installing them and leave only products that need to be installed 
 
    `#define use_vc2015 <-- Visual C++ Redistributable 2015 will be attempted to install`  
    `;#define use_vc2015 <-- commented out and will not be attempted for installation`

    _Note: Please refer to the [supported products list](https://github.com/stfx/innodependencyinstaller/wiki/Supported-products-list) for details._

5. Modify other sections like _[Setup] [Files] [Icons]_ as necessary

    _Note: Please refer to the [Inno Setup's help](http://www.jrsoftware.org/ishelp/) for details._

6. Build setup using [Inno Setup](https://www.jrsoftware.org/isinfo.php) compiler