Two methods are presented here for installing Cygwin on a Windows machine using a "from scratch" approach, and deals with what packages to install to support running ESP-r. The first method uses material referenced from the document [Installing Cygwin for ESP-r use on a Windows XP computer](http://www.esru.strath.ac.uk/Downloads/ESP-r_Cygwin_binaries/setting_up_cygwin_apr2011.txt) from the [Energy Systems Research Unit](http://www.strath.ac.uk/esru/) at the University of Strathclyde. The second method requires a "local packages" directory from a previous Cygwin install. For first time users, method 1 is suggested.

### Method 1

First, you will need to download the [Cygwin](http://www.cygwin.com/) setup executable. It is recommended for the time being that the 32-bit version is used regardless of what OS you are running. Once this is done, run the setup.exe. When the executable is launched you will be presented with a window that displays the software information and version number. Click "Next" and you will be brought to a window that asks for your installation type, shown in Figure 1. For this method we will be using "Install from Internet." Click "Next" to proceed.

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/cygwin/tutorials/install-cygwin/1_internet.bmp?attachauth=ANoY7cpFMBB1_dLWO4Iq3f-VGwkr2AibNl9ODgbyNReJL36vkbFZrxV7vGodm1Ijd58KXA-axcktN-pTztyl7RWvIdWqGaBeqxKAdUALFYu-K2b_moVh8T49R_HQHTwwnBKSRvHux3k1i_NzT6S2fdED4OwW_fI9rIePYDA6b8ivhMMBrYcBsGUObEFj_f0BViRE6JdG1s2GZktr_NacHkYip19xZ28kG78DVilkBHudq9HIsaz_HXfK3aIYrXNngzRvgw5AkYkO&attredirects=0)
 
**Figure 1: Installation Type**

You will then be prompted to input where you want Cygwin to be installed. This is completely personal preference, but the default should be adequate.

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/cygwin/tutorials/install-cygwin/2_Directory.bmp?attachauth=ANoY7cpxnuyngifsSG2Fhs-_Bcw-s4zapH3Lsk1ae2eRfphRP12S1dIbuZB6rWZu7W3z8jNWwtmYGOfeKM778InBnS7XkzjrHBl6eLbnXP3XYPMeXqSNPnVPv6qRkhzSeENBh5yaQ_9RToR1McazmE2ng1j0xkPDZS0q4ljdt-a7ipRBBk_E72EcVpoeu-GNrtSAZlOzgF_Pyc6lxngqr4O6qRy-TEkwW4mpQ6AOb-RD2XOkuhE2uPujJHjYue3QlH4c2EhsgcMn&attredirects=0)

**Figure 2: Installation Directory**

Once you have defined a destination for your installation, click "Next" and you will be asked to provide a directory to place your install files, shown in Figure 3. This will create a library of the packages you selected to install with Cygwin and will make the process of installing Cygwin on other machines much simpler. As before, the directory you select is personal preference and the setup.exe will create a directory if it doesn't exist.

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/cygwin/tutorials/install-cygwin/3_Create_local.bmp?attachauth=ANoY7coQTKe7WcnTeTkSzLVE41V0GXGS_M1ZY2wdoO8gpKWSnXBwZPQrHA69WR6H06yZVTza0hnMe1aDHvw1FuGr-zQrFOlhearSoXvgGrzLaWOrT7NiahVDE5qdpQw7AOLBX7vu0OIgItTsQKIZB63kJ6U5bOrnBM6oyacIscm7MmSmahpQ-Nr69meU7ZHvJfui9JazvsdCKKduA-KFxBhEltzOw5cwayZnwbJXY5KOZ1_FCuIvr_qT7WwQUZpAmxoA06ZBd2Td&attredirects=0)

**Figure 3: Local Package Directory**

Click "Next" and set your connection type to "Direct Connection" shown in Figure 4.

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/cygwin/tutorials/install-cygwin/4_Select_conn.bmp?attachauth=ANoY7crg3UnF35PhpzyiqLtGJi5lKCvf_vxKdLtKfTcYlbYqQuo_fqrhgbsx26LpcTjmx4DU4VL4i5ddlBG-4-QtGjH307DN7QGN4XXc1u6k96HCVpWoioMcHbsRdUJLLM7jjSYdSSL2PYktL7laQ0-oougFDvG_1wNchWM3NVRGzw75sfeuhDyazojpz5VYDcPV_MKSg_1FIAgCY9x8GL5pyXo9QNa3uoPdE-iBo0Zynxh-KB52WwLqJc_rBBaSzs1zenVxpUII&attredirects=0)

**Figure 4: Connection Type**

You will then need to select a download site (mirror) for your Cygwin packages. Try to select a site that is located closest to you geographically. Uwaterloo is probably a good selection, but again this is left up to personal preference. A list of geographic location of different mirror sites can be found [here](http://cygwin.com/mirrors.html).

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/cygwin/tutorials/install-cygwin/5_mirror.bmp?attachauth=ANoY7co0Vc8vUJvUua_DxWC9H51RXmypeHOZM2TxPX4WGO3RN0CGXHRODz4bDJzgjCNYgyGqEyYu8LnwEbc7sOug-fyeSnSQoKTBGbIwsb6cL1xaUDYYz_7i-JKM5-vogiOap-xwwEsCleSlw0S_j-fodtJZA4-wCAfo2Ouh6vHsDulKU725x2xAQKOarWLgy33CbNiY6d6VR6syy4FW6c31KBrO2YkmmzggcHSPt_vOTPTjFD0ZFzlP1IQtw-QE8sSnRWYWC8nx&attredirects=0)

**Figure 5: Download Site**

Now that a mirror site has been selected, the real fun begins. You need to select what packages you need. _The following list of packages is meant for ESP-r development_, however different package configurations exist for different end uses and are detailed in the [reference material](http://www.esru.strath.ac.uk/Downloads/ESP-r_Cygwin_binaries/setting_up_cygwin_apr2011.txt). The packages are divided into categories (i.e. Admin, Base, Devel, etc) and you can expand the trees to select what packages you want under each category or you can issue an install command for the entire category by clicking on "Default" next to a category and cycling through the install options. "Default" will install basic packages, "Install" will install all packages in a category, and "Reinstall" and "Uninstall" should be obvious.

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/cygwin/tutorials/install-cygwin/6_packages.bmp?attachauth=ANoY7cr8-JfZu8Pvvx7wIyaNW-suVwtkCi7xHRRgX2bnImcEP0-FTZwv5Sn_l2Hx6NReGGBfNL14KI6h6WP9Awi2R75bE99syDhOD5SpIUYs90wuQ3HsLiJuDY_OEpm4W0OZzuXovEaPV6sPfSHmA9YuoDDUB-uZloy8QTU88ZDBcXsECPayixFwVluTK6_0Rtj9RkRZ8j6Gg3xmfS50I5tJNqMiJfOxaPf9bTrmzMbEHZ-cTJqFOysUxwKQxB-Ci1vlvKtU54Eh&attredirects=0)

**Figure 6: Select Packages**

If one of the categories is expanded, you should see something like in Figure 7. If there is a current installation on your machine, the current version of installed packages will appear in the "Current" column. The "New" column lets you toggle between "Skip" which doesn't install a specific package, the latest version of the package to install and the second latest version to install. If you already have a package installed there are additional install options that are not discussed here.

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/cygwin/tutorials/install-cygwin/7_tree.bmp?attachauth=ANoY7crsvtZxIQZh80u4Oc0YmrKolN2s7ijRwwnexfSYw7NqOafU61JS_QVr8zNwVUF0CcjvMOSfBKL7R2sZTRzNZHLISy5KkXcO1gP3gcrMefMe_tMIpt2pJe5rTjeXu1jyjcjeCWutyYRAIcf6esHNQBdz5_VVVthfnVpYjeiajflHn_r42mqBPvD_fIyob68RjGoLQjMpbX1rXulzrsAJHyH6-4IeRoNKDHnENTTkTdpPP7AyKILWFqQHPLemdYoMcze5YN_p&attredirects=0)

**Figure 7: Expanded Category Tree**

The packages required are as follows (as of 2011):

* Accessibility - optional
* Admin - toggle "Install" for category
* Archive - "Default" plus "p7zip", "zip" and "unzip"
* Audio - "Default"
* Base - toggle "Install" for category
* Database - "Default"
* Devel - toggle "Install" for category
* Doc - "Default" plus "man", "pages" and "xpdf"
* Editors - "Default" plus "nano", "nedit" and "vim"
* Games - optional
* Gnome - optional if all you want is the X11 version of ESP-r, otherwise see source material
* Graphics - "Default" plus "ImageMagic", "ghostscript", "jpeg", "libpng", "opengl","tiff" and image libraries
* Interpreters - "Default" plus "expect", "gawk", "m4", "perl"
* KDE - optional
* Libs - Install all packages except "guile" and "tetext"
* Mail -optional
* Math - optional
* Mingw - "Default"
* Net - "Default" plus "openssh", "ping", "inetutils" and "rsync"
* Perl - "Default"
* Publishing - "Default" plus "psutils"
* Python - optional
* Science - optional
* Security - optional
* Shells - "Default" plus "tcsh", "zsh", "xterm"
* System - toggle "Install" for category
* Text - toggle "Install" for category
* Utils - "Default" plus "bzip2", "clear", "cygutils", "file", "gnupg", "keychain", "ncurses", "patch", "time", "units", "util-linux"
* Web - "Default" plus "wget", "wdiff", "cadaver", "neon"
* X11 - toggle "Install" for category then try removing all 100 dpi fonts and "qt" items

_Note:_ There are certain dependencies between packages and the setup.exe will automatically select or unselect packages for installation to reflect these dependencies. Do not be alarmed if selected packages change when you review your selections. The best method is to work from Accessibility to X11, then go back to ensure the packages that have been specifically referred to in the list above has not changed.

Click "Next" and Cygwin should begin to install your selected packages.

### Method 2

This is the more kindlier, gentler method. Here you will be using local packages have been pre-selected for you from a previous installation of Cygwin. When you boot up the setup.exe, select "Install from Local Directory" in the "Installation Type" window.

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/cygwin/tutorials/install-cygwin/1_local.bmp?attachauth=ANoY7cpwEygcc1FdZ0_jJ3N2CM2b6zVYzf2C3Jyb2ZiAWmegnmiig_eyeZDaadk3HRePk7g9g-XWBd2lsfmDHBEBIrrxFDDMd86ja5YW1gPj__qYfRuuysDap5XYXvY3GF1XPoo_oyiN14ZaEwZkHIytsHqOnXLsJjV0Zbhh_HjE_960x7mR3CVT4FKnb6-lbLqYaVHK2lS2DPtRru2KlSlK9X6yQiNE-KPSW1zuVtSeTWQLpd71KMjv1TXryxH-vWqRsfOdbA7O&attredirects=0)

**Figure 8: Installation Type - Local**

Same as in the first method, you will be asked to select a directory to install Cygwin to. You will then be prompted to provide a path to a local package directory, shown in Figure 9. This package directory can be obtained from a previous installation you have done or from SBES members and contains the packages you will need to run ESP-r.

![](https://71135a1e-a-62cb3a1a-s-sites.googlegroups.com/site/sbeswiki/cygwin/tutorials/install-cygwin/9_local.bmp?attachauth=ANoY7cr4RdaOD82VxBoyxUnTF0FK7bdQOEvFebgZdVskITsePwhoTQraEEyD4wXhOgZ9LdagjiWXtmqcAGPK822fT9QoqUBtMzADyODdsemD44FFfW_aIiD-jTJAvVhLWLHrU58aV2k3mpmz0iDXlqhj6S8mb8Uh4YewEYqGG-ERQ-GVlA_c4a86aFN8cTfqlQapL4Ag0tgxWJY3iftb46_reZ3NOJMcjgHgQxaXikUz1aJmY3SLu9c1R6hyP0VKRwKpnSU-3Szx&attredirects=0)

**Figure 9: Local Package Directory**

You should now see a window similar to Figure 6. Ensure that the top of the packages tree does not say "No packages found." If it does than proceeding with installation will only result in a base installation of Cygwin that does not support ESP-r. You will need to ensure the path to the local directory is correct and that you are using the proper local packages. 

Once the proper local packages are loaded in, click "Next" and Cygwin should install.