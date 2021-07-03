

in parameters.py file, change value to 0 instead of 4.7 for ymb

    ymb = Parameter(name = 'ymb',
    nature = 'external',
    type = 'real',
    value = 0,
    texname = '\\text{ymb}',
    lhablock = 'YUKAWA',
    lhacode = [ 5 ])



in particles.py file,make sure mass and width has been changed to ZERO 


             b = Particle(pdg_code = 5,
                          name = 'b',
                          antiname = 'b~',
                          spin = 2,
                          color = 3,
                          mass = Param.ZERO,
                          width = Param.ZERO,
                          texname = 'b',
                          antitexname = 'b~',
                          charge = -1/3,
                          GhostNumber = 0,
                          LeptonNumber = 0,
                          Y = 0)


Import the model after making above changes

 
     MG5_aMC> import model BaryogenX2N1Maj_withLeft
     MG5_aMC> define bot = b b~
     MG5_aMC> define x = x1 x1~ x2 x2~
     MG5_aMC> generate p p > x bot, x > n j
     MG5_aMC> add process p p > x bot j, x > n j
     MG5_aMC> add process p p > x bot j j, x > n j   
     MG5_aMC> output baryogen_monojet_with_b
     MG5_aMC> exit


Check that b quark mass is zero in parameter card

Modifications needed for parameter card


     5000001 1.000000e+00 # Mn
     6000001 1.000000e+03 # MX1
     6000002 1.000000e+04 # MX2


All other couplings need to be zero except these 

      BLOCK NP # 

      1 5.000000e-01 # lam1norm         -- lambda1 and lambda 2 couplings -- 
      2 1.000000e-01 # lam2norm         -- these are the ones that needed to be changed ----

      6 1.000000e+00 # lam1r113
      9 1.000000e+00 # lam1r123
      15 1.000000e+00 # lam1r213
      18 1.000000e+00 # lam1r223
      40 1.000000e+00 # lam2r11
      43 1.000000e+00 # lam2r21



       PDG        Width
       DECAY  6000001   auto
       DECAY  6000002   auto

Changes in run card

    30.0   = xqcut   ! minimum kt jet measure between partons
    False  = use_syst      ! Enable systematics studies


Changes in pythia8 card

    JetMatching:qCut         = 60.0


###  How to run this to Qatar Cluster

First of all, make sure that you load suitable gcc compiler and have appropriate ROOT env.
For madgraph 2.6.7, Download and tar file and make sure to set up the env using following commands

    module load gcc/8.3.0
    source /lustre/sw/xc40/cle7/root/6.19.02/root_install/bin/thisroot.sh

untar the MG file. For pythia, download the tar file of pythia: pythia8244.tgz

Now, go inside Madgraph (MG5_aMC_v2_6_7) directory and execute the following command

    ./bin/mg5_aMC

after this, use the following command

    install pythia8 --pythia8_tarball=/path/to/file/pythia8244.tgz

It will ask permissions to install the supporting libraries and MG_PYTHIA interface, please say yes for that

Confirm the pythia version from this file: MG5_aMC_v2_6_7/HEPTools/pythia8/share/Pythia8/xmldoc/Version.xml. It should say

    
    <parmfix name="Pythia:versionNumber" default="8.244"> 



Now, for Delphes, Download the Delphes-3.4.2.tar.gz , untar it 

do,

     cd Delphes-3.4.2

     make


After compiling, you need to link it to Madgraph

For this, go inside MG5_aMC_v2_6_7 directory

and set the Delphes path to [*] inside file input/mg5_configuration.txt

     delphes_path = /path/to/file/Delphes-3.4.2


You are ready to go!!!

Make a test run to check if everything is fine







