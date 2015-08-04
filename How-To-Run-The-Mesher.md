_Please NOTE this wiki is under construction._
_If you can correct the information, please do._
_If you don't have permissions, then file an issue in this repo._


##Requirements
 * CGAL's latest available version (4.6 at July 2015) that includes the ```cgal_create_CMakeLists``` script and the parallel programming libraries. In Ubuntu and Linux Mint you will need to set up the right repository (others only go as far as 3.9(precise) or 4.2(trusty)), like this:

 ```
sudo apt-add-repository  "deb http://debian.cgal.org jessie main"
sudo apt-get update
```

 See [here](http://www.cgal.org/FAQ.html#debian_packages) for more information.

 Once this is done, you should be able to install the latest version by doing: 
 ```
sudo apt-get install -y libcgal-dev 
```

 You can check it went well and you have the version you want by doing:
 ```
sudo apt-cache policy libcgal-dev
```


##Mesher installation 

1. Clone the Mesher repo to my workspace directory in your Linux workstation:
 ```
ssh raquel@128.40.160.112
cd ~raquel/work
git clone git@github.com:EIT-team/Mesher.git
```

2. Change the contents of Mesher_plus_Rat.cpp like this:
 * Point or was named using a reserved word which made g++ complain, so I renamed it to origin.
 * Includes that refer to headers in current folder need to change from include <input_parameters.h> to include "input_parameters.h" for the build to look for them in the right place.
 * Comment out the call to save_matlab since the CMake config files need to be modified in order to find the necessary matlab libs.

3. Configure the CMake stuff linking properly CGAL's ImageIO and build executable:
 ```
cd Mesher
cgal_create_CMakeLists -c ImageIO
cmake .
make
```

##Run the Mesher
If previous steps were successful, you will find an executable in the Mesher folder. You'll only need to do:

```
./Mesher_plus_Rat
```

To execute it with your input files, do:

```
XXXXXXXXXXXXXXX
```

This is a sample output:

```
 Reading the input file:
-facet angle = 30
-faced distance= 0.2
-cell radius edge ratio = 3
-cell fine size = 1
-cell coarse size = 3
-preserve elements with fine size (perc. from the border)= 1%

-electrode radius = 0.3
-mesh size near the electrode = 0.1
-make lloyd = 0
-make odt = 0
-make exude = 0
-make perturb = 0
-time limit = 180
Error opening electrode file: No such file or directory
 Reading the Image file...
 Meshing with initial mesh...
 Optimising:
 Saving the mesh into matlab file...
 ALL DONE, press any key! :)
```