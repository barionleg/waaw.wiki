[Welcome to the py-mol-83 wiki!
](https://github.com/ibanknatoPrad/py-mol-83/wiki/Home)

# [Физические основы РФА - 2](https://pxrd.ucoz.ru/Lecture4_QualitativeICDD.pdf)

## [THE REFLECTION DATA FILE 'name.hkl'](http://ccp14.cryst.bbk.ac.uk/ccp/web-mirrors/paulboyle/shelxl/hkl.html)


[CCP14mIRÖR 41PCCmIRÖR ЧიРССтРОР](http://ccp14.cryst.bbk.ac.uk/mirror.htm)

Базы данных для качественного PXRD

Введение

В целом базы данных для качественного анализа PXRD делятся на две категории:

База данных экспериментальных PXRD-данных
. Они основаны на измеренных PXRD-паттернах известных веществ чистой фазы;

Расчетная база данных PXRD
Они основаны на расчетных картинах PXRD из измеренных монокристаллических структур. В эту категорию также попадают картины PXRD из смоделированных кристаллических структур.
Оба типа баз данных имеют свои преимущества и недостатки. Оба типа могут быть объединены в одну базу данных для целей «Поиск-Сопоставление», как это используется в качественном PXRD.

Ранние базы данных

Первоначально ранние «базы данных» были доступны только локально и создавались отдельными лицами из материалов, с которыми они работали. Небольшие базы данных PXRD были опубликованы в 1927 и 1936 годах AN Winchell и AW Waldo соответственно. Однако важной вехой стала публикация базы данных из около 1000 экспериментальных PXRD-шаблонов в 1938 году Hanawalt, Rinn и Frevel из Dow Chemical Company, которая была опубликована и распространена под эгидой Американского общества по испытаниям и материалам (ASTM) в США и Института физики в Великобритании (IoP). [Ссылка: Industrial Engineering Chemistry Analytical Edition  1938, 10 , 457-512 и перепечатано как историческая статья в Powder Diffraction 1986, 1 , 2-14.] Исторический экземпляр можно увидеть в Международном центре дифракционных данных (ICDD) в Ньютаун-сквер, Пенсильвания, США.

Первоначальная база данных состояла из набора физических карточек, по одной карте для каждого материала, как показано ниже:

![image](https://github.com/user-attachments/assets/fc7f45de-2639-4a3f-96fb-4b2333b4df43)



Более подробную информацию о [содержании этой карты](http://pd.chem.ucl.ac.uk/pxrd/qa/7-216s.htm) ( ©ICDD 1967 ) можно получить, нажав на различные области изображения.

https://github.com/ibanknatoPrad/py-mol-83/releases/tag/v3.1.0


# Open-Source PyMOL setup (Unofficial Windows Setup)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14698412.svg)](https://doi.org/10.5281/zenodo.14698412)
[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](http://www.gnu.org/licenses/gpl-3.0)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-blue.svg)](https://GitHub.com/kullik01/PyMOL-open-source-setup/graphs/commit-activity)
[![GitHub issues](https://img.shields.io/github/issues/kullik01/PyMOL-open-source-setup)](https://github.com/kullik01/PyMOL-open-source-setup/issues)
[![GitHub release](https://img.shields.io/github/release/kullik01/PyMOL-open-source-setup)](https://github.com/kullik01/PyMOL-open-source-setup/releases)

## <img src='https://github.com/primer/octicons/blob/main/icons/download-24.svg' width='32'/> [Quick Installation](https://github.com/kullik01/PyMOL-open-source-setup/wiki/Installation-for-Windows-Operating-System)
## Contents of this document
* [Description](#Description)
* [Contents of this repository](#Contents-of-this-repository)
  * [Sources](#Sources)
  * [Assets](#Assets)
* [Installation for Windows OS](#Installation-for-Windows-OS)
    * [Source code](#Source-code)
* [References and useful links](#References-and-useful-links)
* [Acknowledgements](#Acknowledgements)

## Description
PyMOL-open-source-setup is an open project which provides an easy-to-use installation setup for the open-source version of PyMOL.
[PyMOL(tm)](https://pymol.org/) is a software tool for visualizing and analyzing molecular structures such as proteins, nucleic acids, and small molecules in 3D. PyMOL is a trademark of Schrodinger, LLC. 
This repository focuses on simplifying the setup process for open-source PyMOL on the Windows operating system. 
The installation process does not involve the manual configuration of a Python/conda environment, thus facilitating a rapid and straightforward installation.
This allows a broader audience to start using the open-source version of PyMOL for research, teaching, or personal use.

The provided files and setup are unofficial (meaning: informal, no warranty, no liability, provided "as is", no connection to Schrodinger LLC).

## Contents of this repository
### Sources
There are two different languages used in this repository for the setup functionality.

- _inno_setup_
  - <a href="https://github.com/kullik01/PyMOL-open-source-setup/blob/main/src/inno_setup/LICENSE.txt">LICENSE.txt</a> file: Contains the license information for PyMOL and this repository.
  - <a href="https://github.com/kullik01/PyMOL-open-source-setup/blob/main/src/inno_setup/setup.iss">setup.iss</a> file: Script file used for the installation setup of the PyMOL-open-source-setup. 

### Assets
There are two different directories used for images.

- <a href="https://github.com/kullik01/PyMOL-open-source-setup/tree/main/assets">assets</a> directory
  - <a href="https://github.com/kullik01/PyMOL-open-source-setup/tree/main/assets/convert_to_ico">convert_to_ico</a> directory: Contains a batch script,
which converts the logo.png image into various resolutions (from 16x16 to 256x256) PNG files and a multi-resolution ICO file.
Moreover, the directory includes individual PNG files for each resolution, a generated logo.ico file, and the original logo.png.
  - <a href="https://github.com/kullik01/PyMOL-open-source-setup/tree/main/assets/raw">raw</a> directory: Includes the logo in its original vector format as an SVG file.
  - <a href="https://github.com/kullik01/PyMOL-open-source-setup/tree/main/assets/wiki_images">wiki_images</a> directory: Contains images for wiki.

## Installation for Windows OS
### Pre-built binary
PyMOL-open-source-setup is tested and available for Windows 10 and 11.
To be able to run PyMOL, the **[Microsoft Visual C++ Redistributable packages for Visual Studio 2022](https://learn.microsoft.com/en-US/cpp/windows/latest-supported-vc-redist?view=msvc-170)** are **required**.
The installation of these packages will be carried out during the installation process.

For a convenient and user-friendly installation click [here](https://github.com/kullik01/PyMOL-open-source-setup/wiki/Installation-for-Windows-Operating-System).

Install location: `C:\Users\<Username>\AppData\Roaming\PyMOL-Open-Source\bin`

Paste the following path in your Windows explorer: 
```
%USERPROFILE%\AppData\Roaming\PyMOL-Open-Source\bin
```

### Portable installation
In addition to the one-click installer, a portable ZIP package is available for the PyMOL application. This package is particularly useful for scenarios where the one-click installer may not function as expected.

The portable ZIP file includes the necessary *Microsoft Visual C++ Redistributable packages for Visual Studio 2022*. 
However, for the application to run correctly, 
the *Microsoft Visual C++ Redistributable packages for Visual Studio 2022* must be installed on the system. 
These packages can either be pre-installed on your system or installed using the bundled package included in the ZIP file.


### Source code
#### Prerequisites:
- Python
  - Minimum: Python 3.10
- Inno Setup compiler version 6
  - Installed in `C:\Program Files (x86)\Inno Setup 6\ISCC.exe`!

#### Prerequisites (if PyMOL should be built from source):
- MSBuild
  - Part of [VS 2022](https://visualstudio.microsoft.com/vs/) (incl. Community edition)
- CMake
  - To download the MSI installer click [here](https://github.com/Kitware/CMake/releases/download/v3.31.4/cmake-3.31.4-windows-x86_64.msi)
  - To download the portable version click [here](https://github.com/Kitware/CMake/releases/download/v3.31.4/cmake-3.31.4-windows-x86_64.zip)
  - **Be aware**: Add the cmake.exe to your PATH variable ([short guide](https://learn.microsoft.com/en-us/previous-versions/office/developer/sharepoint-2010/ee537574(v=office.14))). Check by running `cmake --version`

To modify the source code, download or clone the repository.
The Inno Setup script may then be altered by opening the relevant file, setup.iss, in a text editor of your choice. 

To reproduce the setup and portable ZIP file, use the `run_automation.bat` file with the following commands:
1. Create Python virtual environment
```powershell
.\run_automation.bat init
```
2. Setup build environment
```powershell
.\run_automation.bat setup-dev-env
```
3. Compile inno setup to setup.exe
```powershell
.\run_automation.bat build-setup-exe
```
4. Optional: Create a ZIP file containing a standalone (portable) application
```powershell
.\run_automation.bat build-portable
```

## References and useful links
**PyMOL**
* [Open-source GitHub repository](https://github.com/schrodinger/pymol-open-source)
* [Incentive PyMOL](https://pymol.org/)
* [Unofficial PyMOL Windows Build (Binary Wheel)](https://github.com/urban233/pymol-open-source-windows-build)

## Acknowledgements
**Developer:**
* Hannah Kullik

**End-user tester:**
* Martin Urban

**I would like to thank the communities behind the open software libraries, Martin Urban for end-user testing as well as for providing files needed to make the PyMOL installation comfortable (and without the hassle of compling PyMOL from source) and especially Warren L. DeLano for their amazing work.**

<P>
The original database consisted of a set of physical cards, one 
card for each material as shown below:
<P>
<IMG SRC="[7-216s.gif](http://pd.chem.ucl.ac.uk/pxrd/qa/7-216s.gif)" BORDER=1 WIDTH=580 HEIGHT=335 USEMAP="#card">
<MAP NAME="card">
<AREA HREF="[7-216s.htm#7-216a](http://pd.chem.ucl.ac.uk/pxrd/qa/7-216s.htm#7-216a)" SHAPE=RECT COORDS="30,18,82,32">
<AREA HREF="[7-216s.htm#7-216b](http://pd.chem.ucl.ac.uk/pxrd/qa/7-216s.htm#7-216b)" SHAPE=RECT COORDS="240,35,519,92">
<AREA HREF="[7-216s.htm#7-216c](http://pd.chem.ucl.ac.uk/pxrd/qa/7-216s.htm#7-216c)" SHAPE=RECT COORDS="520,35,547,62">
<AREA HREF="[7-216s.htm#7-216d](http://pd.chem.ucl.ac.uk/pxrd/qa/7-216s.htm#7-216d)" SHAPE=RECT COORDS="30,95,313,137">
<AREA HREF="[7-216s.htm#7-216e](http://pd.chem.ucl.ac.uk/pxrd/qa/7-216s.htm#7-216e)" SHAPE=RECT COORDS="30,140,313,192">
<AREA HREF="[7-216s.htm#7-216f](http://pd.chem.ucl.ac.uk/pxrd/qa/7-216s.htm#7-216f)" SHAPE=RECT COORDS="30,195,313,237">
<AREA HREF="[7-216s.htm#7-216g](http://pd.chem.ucl.ac.uk/pxrd/qa/7-216s.htm#7-216g)" SHAPE=RECT COORDS="30,240,313,313">
<AREA HREF="[7-216s.htm#7-216h](http://pd.chem.ucl.ac.uk/pxrd/qa/7-216s.htm#7-216h)" SHAPE=RECT COORDS="315,95,547,313">
<AREA HREF="[7-216s.htm#7-216i](http://pd.chem.ucl.ac.uk/pxrd/qa/7-216s.htm#7-216i)" SHAPE=RECT COORDS="30,35,238,92">
</MAP>
<P>