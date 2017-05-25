## Pack the dependency into your setup.exe

You have a few ways to distribute the dependency installers. 
By default, the dependency will be downloaded from the official website once it is defined as required in the _setup.iss_. Another way is to distribute the 3rd party installers with your own installer by putting them into _.\MyProgramDependencies_ folder. In addition, you may pack the dependency into a single _setup.exe_ file. To do so you need:
* Include 3rd party installer by defining the source in your _setup.iss_ or in the appropriate _product.iss_ file  

    `Source: "src\dxwebsetup.exe"; Flags: dontcopy`

* Call the ExtractTemporaryFile() function before AddProduct()  

    `ExtractTemporaryFile('dxwebsetup.exe');`

    _Note: take a look at this [example](https://github.com/stfx/innodependencyinstaller/blob/master/scripts/products/directxruntime.iss)._