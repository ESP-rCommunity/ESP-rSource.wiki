[MinGW](mingw.org) is a "Minimalist GNU for Windows" used to build ESP-r in Windows and can be downloaded [here](mingw.org). Detailed below are instructions for installing MinGW and the appropriate libraries required to install ESP-r with xml and graphic user interface. The GTK+ libraries and other libraries are needed for the Windows GUI, and setup instructions are provided below as well. A special thanks to Francesca for providing the bulk of the material here. _Note:_ What is detailed below was for Windows XP 32-bit, results are not guaranteed for other versions of the Windows OS.

Also, if your Windows user account contains spaces (ex. User: John Smith), MinGW will be confused when setting paths to your home folder. The workaround is to create a new folder with no spaces at  C:/MinGW/msys/1.0/home (ex. C:/MinGW/msys/1.0/home/John). Then, whenever you launch the MinGW Shell your first command will be to change your working directory using cd ../John. Every reference in this document to <USER_NAME> will be this new folder.

### MinGW Base Install

* The most stable version for ESP-r and Harmonizer applications is mingw-get-inst-20111118
* Run the installation executable. When you get to the Repository Catalogues window, select **Use pre-packaged repository catalogues**

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/mingw/min1.bmp?attachauth=ANoY7cr0sgUvz_3a52mG8zAqvwru1XbiMcupQS7sj8zzWEzyB6twOM4E-8FPN4LyQ3j0G7wqQbV5q1bJh9k5xFmJGyppharTeRtSVKkhZW6V4gwynWdkkHoPrrCtEHjxK9JNRcFYrfYjiZgbCREMy9rVeTXQYQ7VPkSI08iAhnnSzQ9tl7h7B1fFF6vbDWXB9Box3WEfZ-BBy46U9q_XuDsHEornk9K6dA%3D%3D&attredirects=0)

**Figure 1: Repository Catalogues**

* Accept the default install location of C:\MinGW
* Under **Select Components**, install the entire "MinGW Compiler suite" and "MinGW Developer Toolkit"

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/mingw/min2.bmp?attachauth=ANoY7cohdGPvQDr_QSJggcpAG0kl02mgSU5CljOYTPSlbn4r-m3w2qu2kmNAB1Prtmro-RxasZMCpMoKRXn8s9TKBl_BBPcmcOFliNNkGPtJrQ7Xiudu1MzypY1ExaIIwWeOlb8IC7K_e8Yxvjr5suXVj64m9-choCqPKKmMl5eY2oEdm53f-e-UJsIgBJTDnRK12KwEZHPngZWjWznah7hqPT5jhkY1dA%3D%3D&attredirects=0)

**Figure 2: Repository Catalogues**

* Then proceed with the install. A Windows command prompt should open to detail the installation progress

### GTK+ Toolkit

The GTK+ toolkit is required to created the graphical user interface in ESP-r. It can be installed for free [here](http://www.gtk.org/).

* At  http://www.gtk.org/, click on the "Download" tab then Windows 32-bit (_Note:_ if you have a 64-bit machine you would probably install the 64-bit Bundle, but experimentation is up to you)
* Scroll down to the page and download the "all-in-one bundle"
* Create a new folder at C:\GTK
* Extract the all-in-one bundle.zip to the new folder created in the above step
* You will then need to update the PATH environment variable in Windows. To do this, navigate to Start->Control Panel->System->Advanced System->Environment Variables

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/mingw/min3.bmp?attachauth=ANoY7crRJLHHq_foaCirQlcTch0z6QDDhMTfm3S4qYXca2VCabXQhEcy_GF37cqYOCJVMpUD_EdUjoyEaPt2xUvL9QdKu3kXz0GYtZQQtT0idHhI9AfjB0IKHqGTXCO_QhK18-dECBH4OWluMyYM9Uh8qg1zDY8W5nHmCPpHVerz3knCTydbDZc0_0fXmznhrr9i8F_CNaXnjb4eVxD2bKoupXKi8FvjWQ%3D%3D&attredirects=0)

**Figure 3: Environment Variables**

* Select the **PATH** variable and click "Edit"
* Append the "Variable value" with the following paths, separating each with a semi-colon
     * C:\GTK\bin;
     * C:\MinGW\msys\1.0\lib;
     * C:\MinGW\bin;
     * C:\ESRU\esp-r\bin;

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/mingw/min4.bmp?attachauth=ANoY7cq3oRuC2b242R0ZKSXnqndHsdtsLAyYUH1wwbBMee_oTB7ZZRqowsyPHDWiya16pD51fdJnxgSfWqoNx8T49mao0wV5zVkIvd31PM9LBdiiyMT4ginYX4715rlqE2NdYl3es9cVORcu-wO88lnSvskPVwizHINZ9zn6ZvR85_FDZhVhDVowqZvmnqx9QAZLFCHjQ-MTdovG88tQYa-Wy6H5jJAVlw%3D%3D&attredirects=0)

**Figure 4: Variable Value**

* Under "System Variables" click "New"
* The new variable name is **PKG_CONFIG_PATH**
* The variable value is **C:\GTK\lib\pkgconfig;C:\Esru\esp-r\bin;C:\GTK\bin;C\MinGW\bin**

* Now it's time to test MinGW and GTK+
* Launch the MinGW shell. This should be at  Start->Programs->MinGW->MinGW Shell (It would be useful to create a desktop shortcut. Do this by right-clicking on "MinGW Shell" and click on "create shortcut" Then click and drag the new shortcut from the menu to the desktop and rename it accordingly)
* In the shell type "gtk-demo"
* If everything is installed correctly you should get something like Figure 5.

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/mingw/min5.bmp?attachauth=ANoY7cqwJ7GCWaOxMJuZEQqGAPhQCy5lpKXlOL81dpRiWdyUihQ29K_MULYP0R4pEtxyQhn76m8ZBFyd4CWGt-_fCd4vgoPeIkB6Gkgto7gONtrmixxlNjt9JeAhw-LAkoHDA4otLCWsPdLhzakJSuQV7Kh3DMjv-3DZHaffi2atqDKIs8dVXwlaYg98yV9cPi6mohcGW5dw17giUGB6AsmKiBvc7MrqjA%3D%3D&attredirects=0)

**Figure 5: GTK+ Demo**

* If nothing shows up, double check your **PATH** variable
* You can check if your compiler installed with the "which gfortran" command

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/mingw/min6.bmp?attachauth=ANoY7crUtXzzbiYjWNdudsViNfyxMbwEPQDG7wD39HlQpV5xuORXnfZ95QMYSdACQgfaQvm9sAA6dii4sWd7XyXxxOz5wdIRqfhbt32Pk6QxwGH5oCRVAVQ7ieHA32gAPmUv_N-FZXYuU79bIbE_eYaKgN8Fhczrw7rsKnt2cMn8C9YWzdokXFopDovqYl88QSO9DZ2vsZcF9Sd7IOzgGm1cOnc41SvaQQ%3D%3D&attredirects=0)

**Figure 6: Installed Compiler**

* Once all the tests check out, close the shell

### Installing Libraries for XML Output

Download the following pre-compiled libraries from [here](http://xmlsoft.org/sources/win32/).

* iconv-1.9.2.win32.zip
* libxml2-2.7.8.win32.zip
* libxslt-1.1.26.win32.zip
* zlib-1.2.5.win32.zip

In each zip folder, copy the contents of **bin**, **include** and **lib** into the corresponding C:/MinGW and C:/MinGW/msys/1.0 folders. For the include files in libxml2, you need to create duplicates with file name libxml so there is two folders under C:/MinGW/include/ and C:/MinGW/msys/1.0/include/, one called libxml and one libxml2 both with identical contents.

Download the [additional lib files](https://sites.google.com/site/sbeswiki/mingw/MinGW_lib_files.zip?attredirects=0&d=1) and place those files in C:/MinGW/lib and C:/MinGW/msys/1.0/lib. If one of the files already exists, do not replace it.

The final step is to copy zlib1.dll, libxml2.dll, libxslt.dll and iconv.dll from their respective bin folders to C:\WINDOWS

### Subversion

MinGW does not come pre-installed with Subversion, however it is simple to set up.

* Download [svn-win32-1.7.2.zip](http://sourceforge.net/projects/win32svn/files/1.7.2/svn-win32-1.7.2.zip/download)
* Open the zip file and copy all the contents of bin folder to C:\MinGW\msys\1.0\bin