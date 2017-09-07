MG_2_6_0+PY8+Delphes (MLM, on default) (for record, Manuel: 0.1245 ± 9.6e-05 pb with MG_2_5_1)

|*Run*       |*MX1*  |*MX2*  |*coupling l1, l2, l2left*  |*X section*             |
|:-----------|:------|:------|:--------------------------|:-----------------------|
|RH 0+1j all |1TeV   |2TeV   |.1, .1, 0                  |0.1228 +- 0.0004594 pb  |
|RH 0+1j all |1TeV   |15TeV  |.1, .1, 0                  |0.118 +- 0.0003919 pb   |
|LH 0+1j all |1TeV   |15TeV  |.1, 0, .1                  |0.1186 +- 0.0004792 pb  |
|RH 0+1j all |2TeV   |15TeV  |.1, .1, 0                  |0.01564 +- 8.839e-05 pb |
|RH 0+1j all |4TeV   |15TeV  |.1, .1, 0                  |0.000304 +- 4.529e-06 pb|


MLM:
	
	#*********************************************************************
	# Matching parameter (MLM only)
	#*********************************************************************
	 1 = ickkw            ! 0 no matching, 1 MLM
	 1.0 = alpsfact         ! scale factor for QCD emission vx
	 False = chcluster        ! cluster only according to channel diag
	 5 = asrwgtflavor     ! highest quark flavor for a_s reweight
	 False  = auto_ptj_mjj  ! Automatic setting of ptj and mjj if xqcut >0
	                                   ! (turn off for VBF and single top processes)
	 30.0   = xqcut   ! minimum kt jet measure between partons


proc:

	import model BaryogenX2N1Maj_withLeft-full
	define pr = b b~ p
	define jet = b b~ j
	generate pr pr > n t,(t > W+ b) @0
	add process pr pr > n t~, (t~ > W- b~) @0
	add process pr pr > n t jet,(t > W+ b) @1
	add process pr pr > n t~ jet, (t~ > W- b~) @1
	output monoTop_0+1j_all
	
	
