To install SOMAFoam, please ensure to install **Ubuntu (Bionic Beaver)** as your operating system. Failure to use **Ubuntu (Bionic Beaver)** might fail to install SOMAFoam as SOMAFoam requires libraries such as **qt4** and **gcc5/g++-5**, which are not available in newer version of Ubuntu

[Download Ubuntu Here](https://releases.ubuntu.com/18.04/ubuntu-18.04.6-desktop-amd64.iso)|[Instruction to install Ubuntu](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview)

It is strongly recommend installing Ubuntu on a clean hard drive in order to avoid partitioning with Windows within the same drive. However, user might proceed depending on particular usage scenario

After installing Ubuntu, the following libraries need to be installed  

`sudo apt-get install git-core build-essential binutils-dev cmake flex bear \` <br>
`zlib1g-dev libncurses5-dev libreadline-dev qt4-dev-tools libqt4-dev libncurses5-dev \` <br>
`libxt-dev rpm mercurial graphviz python python-dev python3 python3-dev gcc-5 g++-5 \` <br>
`gnuplot gnuplot-qt gnuplot-data openmpi-bin openmpi-common libopenmpi-dev libgtk2.0-dev` <br>

Following the installation of these packages, gcc will be configured as to ensure gcc5 is being used. To do so, the following steps are necessary

> `sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 1` <br> 
> `sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-5 1 ` <br>
> `sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc 1 ` <br>
> `sudo update-alternatives --set cc /usr/bin/gcc ` <br>
> `sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++ 1 ` <br>
> `sudo update-alternatives --set c++ /usr/bin/g++` <br>

The 1 at the end of line 1, 2, 3 and 5 represent the importance in increasing order of the gcc library being using in Ubuntu. If installation of libraries require a newer version of gcc (such as graphic cards), please increase the number at the end of the line by +1 and so on as reverting back to gcc5. The 1 at the end of the line assumes a new system. If this is not the case, a random number can be used to make sure the system is detecting the changes. A successful installation of the gcc libraries should can be check by using the following command

`gcc -v`
`g++ -v`

which should provide a confirmation of gcc5 being used 

`gcc version 5.5.0 20171010 (Ubuntu 5.5.0-12ubuntu1) `

To download SOMAFoam, type in the terminal the following

`git clone https://github.com/vayyaswamy/SOMAFOAM.git`

After downloading somaFOAM, go to somaFOAM directory folder and type the following 

`chmod +x cleanall`

followed by

`./cleanall`

This will ensure somaFOAM is ready to install. To install SOMAFOAM, run the following command

`./install.sh > log.install 2>&1 `

Installation should take about 20 minutes to 1 hour depending on the computer performance. To test that the software is installed properly, from somaFOAM directory, run

`source etc/bashrc`

type plasmaSimFoam on the terminal. A error message should appear indicating file cannot be open. Congratulations! You have installed somaFOAM correctly. Happy Foaming! 




