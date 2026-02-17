# resume
PDF version of my résumé.


void roadrunner(uint32_t roadData){

	//theres 3 daisy chained chips with 8 bits each so 24 times
	for(int i = 0; i < 24; i++){

		//bit shift to 0th position so we can check it, mask everything else so only have 1 (car) or 0 (no car)
		if ((roadData >> i) & 0x01){

			//put volts to data pin, to pins1, 2 on 74hc and shift it in
			GPIO_SetBits(GPIOC, data);
		}

		//we can only get data when clock goes low to high so put it high
		GPIO_SetBits(GPIOC, clock);
		
		//i think we would then need to put clock back to low so we can see it for the next time it goes up once we actyuallys tart looping through it
		GPIO_ResetBits(GPIOC, clock);



	}
}
