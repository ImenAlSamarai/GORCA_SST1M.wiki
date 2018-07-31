Welcome to the GORCA_SST1M wiki!
Authors: 
Alessio Porcelli, Imen Al Samarai 

# GrOptics and CARE: the GORCA package

This page contains all the information and a simple tutorial to use the GrOptics and CARE simulation chain. In the package, three softwares are used:

## CorsikaIOreader
    It is a software created by Gernot Maier (gernot.maier AT SPAMFREE desy DOT de). It reads in the Cherenkov photons simulated with CORSIKA and applies atmospheric absorption, return an ASCII table in GrISU format (readable by GrOptics).

## GrOptics
    It is a software created by Charles Duke (duke AT SPAMFREE Grinnell DOT edu), based on ROOT, (​https://root.cern.ch) to simulate the ray tracing of gamma rays. 

## CARE
    It is a software created by Otte A. Nepomuk (nepomuk.otte AT SPAMFREE gmail DOT com), based on ROOT, (​https://root.cern.ch) to simulate camera response, including FADC saturation, SiPM, etc. 

The software chain is:

    CorsikaIOreader to read a CORSIKA file, transform the information in GrISU format and pipes it in GrOptics (currently version in the package: 1.4.2);
    GrOptics to simulate the ray traces of the photons from the shower to the camera;
    CARE to simulate the camera response to the photons traced by GrOptics. 


## Installation

GORCA has an automatic installer script in python: setup.py. It builds the local configuration files (.ini files in Run folder), create the parent folders for output and temporary data, and finally install all the softwares (CorsikaIOreader, GrOptics and CARE). Go into the GORCA home folder and run

python setup.py install

and follow the instructions (if python has the readline module, the input will be CLI browsable).

The GORCA home path (called $main_dir in the configuration files) will be found automatically, identified as the same folder of setup.py. Then it will be asked to specify the parent paths for output and temporary data, (for example /work/se3/$USER/GORCA_output and /work/se3/$USER/tmp respectively). The defaults are the GORCA home path.

After that it will be asked to specify the path to the root file. By default it is the $ROOTSYS, if the setup.py finds it, but there is still the possibility to specify a different version. If setup.py doesn’t fine $ROOTSYS, a warning is printed and the default will be the $HOME directory.

Finally the name of the GrOptics and CARE versions will be asked. Specify groptics_SST1M_geo and CARE. To be noted that the local configuration files will try to find the GrOptics and CARE folders starting from the GORCA home; therefore, if a custom CARE version, for example MyCARE, is built in the previous directory, it must be specified a ../MyCARE when the name of CARE is asked.
setup.py

Usage:
  python setup.py [ help | version | install ]
  python setup.py [ -h | -v | -i ]
  python setup.py [ --help | --version | --install ]
or, after a 'chmod +x setup.py',
  ./setup.py [ h | v | i ]
  ...

If no argument are given, only the local configuration files are generated. To install all the softwares it is necessary to specify the command install. Other possible commands available are help (to print the help and the script version) and version (to print only the version). To be noted that the in the version will be also shown which python is used to run the script: setup.py is both python 2 and 3 compatible. These 3 commands might be called also as options: -i/--install, -h/--help and -v/--version respectively.

Example run: (Remark: Use Python 2.7.* or higher)

python setup.py install

[...]
 --> Main path identified as '/work/se3/$USER/GORCA'

  * Parent location for the outputs? [/work/se3/$USER/GORCA] /work/se3/$USER/GORCA_output
 --> Output path defined as '/work/se3/$USER/GORCA_output'

  * Parent location for the temporary files? [/work/se3/$USER/GORCA] /work/se3/$USER/tmp
 --> Temporary path defined as '/work/se3/$USER/tmp'

  * Where is located your root? [/work/app/root]
 --> ROOTSYS denfined as '/work/app/root'

  * How is named your default GrOptics? [GrOptics] groptics_SST1M_geo
 --> GrOptics installation is named 'groptics_SST1M_geo'

 * How is named your default CARE? [CARE] CARE_SST1M
 --> CARE installation is named 'CARE_SST1M'


# GrOptics dedicated page
 

For details on GrOptics, visit the website ​http://otte.gatech.edu/care/tutorial/. In this page will be discussed how it works within the GORCA framework and some of its results  
 

In the groptics_cfg folder there are templates of the configuration files for GrOptics. The real configuration files will be automatically built by the script groptics.sh inside the Run folder, substituting properly all the words inside @ delimiters.

There are four configuration files needed to run GrOptics, all built through the templates SST-1M.pilot, SST-1M.array, SST-1M.cfg and SST-1M.geo.

The first one is the steering pilot file, to set the main behavior of GrOptics, such as input file, limit on the number of showers, wobble, logs, seeds, etc. But more important, there is defined the file name needed to describe the telescope array, which is, in GORCA case, produced by the SST-1M.array template.

Inside this second file there is the specification for the telescope factory (i.e. if the telescope is a Davies-Cotton type -DC, as SST-1M- or what else) that must be used, the array configuration, and some more advanced settings. The telescope factory (keyword TELFAC) point to a configuration file, built by the SST-1M.cfg template in the GORCA case.

This third one has a lot of technical details for the telescope array, the location of the camera, characterization on the mirrors (both geometrical and physical) and the location of the configuration file for the geometry description of the telescope structure, produced by the file SST-1M.geo in the GORCA case.

The last template produces the description of the telescope structure, fundamental when the shadowing effects are considered.  

For details on the advanced settings and the keywords inside the files, read the guide UsersGuideGrOptics.pdf in the GORCA main folder.

However, for normal running, there is no need to change these templates. It is better to prepare a python setting file as the examples, in the folder, called single.py, mc-sst_ring1.py, mc-sst_ring2.py, mc-sst_ring3.py, mc-sst_ring4.py and mc-sst_ring5.py. The first one is the setting for a single telescope, the others are for a mini array of 7 telescopes equidistantly sited (one central plus 6 as an hexagonal ring), for 5 different distances (150, 200, 250, 300 and 350 meters). How these kind of files work is explained in the next sub section: Python setting files

The last file, dev_atm_trans_2000_1_10_0_0_2000.dat, is still a work in progress. It is not yet ready to be used and must still be prepared. This file is meant to describe the atmospheric absorption for the CTA site. When the script groptics.sh runs, firstly create folders and configuration files, then takes the CORSIKA input file, traslates it in GRISU format executing corsikaIOreader (in corsikaSimulationTools folder) and finally parses the result into GrOptics. This translator, which requires a mandatory configuration file for the telescope array (it will be the same telescopes.corsikaIO produced by the python setting file and used to generate the configuration file from the SST-1M.cfg template, see next sub section), might have options for atmospheric behavior. dev_atm_trans_2000_1_10_0_0_2000.dat is meant to work exactly for this options. For further details, visit the website ​http://otte.gatech.edu/care/tutorial/.
## Python setting files

These setting files contains all the common information useful to build the configuration file: they create text files with information used to fill the templates. This setting are independently runnable, to see what kind of text file will be created:

python <python setting file> <path where to save>

The produced files are telescopes.arraytel (which will fill SST-1M.array with the array information), telescopes.mirrors and telescopes.corsikaIO (both of which will fill SST-1M.cfg with the mirror and array information, respectively, moreover the latter will be the configuration file for the corsikaIOreader executable).

Inside these python files, there are declared several variables: array, arraystruct, mirrors, reflectivities and arraytel_format.

Usually only array should be modified, since it is the description of the telescope array setting: all will be build by consequence. The format to be used is the same explained in ​http://otte.gatech.edu/care/tutorial/ for the corsikaIOreader configuration file: only the lines with a * at the begin are considered, TLLOC is the keyword for a telescope location and the columns are telescope ID, X, Y, Z (in meters, towards east, nord, up, respectively), rotation offset, pointing x-offset and pointing y-offset. Part of the text is the commented description of this definition (that will be copied as well in the configuration files). Following the single.py case as example

array="""Telescope location in the field (TLLOC) the parameters are:
   -the telescope identification number 
   -the X (oriented towrd east) location cordinate in meters. 
   -the Y (oriented toward north)location cordinate in meters. 
   -the Z (oriented toward up) location cordinate in meters. 
   -the telescope rotation offset in meters.
        The telescope rotation offset is the distance below the focal point
        of the mirror along the optical axis about which the telescope
        rotates. (intersection of the elevation and azimuth axis)
        #AP: Offset to locate the position of the rotator, moving along the
        #    position axis with the 0 in the focal point. >0 toward the mirror.
        #    i.e.: rotation point in the center of the mirror => focal length
   -the pointing offset in the x direction
   -the pointing offset in the y direction

 coordinates taken from CORSIKA card, in which the
 coords are X(North), Y(West), Z(down). To be consistent I exchanged
 X <-> Y and changed sign to this new X. Z is set as 0.

* TLLOC   1       0.0       0.0       0.0  5.6  0.0  0.0
"""

arraystruct is for advanced uses of this kind of configuration and it is a list of the possible telescope factories: each list element is a tuple of (<N. of telescopes>, <factoryType>, <print_mode>). To set "all telescopes", the string 'len(telescopes)' must be written as <N. of telescopes>. The default case, used by both single.py and mc-sst_ring*.py, is

arraystruct = [('len(telescopes)', 'DC', 0)]

means that only one factory is simulated: all telescopes are Davies-Cotton type with no printing mode (see arraytel_format), used by both single.py and mc-sst_ring*.py.

mirrors is a tuple of 4 elements. The first one is the help for the mirror design (keyword MIROR), and the second is a list of mirror design settings, one element for each telescope factory (corresponding to the list element in arraystruct). The third and the fourth elements of the tuple have similar structure, but for the mirror element characterization (keyword MIREL): the third is the help and the fourth is a list of mirror elements per each of the telescope factory. The current configurations are the standard for the SST-1M characterization. However, they could be modified to introduces mis-alignment, blur, degradation effect or to test new reflectivity curves (see reflectivities variable). Following the default configuration as example (used by both single.py and mc-sst_ring*.py):

mirrors=("""Mirror design (MIROR). The parameters are 
   -the telescope identification number
   -the mirror radius in meters
   -focal length in meters
   -the focusing error in meters (>0 when camera is too 
        far away from the dish)
   -the mirror type (1=DavisCotton) 
   -the number of mirror elements. 
#AP: Set according to the TDR (23Mar2015)""",
["""
* MIROR   {telID:>2} 2.0 5.6   0.0 1 18
"""],
"""Mirror element (MIREL) characterisation. For each we have 
   -the telescope identification number
   -the mirror element identification number
   -the element shape (1=circular, 2=hexagonal)
   -the rotation angle of facet dir. in tel.plane 
   -the external radius 
   -the curvature radius 
   -the x position of the element on the dish (in meters)
   -the y position of the element on the dish (in meters)
   -the maximum mis-alignement in degrees
   -the maximum blur radius in degrees
   -the degradation factor (1.0=perfect 0.0=missing)
   -the reflectivity curve identifier

     Note that the mirror misalignment and blur radius will together influence 
     the PSF 

#AP: taken from mirror_DC4m_78cm_s2cm_f5.600_nocent.dat in sim_telarray.
#It is assumed without mis-align., no blur and perfect (no degrad.)""",
["""
* MIREL   {telID:>2}  1 2   90.0   0.45   11.2    0.0   -1.6    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2}  2 2   90.0   0.45   11.2  0.693   -1.2    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2}  3 2   90.0   0.45   11.2  1.386   -0.8    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2}  4 2   90.0   0.45   11.2 -0.693   -1.2    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2}  5 2   90.0   0.45   11.2    0.0   -0.8    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2}  6 2   90.0   0.45   11.2  0.693   -0.4    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2}  7 2   90.0   0.45   11.2  1.386    0.0    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2}  8 2   90.0   0.45   11.2 -1.386   -0.8    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2}  9 2   90.0   0.45   11.2 -0.693   -0.4    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2} 10 2   90.0   0.45   11.2  0.693    0.4    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2} 11 2   90.0   0.45   11.2  1.386    0.8    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2} 12 2   90.0   0.45   11.2 -1.386    0.0    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2} 13 2   90.0   0.45   11.2 -0.693    0.4    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2} 14 2   90.0   0.45   11.2    0.0    0.8    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2} 15 2   90.0   0.45   11.2  0.693    1.2    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2} 16 2   90.0   0.45   11.2 -1.386    0.8    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2} 17 2   90.0   0.45   11.2 -0.693    1.2    0.0    0.0    1.0 {factoryID}
* MIREL   {telID:>2} 18 2   90.0   0.45   11.2    0.0    1.6    0.0    0.0    1.0 {factoryID}
"""]
)

reflectivities works similar to mirrors: a tuple of two elements, one is the help and the second is a list of possible mirror reflectivities. The indexing is, by default, corresponding to the arraystruct, therefore whenever in the mirrors or reflectivities appears the string {factoryID}, the telescope factory index is substituted. However it is still possible to force values of each elements: it is just enough to assign a reflectivity ID in the line * RFCRV <reflectivity ID> <N. of points> to each reflectivities element in the list, and associate it to the desired mirrors (last column of the MIREL keywords). The default configuration is the reflectivity studied for the Galactica mirrors and it uses the default {factoryID} indexing, as shown in the following example (used by both single.py and mc-sst_ring*.py):

reflectivities=("""Mirror reflectivity curve (RFCRV). The flag is followed by 
   -the the reflectivity curve identification index 
   -the number of points given on the quantum efficiency spectral curve. 

This is followed by a serie of 
   -wave length(in nano-meter)
   -reflectivity(fraction of unity) 

You can add additional curves and assign any curve to any individual facet.  
(Hence, each standard telescope might have different mirror reflectivities). 
Mirror reflectivity

#AP: Taken from ref_AR100.dat in sim_telarray""",
["""
* RFCRV {factoryID} 100
300.0    0.810078
305.825  0.814127
310.995  0.818131
316.396  0.822058
322.222  0.825922
328.456  0.82967 
335.086  0.833246
342.363  0.836703
350.633  0.840155
359.959  0.843649
369.965  0.847095
380.005  0.850326
389.478  0.853187
398.036  0.855602
405.617  0.857577
412.357  0.859178
418.468  0.860489
424.155  0.86159 
429.585  0.86254 
434.88   0.863384
440.141  0.864147
445.468  0.864846
450.98   0.865491
456.823  0.866093
463.161  0.866661
470.149  0.867203
477.895  0.867726
486.422  0.868234
495.636  0.868726
505.336  0.869194
515.238  0.869627
525.035  0.87001 
534.453  0.870331
543.291  0.870581
551.451  0.870756
558.925  0.870857
565.778  0.870889
572.117  0.87086 
578.06   0.870775
583.718  0.870643
589.181  0.870467
594.518  0.870252
599.778  0.870001
604.993  0.869716
610.185  0.869398
615.365  0.869048
620.542  0.868668
625.72   0.868258
630.898  0.867819
636.077  0.867351
641.253  0.866855
646.427  0.866331
651.596  0.865781
656.762  0.865203
661.923  0.864599
667.081  0.863968
672.237  0.863307
677.389  0.862617
682.538  0.861895
687.684  0.861141
692.826  0.860354
697.965  0.859532
703.1    0.858677
708.234  0.85779 
713.365  0.856872
718.493  0.855925
723.617  0.85495 
728.736  0.853949
733.849  0.852923
738.956  0.851875
744.055  0.850808
749.149  0.849729
754.237  0.848649
759.322  0.847581
764.405  0.84654 
769.488  0.845543
774.576  0.844608
779.673  0.843753
784.785  0.842994
789.915  0.842351
795.067  0.841845
800.242  0.841501
805.433  0.841345
810.635  0.841405
815.836  0.841705
821.027  0.842263
826.197  0.84309 
831.342  0.844187
836.461  0.845545
841.556  0.847145
846.638  0.84896 
851.726  0.850959
856.861  0.853118
862.122  0.855425
867.673  0.857883
873.803  0.860462
880.895  0.863016
888.965  0.86514 
896.451  0.866203
900.0    0.866279
"""]
)

Finally, arraytel_format is a tuple of 2 elements: the first is the help to explain the format used in the configuration files produced by SST-1M.array, and the second is the string format to automatically build the elements with ARRAYTEL keyword from the information set in the array variable. This variable, showed in the following MUST NEVER BE CHANGED, unless the definition of ARRAYTEL keyword is changed in GrOptics:

arraytel_format=("""Using grisudet coor. system: ground system X(East), Y(North), Z(up)
  - number of telescope in the array (don't use 0)
    Need not be sequential, can be a subset of the 
    array used to create the photon file.
  - standard number (see factory configuration file, e.g. veritas.cfg and
    stdSCTelescopes.cfg
  - x telescope location (meters)
  - y telescope location (meters)
  - z telescope location (meters)
  - pointing offset x (Left on tangent plane) in degrees
  - pointing offset y (Down on tangent plane) in degrees
  - telescope print mode: fully implemented for DC Telescopes
    options 1,2,3 identical for SCTelescopes
     0:  no printing
     1:  print summary information
     2:  add geometry details 
     3:  add facet details
  Tangent plane axes are parallel to the ground system when 
  telescope at zenith, i.e. X(East), Y(North), Z(up). When telescope
  is at stow position, telescope coor. are X(East), Y(down), Z(North) 

 here's a 5 telescope array with a mixture of DC and SC telescopes
 ARRAYTEL 1 1 SC   91.84  -6.4   -0.25 0.0 0.0 0
 ARRAYTEL 2 1 DC    1.87 -49.1   -2.59 0.0 0.0 1
 ARRAYTEL 3 2 DC  -14.36  60.7    2.86 0.0 0.0 0
 ARRAYTEL 4 1 DC  -79.36  11.7   -0.02 0.0 0.0 0
 ARRAYTEL 5 1 SC  0.0  0.0   0.0 0.0 0.0 3

Use the following array for the Config/photon.cph test file from
the svn repository, can replace a DC telescope with an SC telescope;
Be sure to activate the SC factory with a new TELFAC line above. Coordinates taken from CORSIKA card, in which the coords are X(North), Y(West), Z(down). X <-> Y are exchanged and changed sign to this new X. Z is set as 0. 
* ARRAYTEL {telID:>2} {factoryID} {factoryType:>6}   {x:>11.3f}  {y:>11.3f}  {z:>11.3f}  {xoffset:>3.2f}  {yoffset:>3.2f}  {print_mode}
)


# CARE dedicated page

For details on CARE, visit the website ​http://otte.gatech.edu/care/tutorial/. In this page will be discussed how it works within the GORCA framework and some of its results 

## Configurations
In the care_cfg folder there are templates of the configuration files for CARE and common configuration files. The real configuration files will be automatically built by the script care.sh inside the Run folder, substituting properly all the words inside @ delimiters.
SST-1M.cfg

The configuration files needed to run CARE is self documented with comments inside the file. What follows are the essential default configuration for SST-1M inside SST-1M.cfg file (refer to the file for the meaning of such parameters). 

SINGLEPEAMPLSIGMA is estimated fitting the first peak of the measured SPE with a gaussian and taking the σ. 

 TRACELENGTH and STARTSAMPLINGBEFOREAVERAGEPHOTONARRIVALTIME are rough setting. It would be better to take a GrOptics simulations and test the time span distribution of the events. If TRACELENGTH is too short, some events must be missed of not taken in full. If STARTSAMPLINGBEFOREAVERAGEPHOTONARRIVALTIME is too small, earlier events from the average arrival time might be missed. In the CARE log file the summary of such missed events is show at the end as follow:

The trace was too short on the low end: 1 times
The trace was too short on the high end: 0 times
The trace was too short at the high end: 0 times for the FADC
The trace was too short at the lower end: 0 times for the FADC

QESIGMA and GAINSIGMA are set to -1 for now (stable PDE and gain of the pixels). For the future: it might be necessary to simulate a realistic case with fluctuating PDE and gain in the pixels.

USENSB and NSBRATEPERPIXEL might change accordingly to the study needed.

USEGAINDROP is an option to use the gain drop as a function of NSB. 

FADCOFFSETFROMTRIGGER is set to be 8 ns for now (i.e. the FADC signal starts 8 ns BEFORE the trigger time), but further study might change this.

For now SST-1M does not use non homogeneous camera, i.e. in the camera there are not an area with pixels that behave differently from the default. Therefore no PATCH are defined, If in the future this statement change, this file must be properly prepared and USETRIGGERSUBFIELDS 0 1 must be set. An example is the file patches.dat, still inside care_cfg folder. 

pulse_SST-1M_AfterPreampHighGain.dat and pulse_SST-1M_AfterPreampLowGain.dat

This files contains the pulse shape(s). SST-1M uses only "high gain", therefore pulse_SST-1M_AfterPreampLowGain.dat is just a copy of pulse_SST-1M_AfterPreampHighGain.dat. NOTE: the two are kept separated for possible future uses.

These file are built as follow: first line is <mV level> <relativeGain>, then follows row by row data from the columns <time [ns]> <fraction>. Multiple pulses might follow, separated by an empty line and build again with a first line <mV level> <relativeGain> and then the <time [ns]> <fraction>. The unit of <fraction> is not really important, since it will be normalized by CARE to have a pulse area of 1 (and then multiplied by the number of pe and converted in mV).

<mV level> indicated the mV UNTIL the pulse is valid. Beyond this value, the next pulse is used until its <mV level> and with a relative gain <relativeGain> to the first pulse (the first will be always normalized to have area 1, but other pulses might have a different proportionality). In this way can be simulated the evolution of the pulse shape whenever electronic non-linearity kicks in.
The files will be automatically used by the scripts in Run folder. we don't use High/Low gain channels, but instead, there is the pulse shape after preamplifier, and all_pulses.dat that contains pulse shapes for different PE levels from measurements and a B-spline interpolation out of [Spline interpolation](https://github.com/cta-sst-1m/digicampipe/blob/dfd0f262c1fd9e5032064cf6928613d096714b6e/template.py)


## Telescopes

The telescopes settings are build accordingly the script in Run folder and as explained there. In care_cfg folder are prepared two example files: single_telescope.dat (single central telescope) and mc-sst_telescopes.dat (mini-array 7 telescopes accordingly the MC-SST community).

In single_telescope.dat there are no array trigger, for obvious reasons (TELNEXTNEIGHBOR 0), but with mc-sst_telescopes.dat the parameters TELMULTIPLICITY and ARRAYCOINCIDENCE might be tuned.

In the telescope definition TLCFG there is a value (6th column) which represent the Winston cones efficiency. The funnel are not simulated (a future implementation?) but a transmittance value can be set. For the SST-1M the value is set as 0.88, and it is calculated integrating the sst-1m_funnels.dat data weighted by the probability of incoming angle into the funnels lightguide_weights.txt(Fig. 2) estimated by ZEMAX simulations. The calculation is done using the script winston_cone_average.py with the call ./winston_cone_average.py sst-1m_funnels.dat -l lightguide_weights.txt. 

## PDE

In care_cfg folder, there are qe.dat (a table of the PDE measured for SST-1M) and funnels_borofilter540nm.dat (a table of the wavelength filter due the camera window and funnel absorption, Fig. 4). The script qe_print.py is able to merge the two an produce a filtered PDE: the result is the file file qe-fresnel_care.dat (produced with the command ./qe_print.py qe.dat funnels_borofilter540nm.dat -o qe-fresnel_care.dat. The PDE should vary with the NSB. For this purpose, measurement of PDE for 4 NSB levels are present in the configuration folder.  

## Camera descriptor

The file SST-1M_camera_descriptor.dat is the file built to describe

    pixels: parameters PMPIX for the location and size, PIXNGHBR to identify their neighborhood, SIPMPARS for the SiPM characterization such as the number of cells and the optical crosstalk
    patches: GROUP and GRPNGHBR for the their neighborhood; TO NOT BE CONFUSED WITH THE PARAMETER PATCH, which describe non-homogeneous region in the camera.  