The source code is written modular and is structured as follows:

* _setup.iss_ file contains the basic setup where you include the modules (products) you need. They need to be included at the top like `#include "scripts\products\dotnetfx11.iss"` and then you only have to call their main function inside the _[Code]_ part like `dotnetfx11();`
* _bin_ folder contains the final output of the installer
* _src_ folder contains the application files of your program
* _scripts_ folder
    * _products.iss_ file contains the shared code for the product scripts
    * _products.pas_ file contains the actual code of products.iss
    * _isxdl_ folder contains the [downloader DLL](https://sourceforge.net/p/istool/code/HEAD/tree/) for the setup (if there is something to download) and its language files (e.g. german.ini). This is the place where you can put your language files for the isxdl downloader in
    * _products_ folder contains the scripts for products which are required by the application (e.g. .NET Framework 2.0). Please refer to the [Supported products list](https://github.com/stfx/innodependencyinstaller/wiki/Supported-products-list) for details.

![Product structure](https://cloud.githubusercontent.com/assets/10548881/26322036/f8af63ea-3f31-11e7-9378-5184becc970e.jpg)