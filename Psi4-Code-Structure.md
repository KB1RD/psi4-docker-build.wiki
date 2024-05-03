* Python bindings are just bindings from what I can tell; All functional code is in C++
* Core code in `psi4/src/psi4`. It's organized into independently built libraries.
* Functionals -- Built from `psi4/src/psi4/libfunctional`
    * Some functionals appear to be defined somewhere in the Psi4 codebase
    * Others come with [`LibXC`](https://libxc.gitlab.io/) -- They are wrapped by `LibXCFunctional`

# Functionals Used In Example

I added a debug statement to print out each time a functional was destroyed. This means that each functional that was used was printed. I ran the following code:

```py
import psi4

psi4.set_memory('500 MB')

h2o = psi4.geometry("""
O
H 1 0.96
H 1 0.96 2 104.5
""")

e = psi4.energy('scf/cc-pvdz')

print()
print("Energy is", e, "I-don't-know-the-units")
```

## Unique Functional List
```
XC_LDA_XC_TETER93
XC_MGGA_XC_ZLP
XC_LDA_XC_KSDT
XC_HYB_LDA_XC_LDA0
XC_HYB_LDA_XC_CAM_LDA0
XC_GGA_XC_OPBE_D
XC_GGA_XC_OPWLYP_D
XC_GGA_XC_OBLYP_D
XC_GGA_XC_HCTH_407P
XC_GGA_XC_HCTH_P76
XC_GGA_XC_HCTH_P14
XC_GGA_XC_B97_GGA1
XC_GGA_XC_KT2
XC_GGA_XC_TH1
XC_GGA_XC_TH2
XC_GGA_XC_TH3
XC_GGA_XC_TH4
XC_GGA_XC_HCTH_93
XC_GGA_XC_HCTH_120
XC_GGA_XC_HCTH_147
XC_GGA_XC_HCTH_407
XC_GGA_XC_EDF1
XC_GGA_XC_XLYP
XC_GGA_XC_B97_D
XC_GGA_XC_PBE1W
XC_GGA_XC_MPWLYP1W
XC_GGA_XC_PBELYP1W
XC_GGA_XC_MOHLYP
XC_GGA_XC_MOHLYP2
XC_GGA_XC_TH_FL
XC_GGA_XC_TH_FC
XC_GGA_XC_TH_FCFO
XC_GGA_XC_TH_FCO
XC_GGA_XC_VV10
XC_HYB_GGA_XC_B97_1P
XC_HYB_GGA_XC_B3PW91
XC_HYB_GGA_XC_B3LYP
XC_HYB_GGA_XC_B3P86
XC_HYB_GGA_XC_O3LYP
XC_HYB_GGA_XC_MPW1K
XC_HYB_GGA_XC_PBEH
XC_HYB_GGA_XC_B97
XC_HYB_GGA_XC_B97_1
XC_HYB_GGA_XC_B97_2
XC_HYB_GGA_XC_X3LYP
XC_HYB_GGA_XC_B1WC
XC_HYB_GGA_XC_B97_K
XC_HYB_GGA_XC_B97_3
XC_HYB_GGA_XC_MPW3PW
XC_HYB_GGA_XC_B1LYP
XC_HYB_GGA_XC_B1PW91
XC_HYB_GGA_XC_MPW1PW
XC_HYB_GGA_XC_MPW3LYP
XC_HYB_GGA_XC_SB98_1A
XC_HYB_GGA_XC_SB98_1B
XC_HYB_GGA_XC_SB98_1C
XC_HYB_GGA_XC_SB98_2A
XC_HYB_GGA_XC_SB98_2B
XC_HYB_GGA_XC_SB98_2C
XC_HYB_GGA_XC_HSE03
XC_HYB_GGA_XC_HSE06
XC_HYB_GGA_XC_HJS_PBE
XC_HYB_GGA_XC_HJS_PBE_SOL
XC_HYB_GGA_XC_HJS_B88
XC_HYB_GGA_XC_HJS_B97X
XC_HYB_GGA_XC_CAM_B3LYP
XC_HYB_GGA_XC_TUNED_CAM_B3LYP
XC_HYB_GGA_XC_BHANDH
XC_HYB_GGA_XC_BHANDHLYP
XC_HYB_GGA_XC_MB3LYP_RC04
XC_HYB_GGA_XC_MPWLYP1M
XC_HYB_GGA_XC_REVB3LYP
XC_HYB_GGA_XC_PBE0_13
XC_HYB_GGA_XC_B3LYPS
XC_HYB_GGA_XC_WB97
XC_HYB_GGA_XC_WB97X
XC_HYB_GGA_XC_WB97X_D3
XC_HYB_GGA_XC_WB97X_D
XC_HYB_GGA_XC_LRC_WPBEH
XC_HYB_GGA_XC_WB97X_V
XC_HYB_GGA_XC_LC_VV10
XC_HYB_GGA_XC_HPBEINT
XC_HYB_GGA_XC_LRC_WPBE
XC_HYB_GGA_XC_B3LYP5
XC_HYB_GGA_XC_EDF2
XC_HYB_GGA_XC_CAP0
XC_HYB_MGGA_XC_B88B95
XC_HYB_MGGA_XC_B86B95
XC_HYB_MGGA_XC_PW86B95
XC_HYB_MGGA_XC_BB1K
XC_HYB_MGGA_XC_MPW1B95
XC_HYB_MGGA_XC_MPWB1K
XC_HYB_MGGA_XC_X1B95
XC_HYB_MGGA_XC_XB1K
XC_HYB_MGGA_XC_PWB6K
XC_HYB_MGGA_XC_TPSSH
XC_HYB_MGGA_XC_REVTPSSH
XC_HYB_MGGA_XC_WB97M_V
XC_MGGA_XC_OTPSS_D
XC_MGGA_XC_TPSSLYP1W
XC_MGGA_XC_B97M_V
XC_HYB_GGA_XC_B5050LYP
XC_HYB_GGA_XC_LC_BOP
XC_HYB_GGA_XC_KMLYP
XC_HYB_MGGA_XC_R2SCAN0
XC_HYB_MGGA_XC_R2SCANH
XC_HYB_MGGA_XC_R2SCAN50
XC_LDA_C_VWN_RPA
XC_LDA_X
XC_LDA_C_PW
XC_GGA_C_LYP
XC_GGA_X_B88
XC_GGA_C_OP_B88
XC_GGA_C_PBE
XC_GGA_X_B86_MGC
XC_GGA_X_PW86
XC_GGA_X_PBE
XC_GGA_X_RPBE
XC_GGA_X_PBE_R
XC_GGA_C_N12
XC_GGA_X_N12
XC_GGA_C_PW91
XC_GGA_X_PW91
XC_GGA_X_MPW91
XC_GGA_C_P86
XC_GGA_C_FT97
XC_GGA_X_FT97_B
XC_GGA_X_SOGGA
XC_GGA_C_SOGGA11
XC_GGA_X_SOGGA11
XC_GGA_C_GAM
XC_GGA_X_GAM
XC_GGA_C_OP_PBE
XC_GGA_C_PBE_SOL
XC_GGA_X_PBE_SOL
XC_GGA_C_P86VWN_FT
XC_GGA_XC_B97_3C
XC_MGGA_C_M06_L
XC_MGGA_X_M06_L
XC_MGGA_C_REVM06_L
XC_MGGA_X_REVM06_L
XC_MGGA_C_M11_L
XC_MGGA_X_M11_L
XC_MGGA_C_MN12_L
XC_MGGA_X_MN12_L
XC_MGGA_C_MN15_L
XC_MGGA_X_MN15_L
XC_GGA_C_REGTPSS
XC_MGGA_X_MS0
XC_MGGA_X_MS1
XC_MGGA_X_MS2
XC_MGGA_X_MVS
XC_MGGA_C_TPSS
XC_MGGA_X_TPSS
XC_MGGA_C_REVTPSS
XC_MGGA_X_REVTPSS
XC_MGGA_C_PKZB
XC_MGGA_X_PKZB
XC_MGGA_C_VSXC
XC_MGGA_X_GVT4
XC_MGGA_C_SCAN
XC_MGGA_X_SCAN
XC_MGGA_C_REVSCAN
XC_MGGA_X_REVSCAN
XC_MGGA_C_R2SCAN
XC_MGGA_X_R2SCAN
XC_GGA_C_TAU_HCTH
XC_MGGA_X_TAU_HCTH
XC_GGA_X_HJS_PBE
XC_GGA_C_SOGGA11_X
XC_HYB_GGA_X_SOGGA11_X
XC_MGGA_C_MN12_SX
XC_HYB_MGGA_X_MN12_SX
XC_MGGA_C_MN15
XC_HYB_MGGA_X_MN15
XC_GGA_C_N12_SX
XC_HYB_GGA_X_N12_SX
XC_HYB_MGGA_X_MS2H
XC_HYB_MGGA_X_MVSH
XC_MGGA_C_BC95
XC_MGGA_C_DLDF
XC_HYB_MGGA_X_DLDF
XC_MGGA_C_M05
XC_HYB_MGGA_X_M05
XC_MGGA_C_M05_2X
XC_HYB_MGGA_X_M05_2X
XC_MGGA_C_M06
XC_HYB_MGGA_X_M06
XC_MGGA_C_M06_2X
XC_HYB_MGGA_X_M06_2X
XC_MGGA_C_M06_HF
XC_HYB_MGGA_X_M06_HF
XC_MGGA_C_M08_HX
XC_HYB_MGGA_X_M08_HX
XC_MGGA_C_M08_SO
XC_HYB_MGGA_X_M08_SO
XC_MGGA_C_M11
XC_HYB_MGGA_X_M11
XC_HYB_MGGA_X_SCAN0
XC_HYB_MGGA_X_REVSCAN0
XC_GGA_C_BMK
XC_HYB_MGGA_X_BMK
XC_GGA_C_HYB_TAU_HCTH
XC_HYB_MGGA_X_TAU_HCTH
XC_LDA_C_VWN
```

## Detailed info about each functional
```
  => XC_LDA_XC_TETER93 Functional <=

    Teter 93
    S. Goedecker, M. Teter, and J. Hutter.,  Phys. Rev. B 54, 1703 (1996) (10.1103/PhysRevB.54.1703)
    GGA   =          FALSE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_XC_ZLP Functional <=

    Zhao, Levy & Parr, Eq. (21)
    Q. Zhao, M. Levy, and R. G. Parr.,  Phys. Rev. A 47, 918–922 (1993) (10.1103/PhysRevA.47.918)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_LDA_XC_KSDT Functional <=

    Karasiev, Sjostrom, Dufty & Trickey
    V. V. Karasiev, T. Sjostrom, J. Dufty, and S. B. Trickey.,  Phys. Rev. Lett. 112, 076403 (2014) (10.1103/PhysRevLett.112.076403)
    GGA   =          FALSE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_LDA_XC_LDA0 Functional <=

    LDA hybrid exchange (LDA0)
    P. Rinke, A. Schleife, E. Kioupakis, A. Janotti, C. Rödl, F. Bechstedt, M. Scheffler, and C. G. Van de Walle.,  Phys. Rev. Lett. 108, 126404 (2012) (10.1103/PhysRevLett.108.126404)
    GGA   =          FALSE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_LDA_XC_CAM_LDA0 Functional <=

    CAM version of LDA0
    M. A. Mosquera, C. H. Borca, M. A. Ratner, and G. C. Schatz.,  J. Phys. Chem. A 120, 1605-1612 (2016) (10.1021/acs.jpca.5b10864)
    GGA   =          FALSE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   3.333333E-01

    > Parameters <

  => XC_GGA_XC_OPBE_D Functional <=

    oPBE-D functional of Goerigk and Grimme
    L. Goerigk and S. Grimme.,  J. Chem. Theory Comput. 6, 107 (2010) (10.1021/ct900489g)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_OPWLYP_D Functional <=

    oPWLYP-D functional of Goerigk and Grimme
    L. Goerigk and S. Grimme.,  J. Chem. Theory Comput. 6, 107 (2010) (10.1021/ct900489g)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_OBLYP_D Functional <=

    oBLYP-D functional of Goerigk and Grimme
    L. Goerigk and S. Grimme.,  J. Chem. Theory Comput. 6, 107 (2010) (10.1021/ct900489g)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_HCTH_407P Functional <=

    HCTH/407+
    A. D. Boese, A. Chandra, J. M. L. Martin, and D. Marx.,  J. Chem. Phys. 119, 5965 (2003) (10.1063/1.1599338)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_HCTH_P76 Functional <=

    HCTH p=7/6
    G. Menconi, P. J. Wilson, and D. J. Tozer.,  J. Chem. Phys. 114, 3958 (2001) (10.1063/1.1342776)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_HCTH_P14 Functional <=

    HCTH p=1/4
    G. Menconi, P. J. Wilson, and D. J. Tozer.,  J. Chem. Phys. 114, 3958 (2001) (10.1063/1.1342776)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_B97_GGA1 Functional <=

    Becke 97 GGA-1
    A. J. Cohen and N. C. Handy.,  Chem. Phys. Lett. 316, 160 (2000) (10.1016/S0009-2614(99)01273-7)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_KT2 Functional <=

    Keal and Tozer, version 2
    T. W. Keal and D. J. Tozer.,  J. Chem. Phys. 119, 3015 (2003) (10.1063/1.1590634)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_TH1 Functional <=

    Tozer and Handy v. 1
    D. J. Tozer and N. C. Handy.,  J. Chem. Phys. 108, 2545 (1998) (10.1063/1.475638)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_TH2 Functional <=

    Tozer and Handy v. 2
    D. J. Tozer and N. C. Handy.,  J. Phys. Chem. A 102, 3162 (1998) (10.1021/jp980259s)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_TH3 Functional <=

    Tozer and Handy v. 3
    N. C. Handy and D. J. Tozer.,  Mol. Phys. 94, 707 (1998) (10.1080/002689798167863)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_TH4 Functional <=

    Tozer and Handy v. 4
    N. C. Handy and D. J. Tozer.,  Mol. Phys. 94, 707 (1998) (10.1080/002689798167863)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_HCTH_93 Functional <=

    HCTH/93
    F. A. Hamprecht, A. J. Cohen, D. J. Tozer, and N. C. Handy.,  J. Chem. Phys. 109, 6264 (1998) (10.1063/1.477267)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_HCTH_120 Functional <=

    HCTH/120
    A. D. Boese, N. L. Doltsinis, N. C. Handy, and M. Sprik.,  J. Chem. Phys. 112, 1670 (2000) (10.1063/1.480732)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_HCTH_147 Functional <=

    HCTH/147
    A. D. Boese, N. L. Doltsinis, N. C. Handy, and M. Sprik.,  J. Chem. Phys. 112, 1670 (2000) (10.1063/1.480732)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_HCTH_407 Functional <=

    HCTH/407
    A. D. Boese and N. C. Handy.,  J. Chem. Phys. 114, 5497 (2001) (10.1063/1.1347371)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_EDF1 Functional <=

    EDF1
    R. D. Adamson, P. M. W. Gill, and J. A. Pople.,  Chem. Phys. Lett. 284, 6 (1998) (10.1016/S0009-2614(97)01282-7)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_XLYP Functional <=

    XLYP
    X. Xu and W. A. Goddard.,  Proc. Natl. Acad. Sci. U. S. A. 101, 2673 (2004) (10.1073/pnas.0308730100)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_B97_D Functional <=

    Becke 97-D
    S. Grimme.,  J. Comput. Chem. 27, 1787 (2006) (10.1002/jcc.20495)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_PBE1W Functional <=

    PBE1W
    E. E. Dahlke and D. G. Truhlar.,  J. Phys. Chem. B 109, 15677 (2005) (10.1021/jp052436c)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_MPWLYP1W Functional <=

    mPWLYP1w
    E. E. Dahlke and D. G. Truhlar.,  J. Phys. Chem. B 109, 15677 (2005) (10.1021/jp052436c)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_PBELYP1W Functional <=

    PBELYP1W
    E. E. Dahlke and D. G. Truhlar.,  J. Phys. Chem. B 109, 15677 (2005) (10.1021/jp052436c)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_MOHLYP Functional <=

    Functional for organometallic chemistry
    N. E. Schultz, Y. Zhao, and D. G. Truhlar.,  J. Phys. Chem. A 109, 11127 (2005) (10.1021/jp0539223)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_MOHLYP2 Functional <=

    Functional for barrier heights
    J. Zheng, Y. Zhao, and D. G. Truhlar.,  J. Chem. Theory Comput. 5, 808 (2009) (10.1021/ct800568m)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_TH_FL Functional <=

    Tozer and Handy v. FL
    D. J. Tozer, N. C. Handy, and W. H. Green.,  Chem. Phys. Lett. 273, 183 (1997) (10.1016/S0009-2614(97)00586-1)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_TH_FC Functional <=

    Tozer and Handy v. FC
    D. J. Tozer, N. C. Handy, and W. H. Green.,  Chem. Phys. Lett. 273, 183 (1997) (10.1016/S0009-2614(97)00586-1)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_TH_FCFO Functional <=

    Tozer and Handy v. FCFO
    D. J. Tozer, N. C. Handy, and W. H. Green.,  Chem. Phys. Lett. 273, 183 (1997) (10.1016/S0009-2614(97)00586-1)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_TH_FCO Functional <=

    Tozer and Handy v. FCO
    D. J. Tozer, N. C. Handy, and W. H. Green.,  Chem. Phys. Lett. 273, 183 (1997) (10.1016/S0009-2614(97)00586-1)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_VV10 Functional <=

    Vydrov and Van Voorhis
    O. A. Vydrov and T. Van Voorhis.,  J. Chem. Phys. 133, 244103 (2010) (10.1063/1.3521275)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B97_1P Functional <=

    version of B97 by Cohen and Handy
    A. J. Cohen and N. C. Handy.,  Chem. Phys. Lett. 316, 160 (2000) (10.1016/S0009-2614(99)01273-7)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B3PW91 Functional <=

    The original (ACM, B3PW91) hybrid of Becke
    A. D. Becke.,  J. Chem. Phys. 98, 5648 (1993) (10.1063/1.464913)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B3LYP Functional <=

    B3LYP
    P. J. Stephens, F. J. Devlin, C. F. Chabalowski, and M. J. Frisch.,  J. Phys. Chem. 98, 11623 (1994) (10.1021/j100096a001)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B3P86 Functional <=

    B3P86
    Defined through Gaussian implementation.
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_O3LYP Functional <=

    O3LYP
    W.-M. Hoe, A. J. Cohen, and N. C. Handy.,  Chem. Phys. Lett. 341, 319–328 (2001) (10.1016/S0009-2614(01)00581-4)
    A. J. Cohen and N. C. Handy.,  Mol. Phys. 99, 607 (2001) (10.1080/00268970010023435)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_MPW1K Functional <=

    mPW1K
    B. J. Lynch, P. L. Fast, M. Harris, and D. G. Truhlar.,  J. Phys. Chem. A 104, 4811 (2000) (10.1021/jp000497z)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_PBEH Functional <=

    PBEH (PBE0)
    C. Adamo and V. Barone.,  J. Chem. Phys. 110, 6158 (1999) (10.1063/1.478522)
    M. Ernzerhof and G. E. Scuseria.,  J. Chem. Phys. 110, 5029 (1999) (10.1063/1.478401)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B97 Functional <=

    Becke 97
    A. D. Becke.,  J. Chem. Phys. 107, 8554 (1997) (10.1063/1.475007)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B97_1 Functional <=

    Becke 97-1
    F. A. Hamprecht, A. J. Cohen, D. J. Tozer, and N. C. Handy.,  J. Chem. Phys. 109, 6264 (1998) (10.1063/1.477267)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B97_2 Functional <=

    Becke 97-2
    P. J. Wilson, T. J. Bradley, and D. J. Tozer.,  J. Chem. Phys. 115, 9233 (2001) (10.1063/1.1412605)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_X3LYP Functional <=

    X3LYP
    X. Xu and W. A. Goddard.,  Proc. Natl. Acad. Sci. U. S. A. 101, 2673 (2004) (10.1073/pnas.0308730100)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B1WC Functional <=

    B1WC
    D. I. Bilc, R. Orlando, R. Shaltaf, G.-M. Rignanese, J. Íñiguez, and Ph. Ghosez.,  Phys. Rev. B 77, 165107 (2008) (10.1103/PhysRevB.77.165107)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B97_K Functional <=

    Boese-Martin for Kinetics
    A. D. Boese and J. M. L. Martin.,  J. Chem. Phys. 121, 3405 (2004) (10.1063/1.1774975)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B97_3 Functional <=

    Becke 97-3
    T. W. Keal and D. J. Tozer.,  J. Chem. Phys. 123, 121103 (2005) (10.1063/1.2061227)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_MPW3PW Functional <=

    MPW3PW of Adamo & Barone
    C. Adamo and V. Barone.,  J. Chem. Phys. 108, 664 (1998) (10.1063/1.475428)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B1LYP Functional <=

    B1LYP
    C. Adamo and V. Barone.,  Chem. Phys. Lett. 274, 242 (1997) (10.1016/S0009-2614(97)00651-9)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B1PW91 Functional <=

    B1PW91
    C. Adamo and V. Barone.,  Chem. Phys. Lett. 274, 242 (1997) (10.1016/S0009-2614(97)00651-9)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_MPW1PW Functional <=

    mPW1PW
    C. Adamo and V. Barone.,  J. Chem. Phys. 108, 664 (1998) (10.1063/1.475428)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_MPW3LYP Functional <=

    MPW3LYP
    Y. Zhao and D. G. Truhlar.,  J. Phys. Chem. A 108, 6908 (2004) (10.1021/jp048147q)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_SB98_1A Functional <=

    SB98 (1a)
    H. L. Schmider and A. D. Becke.,  J. Chem. Phys. 108, 9624 (1998) (10.1063/1.476438)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_SB98_1B Functional <=

    SB98 (1b)
    H. L. Schmider and A. D. Becke.,  J. Chem. Phys. 108, 9624 (1998) (10.1063/1.476438)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_SB98_1C Functional <=

    SB98 (1c)
    H. L. Schmider and A. D. Becke.,  J. Chem. Phys. 108, 9624 (1998) (10.1063/1.476438)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_SB98_2A Functional <=

    SB98 (2a)
    H. L. Schmider and A. D. Becke.,  J. Chem. Phys. 108, 9624 (1998) (10.1063/1.476438)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_SB98_2B Functional <=

    SB98 (2b)
    H. L. Schmider and A. D. Becke.,  J. Chem. Phys. 108, 9624 (1998) (10.1063/1.476438)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_SB98_2C Functional <=

    SB98 (2c)
    H. L. Schmider and A. D. Becke.,  J. Chem. Phys. 108, 9624 (1998) (10.1063/1.476438)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_HSE03 Functional <=

    HSE03
    J. Heyd, G. E. Scuseria, and M. Ernzerhof.,  J. Chem. Phys. 118, 8207 (2003) (10.1063/1.1564060)
    J. Heyd, G. E. Scuseria, and M. Ernzerhof.,  J. Chem. Phys. 124, 219906 (2006) (10.1063/1.2204597)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   1.060660E-01

    > Parameters <

  => XC_HYB_GGA_XC_HSE06 Functional <=

    HSE06
    J. Heyd, G. E. Scuseria, and M. Ernzerhof.,  J. Chem. Phys. 118, 8207 (2003) (10.1063/1.1564060)
    J. Heyd, G. E. Scuseria, and M. Ernzerhof.,  J. Chem. Phys. 124, 219906 (2006) (10.1063/1.2204597)
    A. V. Krukau, O. A. Vydrov, A. F. Izmaylov, and G. E. Scuseria.,  J. Chem. Phys. 125, 224106 (2006) (10.1063/1.2404663)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   1.100000E-01

    > Parameters <

  => XC_HYB_GGA_XC_HJS_PBE Functional <=

    HJS hybrid screened exchange PBE version
    T. M. Henderson, B. G. Janesko, and G. E. Scuseria.,  J. Chem. Phys. 128, 194105 (2008) (10.1063/1.2921797)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   1.100000E-01

    > Parameters <

  => XC_HYB_GGA_XC_HJS_PBE_SOL Functional <=

    HJS hybrid screened exchange PBE_SOL version
    T. M. Henderson, B. G. Janesko, and G. E. Scuseria.,  J. Chem. Phys. 128, 194105 (2008) (10.1063/1.2921797)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   1.100000E-01

    > Parameters <

  => XC_HYB_GGA_XC_HJS_B88 Functional <=

    HJS hybrid screened exchange B88 version
    T. M. Henderson, B. G. Janesko, and G. E. Scuseria.,  J. Chem. Phys. 128, 194105 (2008) (10.1063/1.2921797)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   1.100000E-01

    > Parameters <

  => XC_HYB_GGA_XC_HJS_B97X Functional <=

    HJS hybrid screened exchange B97x version
    T. M. Henderson, B. G. Janesko, and G. E. Scuseria.,  J. Chem. Phys. 128, 194105 (2008) (10.1063/1.2921797)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   1.100000E-01

    > Parameters <

  => XC_HYB_GGA_XC_CAM_B3LYP Functional <=

    CAM version of B3LYP
    T. Yanai, D. P. Tew, and N. C. Handy.,  Chem. Phys. Lett. 393, 51 (2004) (10.1016/j.cplett.2004.06.011)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   3.300000E-01

    > Parameters <

  => XC_HYB_GGA_XC_TUNED_CAM_B3LYP Functional <=

    CAM version of B3LYP, tuned for excitations and properties
    K. Okuno, Y. Shigeta, R. Kishi, H. Miyasaka, and M. Nakano.,  J. Photochem. Photobiol., A 235, 29 (2012) (10.1016/j.jphotochem.2012.03.003)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   1.500000E-01

    > Parameters <

  => XC_HYB_GGA_XC_BHANDH Functional <=

    BHandH i.e. BHLYP
    A. D. Becke.,  J. Chem. Phys. 98, 1372 (1993) (10.1063/1.464304)
    Defined through Gaussian implementation.
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_BHANDHLYP Functional <=

    BHandHLYP
    A. D. Becke.,  J. Chem. Phys. 98, 1372 (1993) (10.1063/1.464304)
    Defined through Gaussian implementation.
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_MB3LYP_RC04 Functional <=

    B3LYP with RC04 LDA
    V. Tognetti, P. Cortona, and C. Adamo.,  Chem. Phys. Lett. 439, 381 (2007) (10.1016/j.cplett.2007.03.081)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_MPWLYP1M Functional <=

    MPW with 1 par. for metals/LYP
    N. E. Schultz, Y. Zhao, and D. G. Truhlar.,  J. Phys. Chem. A 109, 11127 (2005) (10.1021/jp0539223)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_REVB3LYP Functional <=

    Revised B3LYP
    L. Lu, H. Hu, H. Hou, and B. Wang.,  Comput. Theor. Chem. 1015, 64 (2013) (10.1016/j.comptc.2013.04.009)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_PBE0_13 Functional <=

    PBE0-1/3
    P. Cortona.,  J. Chem. Phys. 136, 086101 (2012) (10.1063/1.3690462)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B3LYPS Functional <=

    B3LYP*
    M. Reiher, O. Salomon, and B. A. Hess.,  Theor. Chem. Acc. 107, 48-55 (2001) (10.1007/s00214-001-0300-3)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_WB97 Functional <=

    wB97 range-separated functional
    J.-D. Chai and M. Head-Gordon.,  J. Chem. Phys. 128, 084106 (2008) (10.1063/1.2834918)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   4.000000E-01

    > Parameters <

  => XC_HYB_GGA_XC_WB97X Functional <=

    wB97X range-separated functional
    J.-D. Chai and M. Head-Gordon.,  J. Chem. Phys. 128, 084106 (2008) (10.1063/1.2834918)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   3.000000E-01

    > Parameters <

  => XC_HYB_GGA_XC_WB97X_D3 Functional <=

    wB97X-D3 range-separated functional
    Y.-S. Lin, G.-D. Li, S.-P. Mao, and J.-D. Chai.,  J. Chem. Theory Comput. 9, 263-272 (2013) (10.1021/ct300715s)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   2.500000E-01

    > Parameters <

  => XC_HYB_GGA_XC_WB97X_D Functional <=

    wB97X-D range-separated functional
    J.-D. Chai and M. Head-Gordon.,  Phys. Chem. Chem. Phys. 10, 6615-6620 (2008) (10.1039/B810189B)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   2.000000E-01

    > Parameters <

  => XC_HYB_GGA_XC_LRC_WPBEH Functional <=

    Long-range corrected short-range hybrid PBE (LRC-wPBEh) by Rohrdanz, Martins and Herbert
    M. A. Rohrdanz, K. M. Martins, and J. M. Herbert.,  J. Chem. Phys. 130, 054112 (2009) (10.1063/1.3073302)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   2.000000E-01

    > Parameters <

  => XC_HYB_GGA_XC_WB97X_V Functional <=

    wB97X-V range-separated functional
    N. Mardirossian and M. Head-Gordon.,  Phys. Chem. Chem. Phys. 16, 9904-9924 (2014) (10.1039/C3CP54374A)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   3.000000E-01

    > Parameters <

  => XC_HYB_GGA_XC_LC_VV10 Functional <=

    Vydrov and Van Voorhis
    O. A. Vydrov and T. Van Voorhis.,  J. Chem. Phys. 133, 244103 (2010) (10.1063/1.3521275)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   4.500000E-01

    > Parameters <

  => XC_HYB_GGA_XC_HPBEINT Functional <=

    hPBEint
    E. Fabiano, L. A. Constantin, and F. Della Sala.,  Int. J. Quantum Chem. 113, 673–682 (2013) (10.1002/qua.24042)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_LRC_WPBE Functional <=

    Long-range corrected PBE (LRC-wPBE) by Rohrdanz, Martins and Herbert
    M. A. Rohrdanz, K. M. Martins, and J. M. Herbert.,  J. Chem. Phys. 130, 054112 (2009) (10.1063/1.3073302)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   3.000000E-01

    > Parameters <

  => XC_HYB_GGA_XC_B3LYP5 Functional <=

    B3LYP with VWN functional 5 instead of RPA
    P. J. Stephens, F. J. Devlin, C. F. Chabalowski, and M. J. Frisch.,  J. Phys. Chem. 98, 11623 (1994) (10.1021/j100096a001)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_EDF2 Functional <=

    EDF2
    C. Y. Lin, M. W. George, and P. M. W. Gill.,  Aust. J. Chem. 57, 365-370 (2004) (10.1071/CH03263)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_CAP0 Functional <=

    Correct Asymptotic Potential hybrid
    J. Carmona-Espíndola, J. L. Gázquez, A. Vela, and S. B. Trickey.,  Theor. Chem. Acc. 135, 120 (2016) (10.1007/s00214-016-1864-2)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_B88B95 Functional <=

    Mixture of B88 with BC95 (B1B95)
    A. D. Becke.,  J. Chem. Phys. 104, 1040 (1996) (10.1063/1.470829)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_B86B95 Functional <=

    Mixture of B86 with BC95
    A. D. Becke.,  J. Chem. Phys. 104, 1040 (1996) (10.1063/1.470829)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_PW86B95 Functional <=

    Mixture of PW86 with BC95
    A. D. Becke.,  J. Chem. Phys. 104, 1040 (1996) (10.1063/1.470829)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_BB1K Functional <=

    Mixture of B88 with BC95 from Zhao and Truhlar
    Y. Zhao, B. J. Lynch, and D. G. Truhlar.,  J. Phys. Chem. A 108, 2715 (2004) (10.1021/jp049908s)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_MPW1B95 Functional <=

    Mixture of mPW91 with BC95 from Zhao and Truhlar
    Y. Zhao and D. G. Truhlar.,  J. Phys. Chem. A 108, 6908 (2004) (10.1021/jp048147q)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_MPWB1K Functional <=

    Mixture of mPW91 with BC95 for kinetics
    Y. Zhao and D. G. Truhlar.,  J. Phys. Chem. A 108, 6908 (2004) (10.1021/jp048147q)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_X1B95 Functional <=

    Mixture of X with BC95
    Y. Zhao and D. G. Truhlar.,  J. Phys. Chem. A 108, 6908 (2004) (10.1021/jp048147q)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_XB1K Functional <=

    Mixture of X with BC95 for kinetics
    Y. Zhao and D. G. Truhlar.,  J. Phys. Chem. A 108, 6908 (2004) (10.1021/jp048147q)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_PWB6K Functional <=

    Mixture of PW91 with BC95 from Zhao and Truhlar for kinetics
    Y. Zhao and D. G. Truhlar.,  J. Phys. Chem. A 109, 5656 (2005) (10.1021/jp050536c)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_TPSSH Functional <=

    TPSSh
    V. N. Staroverov, G. E. Scuseria, J. Tao, and J. P. Perdew.,  J. Chem. Phys. 119, 12129 (2003) (10.1063/1.1626543)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_REVTPSSH Functional <=

    revTPSSh
    G. I. Csonka, J. P. Perdew, and A. Ruzsinszky.,  J. Chem. Theory Comput. 6, 3688 (2010) (10.1021/ct100488v)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_WB97M_V Functional <=

    wB97M-V exchange-correlation functional
    N. Mardirossian and M. Head-Gordon.,  J. Chem. Phys. 144, 214110 (2016) (10.1063/1.4952647)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   3.000000E-01

    > Parameters <

  => XC_MGGA_XC_OTPSS_D Functional <=

    oTPSS-D functional of Goerigk and Grimme
    L. Goerigk and S. Grimme.,  J. Chem. Theory Comput. 6, 107 (2010) (10.1021/ct900489g)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_XC_TPSSLYP1W Functional <=

    TPSSLYP1W
    E. E. Dahlke and D. G. Truhlar.,  J. Phys. Chem. B 109, 15677 (2005) (10.1021/jp052436c)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_XC_B97M_V Functional <=

    B97M-V exchange-correlation functional
    N. Mardirossian and M. Head-Gordon.,  J. Chem. Phys. 142, 074111 (2015) (10.1063/1.4907719)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_B5050LYP Functional <=

    B5050LYP
    Y. Shao, M. Head-Gordon, and A. I. Krylov.,  J. Chem. Phys. 118, 4807-4818 (2003) (10.1063/1.1545679)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_XC_LC_BOP Functional <=

    LC version of B88
    J.-W. Song, T. Hirosawa, T. Tsuneda, and K. Hirao.,  J. Chem. Phys. 126, 154105 (2007) (10.1063/1.2721532)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   4.700000E-01

    > Parameters <

  => XC_HYB_GGA_XC_KMLYP Functional <=

    Kang-Musgrave hybrid
    J. K. Kang and C. B. Musgrave.,  J. Chem. Phys. 115, 11040-11051 (2001) (10.1063/1.1415079)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_R2SCAN0 Functional <=

    r2SCAN0: r2SCAN hybrid like PBE0 with 25% exact exchange
    M. Bursch, H. Neugebauer, S. Ehlert, and S. Grimme.,  J. Chem. Phys. 156, 134105 (2022) (10.1063/5.0086040)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_R2SCANH Functional <=

    r2SCANh: r2SCAN hybrid like TPSSh with 10% exact exchange
    M. Bursch, H. Neugebauer, S. Ehlert, and S. Grimme.,  J. Chem. Phys. 156, 134105 (2022) (10.1063/5.0086040)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_XC_R2SCAN50 Functional <=

    r2SCAN50: r2SCAN hybrid like PBE50 with 50% exact exchange
    M. Bursch, H. Neugebauer, S. Ehlert, and S. Grimme.,  J. Chem. Phys. 156, 134105 (2022) (10.1063/5.0086040)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_LDA_C_VWN_RPA Functional <=

    Vosko, Wilk & Nusair (VWN5_RPA)
    S. H. Vosko, L. Wilk, and M. Nusair.,  Can. J. Phys. 58, 1200 (1980) (10.1139/p80-159)
    GGA   =          FALSE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_LDA_X Functional <=

    Slater exchange
    P. A. M. Dirac.,  Math. Proc. Cambridge Philos. Soc. 26, 376 (1930) (10.1017/S0305004100016108)
    F. Bloch.,  Z. Phys. 57, 545 (1929) (10.1007/BF01340281)
    GGA   =          FALSE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   2.900000E-01
    Omega =   0.000000E+00

    > Parameters <

  => XC_LDA_C_PW Functional <=

    Perdew & Wang
    J. P. Perdew and Y. Wang.,  Phys. Rev. B 45, 13244 (1992) (10.1103/PhysRevB.45.13244)
    GGA   =          FALSE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_LYP Functional <=

    Lee, Yang & Parr
    C. Lee, W. Yang, and R. G. Parr.,  Phys. Rev. B 37, 785 (1988) (10.1103/PhysRevB.37.785)
    B. Miehlich, A. Savin, H. Stoll, and H. Preuss.,  Chem. Phys. Lett. 157, 200 (1989) (10.1016/0009-2614(89)87234-3)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   6.400000E-01
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_B88 Functional <=

    Becke 88
    A. D. Becke.,  Phys. Rev. A 38, 3098 (1988) (10.1103/PhysRevA.38.3098)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   3.500000E-01
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_OP_B88 Functional <=

    one-parameter progressive functional (B88 version)
    T. Tsuneda, T. Suzumura, and K. Hirao.,  J. Chem. Phys. 110, 10664 (1999) (10.1063/1.479012)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_PBE Functional <=

    Perdew, Burke & Ernzerhof
    J. P. Perdew, K. Burke, and M. Ernzerhof.,  Phys. Rev. Lett. 77, 3865 (1996) (10.1103/PhysRevLett.77.3865)
    J. P. Perdew, K. Burke, and M. Ernzerhof.,  Phys. Rev. Lett. 78, 1396 (1997) (10.1103/PhysRevLett.78.1396)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   4.900000E-01
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_B86_MGC Functional <=

    Becke 86 with modified gradient correction
    A. D. Becke.,  J. Chem. Phys. 84, 4524 (1986) (10.1063/1.450025)
    A. D. Becke.,  J. Chem. Phys. 85, 7184 (1986) (10.1063/1.451353)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_PW86 Functional <=

    Perdew & Wang 86
    J. P. Perdew and W. Yue.,  Phys. Rev. B 33, 8800 (1986) (10.1103/PhysRevB.33.8800)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_PBE Functional <=

    Perdew, Burke & Ernzerhof
    J. P. Perdew, K. Burke, and M. Ernzerhof.,  Phys. Rev. Lett. 77, 3865 (1996) (10.1103/PhysRevLett.77.3865)
    J. P. Perdew, K. Burke, and M. Ernzerhof.,  Phys. Rev. Lett. 78, 1396 (1997) (10.1103/PhysRevLett.78.1396)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   3.400000E-01
    Omega =   0.000000E+00

  => XC_GGA_X_RPBE Functional <=

    Hammer, Hansen, and Norskov
    B. Hammer, L. B. Hansen, and J. K. Nørskov.,  Phys. Rev. B 59, 7413 (1999) (10.1103/PhysRevB.59.7413)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_PBE_R Functional <=

    Revised PBE from Zhang & Yang
    Y. Zhang and W. Yang.,  Phys. Rev. Lett. 80, 890 (1998) (10.1103/PhysRevLett.80.890)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   7.500000E-01
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_N12 Functional <=

    Minnesota N12 correlation functional
    R. Peverati and D. G. Truhlar.,  J. Chem. Theory Comput. 8, 2310 (2012) (10.1021/ct3002656)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_N12 Functional <=

    Minnesota N12 exchange functional
    R. Peverati and D. G. Truhlar.,  J. Chem. Theory Comput. 8, 2310 (2012) (10.1021/ct3002656)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_PW91 Functional <=

    Perdew & Wang 91
    J. P. Perdew. In P. Ziesche and H. Eschrig, editors, Proceedings of the 75. WE-Heraeus-Seminar and 21st Annual International Symposium on Electronic Structure of Solids, 11. Berlin, 1991. Akademie Verlag.
    J. P. Perdew, J. A. Chevary, S. H. Vosko, K. A. Jackson, M. R. Pederson, D. J. Singh, and C. Fiolhais.,  Phys. Rev. B 46, 6671 (1992) (10.1103/PhysRevB.46.6671)
    J. P. Perdew, J. A. Chevary, S. H. Vosko, K. A. Jackson, M. R. Pederson, D. J. Singh, and C. Fiolhais.,  Phys. Rev. B 48, 4978 (1993) (10.1103/PhysRevB.48.4978.2)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_PW91 Functional <=

    Perdew & Wang 91
    J. P. Perdew. In P. Ziesche and H. Eschrig, editors, Proceedings of the 75. WE-Heraeus-Seminar and 21st Annual International Symposium on Electronic Structure of Solids, 11. Berlin, 1991. Akademie Verlag.
    J. P. Perdew, J. A. Chevary, S. H. Vosko, K. A. Jackson, M. R. Pederson, D. J. Singh, and C. Fiolhais.,  Phys. Rev. B 46, 6671 (1992) (10.1103/PhysRevB.46.6671)
    J. P. Perdew, J. A. Chevary, S. H. Vosko, K. A. Jackson, M. R. Pederson, D. J. Singh, and C. Fiolhais.,  Phys. Rev. B 48, 4978 (1993) (10.1103/PhysRevB.48.4978.2)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_MPW91 Functional <=

    mPW91 of Adamo & Barone
    C. Adamo and V. Barone.,  J. Chem. Phys. 108, 664 (1998) (10.1063/1.475428)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   5.000000E-01
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_P86 Functional <=

    Perdew 86
    J. P. Perdew.,  Phys. Rev. B 33, 8822 (1986) (10.1103/PhysRevB.33.8822)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   4.900000E-01
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_FT97 Functional <=

    Filatov & Thiel correlation
    M. Filatov and W. Thiel.,  Int. J. Quantum Chem. 62, 603 (1997) (10.1002/(SICI)1097-461X(1997)62:6<603::AID-QUA4>3.0.CO;2-#)
    M. Filatov and W. Thiel.,  Mol. Phys. 91, 847 (1997) (10.1080/002689797170950)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_FT97_B Functional <=

    Filatov & Thiel 97 (version B)
    M. Filatov and W. Thiel.,  Mol. Phys. 91, 847 (1997) (10.1080/002689797170950)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_SOGGA Functional <=

    Second-order generalized gradient approximation
    Y. Zhao and D. G. Truhlar.,  J. Chem. Phys. 128, 184109 (2008) (10.1063/1.2912068)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_SOGGA11 Functional <=

    Second-order generalized gradient approximation 2011
    R. Peverati, Y. Zhao, and D. G. Truhlar.,  J. Phys. Chem. Lett. 2, 1991 (2011) (10.1021/jz200616w)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_SOGGA11 Functional <=

    Second-order generalized gradient approximation 2011
    R. Peverati, Y. Zhao, and D. G. Truhlar.,  J. Phys. Chem. Lett. 2, 1991 (2011) (10.1021/jz200616w)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_GAM Functional <=

    Minnesota GAM correlation functional
    H. S. Yu, W. Zhang, P. Verma, X. He, and D. G. Truhlar.,  Phys. Chem. Chem. Phys. 17, 12146-12160 (2015) (10.1039/C5CP01425E)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_GAM Functional <=

    Minnesota GAM exhange functional
    H. S. Yu, W. Zhang, P. Verma, X. He, and D. G. Truhlar.,  Phys. Chem. Chem. Phys. 17, 12146-12160 (2015) (10.1039/C5CP01425E)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_OP_PBE Functional <=

    one-parameter progressive functional (PBE version)
    T. Tsuneda, T. Suzumura, and K. Hirao.,  J. Chem. Phys. 110, 10664 (1999) (10.1063/1.479012)
    T. Tsuneda, T. Suzumura, and K. Hirao.,  J. Chem. Phys. 111, 5656-5667 (1999) (10.1063/1.479954)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_PBE_SOL Functional <=

    Perdew, Burke & Ernzerhof SOL
    J. P. Perdew, A. Ruzsinszky, G. I. Csonka, O. A. Vydrov, G. E. Scuseria, L. A. Constantin, X. Zhou, and K. Burke.,  Phys. Rev. Lett. 100, 136406 (2008) (10.1103/PhysRevLett.100.136406)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_PBE_SOL Functional <=

    Perdew, Burke & Ernzerhof SOL
    J. P. Perdew, A. Ruzsinszky, G. I. Csonka, O. A. Vydrov, G. E. Scuseria, L. A. Constantin, X. Zhou, and K. Burke.,  Phys. Rev. Lett. 100, 136406 (2008) (10.1103/PhysRevLett.100.136406)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_P86VWN_FT Functional <=

    Perdew 86 based on VWN5 correlation, with more accurate value for ftilde
    J. P. Perdew.,  Phys. Rev. B 33, 8822 (1986) (10.1103/PhysRevB.33.8822)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_XC_B97_3C Functional <=

    Becke 97-3c by Grimme et. al.
    J. G. Brandenburg, C. Bannwarth, A. Hansen, and S. Grimme.,  J. Chem. Phys. 148, 064104 (2018) (10.1063/1.5012601)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_M06_L Functional <=

    Minnesota M06-L correlation functional
    Y. Zhao and D. G. Truhlar.,  J. Chem. Phys. 125, 194101 (2006) (10.1063/1.2370993)
    Y. Zhao and D. G. Truhlar.,  Theor. Chem. Acc. 120, 215 (2008) (10.1007/s00214-007-0310-x)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_M06_L Functional <=

    Minnesota M06-L exchange functional
    Y. Zhao and D. G. Truhlar.,  J. Chem. Phys. 125, 194101 (2006) (10.1063/1.2370993)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_REVM06_L Functional <=

    Minnesota revM06-L correlation functional
    Y. Wang, X. Jin, H. S. Yu, D. G. Truhlar, and X. He.,  Proc. Natl. Acad. Sci. U. S. A. 114, 8487-8492 (2017) (10.1073/pnas.1705670114)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_REVM06_L Functional <=

    Minnesota revM06-L exchange functional
    Y. Wang, X. Jin, H. S. Yu, D. G. Truhlar, and X. He.,  Proc. Natl. Acad. Sci. U. S. A. 114, 8487-8492 (2017) (10.1073/pnas.1705670114)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_M11_L Functional <=

    Minnesota M11-L correlation functional
    R. Peverati and D. G. Truhlar.,  J. Phys. Chem. Lett. 3, 117 (2012) (10.1021/jz201525m)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_M11_L Functional <=

    Minnesota M11-L exchange functional
    R. Peverati and D. G. Truhlar.,  J. Phys. Chem. Lett. 3, 117 (2012) (10.1021/jz201525m)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_MN12_L Functional <=

    Minnesota MN12-L correlation functional
    R. Peverati and D. G. Truhlar.,  Phys. Chem. Chem. Phys. 14, 13171 (2012) (10.1039/C2CP42025B)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_MN12_L Functional <=

    Minnesota MN12-L exchange functional
    R. Peverati and D. G. Truhlar.,  Phys. Chem. Chem. Phys. 14, 13171 (2012) (10.1039/C2CP42025B)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_MN15_L Functional <=

    Minnesota MN15-L correlation functional
    H. S. Yu, X. He, and D. G. Truhlar.,  J. Chem. Theory Comput. 12, 1280-1293 (2016) (10.1021/acs.jctc.5b01082)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_MN15_L Functional <=

    Minnesota MN15-L exchange functional
    H. S. Yu, X. He, and D. G. Truhlar.,  J. Chem. Theory Comput. 12, 1280-1293 (2016) (10.1021/acs.jctc.5b01082)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_REGTPSS Functional <=

    regularized TPSS correlation
    J. P. Perdew, A. Ruzsinszky, G. I. Csonka, L. A. Constantin, and J. Sun.,  Phys. Rev. Lett. 103, 026403 (2009) (10.1103/PhysRevLett.103.026403)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_MS0 Functional <=

    MS exchange of Sun, Xiao, and Ruzsinszky
    J. Sun, B. Xiao, and A. Ruzsinszky.,  J. Chem. Phys. 137, 051101 (2012) (10.1063/1.4742312)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_MS1 Functional <=

    MS1 exchange of Sun, et al
    J. Sun, R. Haunschild, B. Xiao, I. W. Bulik, G. E. Scuseria, and J. P. Perdew.,  J. Chem. Phys. 138, 044113 (2013) (10.1063/1.4789414)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_MS2 Functional <=

    MS2 exchange of Sun, et al
    J. Sun, R. Haunschild, B. Xiao, I. W. Bulik, G. E. Scuseria, and J. P. Perdew.,  J. Chem. Phys. 138, 044113 (2013) (10.1063/1.4789414)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_MVS Functional <=

    MVS exchange of Sun, Perdew, and Ruzsinszky
    J. Sun, J. P. Perdew, and A. Ruzsinszky.,  Proc. Natl. Acad. Sci. U. S. A. 112, 685-689 (2015) (10.1073/pnas.1423145112)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_TPSS Functional <=

    Tao, Perdew, Staroverov & Scuseria
    J. Tao, J. P. Perdew, V. N. Staroverov, and G. E. Scuseria.,  Phys. Rev. Lett. 91, 146401 (2003) (10.1103/PhysRevLett.91.146401)
    J. P. Perdew, J. Tao, V. N. Staroverov, and G. E. Scuseria.,  J. Chem. Phys. 120, 6898 (2004) (10.1063/1.1665298)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   6.250000E-01
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_TPSS Functional <=

    Tao, Perdew, Staroverov & Scuseria
    J. Tao, J. P. Perdew, V. N. Staroverov, and G. E. Scuseria.,  Phys. Rev. Lett. 91, 146401 (2003) (10.1103/PhysRevLett.91.146401)
    J. P. Perdew, J. Tao, V. N. Staroverov, and G. E. Scuseria.,  J. Chem. Phys. 120, 6898 (2004) (10.1063/1.1665298)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   5.000000E-01
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_REVTPSS Functional <=

    revised TPSS correlation
    J. P. Perdew, A. Ruzsinszky, G. I. Csonka, L. A. Constantin, and J. Sun.,  Phys. Rev. Lett. 103, 026403 (2009) (10.1103/PhysRevLett.103.026403)
    J. P. Perdew, A. Ruzsinszky, G. I. Csonka, L. A. Constantin, and J. Sun.,  Phys. Rev. Lett. 106, 179902 (2011) (10.1103/PhysRevLett.106.179902)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_REVTPSS Functional <=

    revised Tao, Perdew, Staroverov & Scuseria
    J. P. Perdew, A. Ruzsinszky, G. I. Csonka, L. A. Constantin, and J. Sun.,  Phys. Rev. Lett. 103, 026403 (2009) (10.1103/PhysRevLett.103.026403)
    J. P. Perdew, A. Ruzsinszky, G. I. Csonka, L. A. Constantin, and J. Sun.,  Phys. Rev. Lett. 106, 179902 (2011) (10.1103/PhysRevLett.106.179902)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_PKZB Functional <=

    Perdew, Kurth, Zupan, and Blaha
    J. P. Perdew, S. Kurth, A. Zupan, and P. Blaha.,  Phys. Rev. Lett. 82, 2544 (1999) (10.1103/PhysRevLett.82.2544)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_PKZB Functional <=

    Perdew, Kurth, Zupan, and Blaha
    J. P. Perdew, S. Kurth, A. Zupan, and P. Blaha.,  Phys. Rev. Lett. 82, 2544 (1999) (10.1103/PhysRevLett.82.2544)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_VSXC Functional <=

    VSXC (correlation part)
    T. V. Voorhis and G. E. Scuseria.,  J. Chem. Phys. 109, 400 (1998) (10.1063/1.476577)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_GVT4 Functional <=

    GVT4 (X part of VSXC)
    T. V. Voorhis and G. E. Scuseria.,  J. Chem. Phys. 109, 400 (1998) (10.1063/1.476577)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_SCAN Functional <=

    SCAN correlation of Sun, Ruzsinszky, and Perdew
    J. Sun, A. Ruzsinszky, and J. P. Perdew.,  Phys. Rev. Lett. 115, 036402 (2015) (10.1103/PhysRevLett.115.036402)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_SCAN Functional <=

    SCAN exchange of Sun, Ruzsinszky, and Perdew
    J. Sun, A. Ruzsinszky, and J. P. Perdew.,  Phys. Rev. Lett. 115, 036402 (2015) (10.1103/PhysRevLett.115.036402)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_REVSCAN Functional <=

    revised SCAN
    P. D. Mezei, G. I. Csonka, and M. Kállay.,  J. Chem. Theory Comput. 14, 2469-2479 (2018) (10.1021/acs.jctc.8b00072)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_REVSCAN Functional <=

    revised SCAN
    P. D. Mezei, G. I. Csonka, and M. Kállay.,  J. Chem. Theory Comput. 14, 2469-2479 (2018) (10.1021/acs.jctc.8b00072)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_R2SCAN Functional <=

    Re-regularized SCAN correlation by Furness et al
    J. W. Furness, A. D. Kaplan, J. Ning, J. P. Perdew, and J. Sun.,  J. Phys. Chem. Lett. 11, 8208-8215 (2020) (10.1021/acs.jpclett.0c02405)
    J. W. Furness, A. D. Kaplan, J. Ning, J. P. Perdew, and J. Sun.,  J. Phys. Chem. Lett. 11, 9248-9248 (2020) (10.1021/acs.jpclett.0c03077)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_R2SCAN Functional <=

    Re-regularized SCAN exchange by Furness et al
    J. W. Furness, A. D. Kaplan, J. Ning, J. P. Perdew, and J. Sun.,  J. Phys. Chem. Lett. 11, 8208-8215 (2020) (10.1021/acs.jpclett.0c02405)
    J. W. Furness, A. D. Kaplan, J. Ning, J. P. Perdew, and J. Sun.,  J. Phys. Chem. Lett. 11, 9248-9248 (2020) (10.1021/acs.jpclett.0c03077)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_TAU_HCTH Functional <=

    correlation part of tau-hcth
    A. D. Boese and N. C. Handy.,  J. Chem. Phys. 116, 9559 (2002) (10.1063/1.1476309)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_X_TAU_HCTH Functional <=

    tau-HCTH from Boese and Handy
    A. D. Boese and N. C. Handy.,  J. Chem. Phys. 116, 9559 (2002) (10.1063/1.1476309)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_X_HJS_PBE Functional <=

    HJS screened exchange PBE version
    T. M. Henderson, B. G. Janesko, and G. E. Scuseria.,  J. Chem. Phys. 128, 194105 (2008) (10.1063/1.2921797)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   4.000000E-01

    > Parameters <

  => XC_GGA_C_SOGGA11_X Functional <=

    To be used with HYB_GGA_X_SOGGA11_X
    R. Peverati and D. G. Truhlar.,  J. Chem. Phys. 135, 191102 (2011) (10.1063/1.3663871)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_X_SOGGA11_X Functional <=

    Hybrid based on SOGGA11 form
    R. Peverati and D. G. Truhlar.,  J. Chem. Phys. 135, 191102 (2011) (10.1063/1.3663871)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_MN12_SX Functional <=

    Minnesota MN12-SX correlation functional
    R. Peverati and D. G. Truhlar.,  Phys. Chem. Chem. Phys. 14, 16187 (2012) (10.1039/C2CP42576A)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_MN12_SX Functional <=

    Minnesota MN12-SX hybrid exchange functional
    R. Peverati and D. G. Truhlar.,  Phys. Chem. Chem. Phys. 14, 16187 (2012) (10.1039/C2CP42576A)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   1.100000E-01

    > Parameters <

  => XC_MGGA_C_MN15 Functional <=

    Minnesota MN15 correlation functional
    H. S. Yu, X. He, S. L. Li, and D. G. Truhlar.,  Chem. Sci. 7, 5032-5051 (2016) (10.1039/C6SC00705H)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_MN15 Functional <=

    Minnesota MN15 hybrid exchange functional
    H. S. Yu, X. He, S. L. Li, and D. G. Truhlar.,  Chem. Sci. 7, 5032-5051 (2016) (10.1039/C6SC00705H)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_N12_SX Functional <=

    Minnesota N12-SX correlation functional
    R. Peverati and D. G. Truhlar.,  Phys. Chem. Chem. Phys. 14, 16187 (2012) (10.1039/C2CP42576A)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_GGA_X_N12_SX Functional <=

    Minnesota N12-SX exchange functional
    R. Peverati and D. G. Truhlar.,  Phys. Chem. Chem. Phys. 14, 16187 (2012) (10.1039/C2CP42576A)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   1.100000E-01

    > Parameters <

  => XC_HYB_MGGA_X_MS2H Functional <=

    MS2 hybrid exchange of Sun, et al
    J. Sun, R. Haunschild, B. Xiao, I. W. Bulik, G. E. Scuseria, and J. P. Perdew.,  J. Chem. Phys. 138, 044113 (2013) (10.1063/1.4789414)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_MVSH Functional <=

    MVSh hybrid exchange functional
    J. Sun, J. P. Perdew, and A. Ruzsinszky.,  Proc. Natl. Acad. Sci. U. S. A. 112, 685-689 (2015) (10.1073/pnas.1423145112)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_BC95 Functional <=

    Becke correlation 95
    A. D. Becke.,  J. Chem. Phys. 104, 1040 (1996) (10.1063/1.470829)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   5.500000E-01
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_DLDF Functional <=

    Dispersionless Density Functional
    K. Pernal, R. Podeszwa, K. Patkowski, and K. Szalewicz.,  Phys. Rev. Lett. 103, 263201 (2009) (10.1103/PhysRevLett.103.263201)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_DLDF Functional <=

    Dispersionless Density Functional
    K. Pernal, R. Podeszwa, K. Patkowski, and K. Szalewicz.,  Phys. Rev. Lett. 103, 263201 (2009) (10.1103/PhysRevLett.103.263201)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_M05 Functional <=

    Minnesota M05 correlation functional
    Y. Zhao, N. E. Schultz, and D. G. Truhlar.,  J. Chem. Phys. 123, 161103 (2005) (10.1063/1.2126975)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_M05 Functional <=

    Minnesota M05 hybrid exchange functional
    Y. Zhao, N. E. Schultz, and D. G. Truhlar.,  J. Chem. Phys. 123, 161103 (2005) (10.1063/1.2126975)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_M05_2X Functional <=

    Minnesota M05-2X correlation functional
    Y. Zhao, N. E. Schultz, and D. G. Truhlar.,  J. Chem. Theory Comput. 2, 364 (2006) (10.1021/ct0502763)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_M05_2X Functional <=

    Minnesota M05-2X hybrid exchange functional
    Y. Zhao, N. E. Schultz, and D. G. Truhlar.,  J. Chem. Theory Comput. 2, 364 (2006) (10.1021/ct0502763)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_M06 Functional <=

    Minnesota M06 correlation functional
    Y. Zhao and D. G. Truhlar.,  Theor. Chem. Acc. 120, 215 (2008) (10.1007/s00214-007-0310-x)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_M06 Functional <=

    Minnesota M06 hybrid exchange functional
    Y. Zhao and D. G. Truhlar.,  Theor. Chem. Acc. 120, 215 (2008) (10.1007/s00214-007-0310-x)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_M06_2X Functional <=

    Minnesota M06-2X correlation functional
    Y. Zhao and D. G. Truhlar.,  Theor. Chem. Acc. 120, 215 (2008) (10.1007/s00214-007-0310-x)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_M06_2X Functional <=

    Minnesota M06-2X hybrid exchange functional
    Y. Zhao and D. G. Truhlar.,  Theor. Chem. Acc. 120, 215 (2008) (10.1007/s00214-007-0310-x)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_M06_HF Functional <=

    Minnesota M06-HF correlation functional
    Y. Zhao and D. G. Truhlar.,  J. Phys. Chem. A 110, 13126 (2006) (10.1021/jp066479k)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_M06_HF Functional <=

    Minnesota M06-HF hybrid exchange functional
    Y. Zhao and D. G. Truhlar.,  J. Phys. Chem. A 110, 13126 (2006) (10.1021/jp066479k)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_M08_HX Functional <=

    Minnesota M08 correlation functional
    Y. Zhao and D. G. Truhlar.,  J. Chem. Theory Comput. 4, 1849 (2008) (10.1021/ct800246v)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_M08_HX Functional <=

    Minnesota M08-HX hybrid exchange functional
    Y. Zhao and D. G. Truhlar.,  J. Chem. Theory Comput. 4, 1849 (2008) (10.1021/ct800246v)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_M08_SO Functional <=

    Minnesota M08-SO correlation functional
    Y. Zhao and D. G. Truhlar.,  J. Chem. Theory Comput. 4, 1849 (2008) (10.1021/ct800246v)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_M08_SO Functional <=

    Minnesota M08-SO hybrid exchange functional
    Y. Zhao and D. G. Truhlar.,  J. Chem. Theory Comput. 4, 1849 (2008) (10.1021/ct800246v)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_MGGA_C_M11 Functional <=

    Minnesota M11 correlation functional
    R. Peverati and D. G. Truhlar.,  J. Phys. Chem. Lett. 2, 2810 (2011) (10.1021/jz201170d)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_M11 Functional <=

    Minnesota M11 hybrid exchange functional
    R. Peverati and D. G. Truhlar.,  J. Phys. Chem. Lett. 2, 2810 (2011) (10.1021/jz201170d)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =           TRUE
    Alpha =   1.000000E+00
    Omega =   2.500000E-01

    > Parameters <

  => XC_HYB_MGGA_X_SCAN0 Functional <=

    SCAN hybrid exchange (SCAN0)
    K. Hui and J.-D. Chai.,  J. Chem. Phys. 144, 044114 (2016) (10.1063/1.4940734)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_REVSCAN0 Functional <=

    revised SCAN hybrid exchange (SCAN0)
    P. D. Mezei, G. I. Csonka, and M. Kállay.,  J. Chem. Theory Comput. 14, 2469-2479 (2018) (10.1021/acs.jctc.8b00072)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_BMK Functional <=

    Boese-Martin correlation for kinetics
    A. D. Boese and J. M. L. Martin.,  J. Chem. Phys. 121, 3405 (2004) (10.1063/1.1774975)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_BMK Functional <=

    Boese-Martin for kinetics
    A. D. Boese and J. M. L. Martin.,  J. Chem. Phys. 121, 3405 (2004) (10.1063/1.1774975)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_GGA_C_HYB_TAU_HCTH Functional <=

    correlation part of hyb-tau-hcth
    A. D. Boese and N. C. Handy.,  J. Chem. Phys. 116, 9559 (2002) (10.1063/1.1476309)
    GGA   =           TRUE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_HYB_MGGA_X_TAU_HCTH Functional <=

    Hybrid version of tau-HCTH
    A. D. Boese and N. C. Handy.,  J. Chem. Phys. 116, 9559 (2002) (10.1063/1.1476309)
    GGA   =           TRUE
    Meta  =           TRUE
    LRC   =          FALSE
    Alpha =   1.000000E+00
    Omega =   0.000000E+00

    > Parameters <

  => XC_LDA_C_VWN Functional <=

    Vosko, Wilk & Nusair (VWN5)
    S. H. Vosko, L. Wilk, and M. Nusair.,  Can. J. Phys. 58, 1200 (1980) (10.1139/p80-159)
    GGA   =          FALSE
    Meta  =          FALSE
    LRC   =          FALSE
    Alpha =   3.400000E-01
    Omega =   0.000000E+00

    > Parameters <
```