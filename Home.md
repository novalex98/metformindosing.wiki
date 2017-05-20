Welcome to the metformin dosing wiki!

---- Metformin Dosing Model ----

Two major parts:
	1) PK model
			a. model by Stepensky et al. (2002)
			b. Pulse train input of metformin 
			to the gut lumen compartment
			c. Zero initial conditions
	2) PD model
			a. We have three alternatives for this part
				- Alexander's model
				- Jasmin's model
				- Stepensky et al. (2002) PD model
				N.B. For the first two alternatives
				we need to do a parameter estimation
				for whole (combinination of PK and PD)
				model.
	
	Notes:
		1) In most models, we have the Metformin-related
		change in glucose amount (R) as the result. We can simply
		define an Initial glucose amount in the blood (G0),
		and subtract R from it to get the amount of glucose (G)
		in the blood.
		
		2) We may approximate that blood glucose is only affected
		by metformin, and eating (F). We already know how to take
		account for the reductive effect of metformin. We can assume
		that patient has a regular pattern of eating, and during in
		the course of eating, his blood glucose is added instantaneously,
		or is increasing with at a constant rate; so we need another
		pulse wave train. 
		
		G=G0-R-F
		
		where F is added as a square wave train instantaneously or with
		a lag to the amount of Glucose.
		
		3) We may compare the pattern of glucose with its normal range.
		(On the same plot)
	
	        4) We do not need to consider insulin.
				