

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






