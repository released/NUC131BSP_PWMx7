# NUC131BSP_PWMx7


update @ 2025/09/25


1. initial below PWM , 

        PA.2:PWM1_CH0
		
        PA.1:PWM0_CH5
		
        PA.0:PWM0_CH4

        PA.12:PWM0_CH0
		
        PA.13:PWM0_CH1
		
        PA.14:PWM0_CH2
		
        PA.15:PWM0_CH3   

2. PA.2 , PA.1 , PA.0 , need to set alternate mult function , refer to TRM as below 

![image](https://github.com/released/NUC131BSP_PWMx7/blob/main/TRM_PA0_PA1_PA2.jpg)		

```c
    SYS->GPA_MFP &= ~(SYS_GPA_MFP_PA0_Msk | SYS_GPA_MFP_PA1_Msk | SYS_GPA_MFP_PA2_Msk);
    SYS->GPA_MFP |= (SYS_GPA_MFP_PA0_PWM0_CH4 | SYS_GPA_MFP_PA1_PWM0_CH5 | SYS_GPA_MFP_PA2_PWM1_CH0);
    SYS->ALT_MFP3 &= ~( SYS_ALT_MFP3_PA0_Msk | SYS_ALT_MFP3_PA1_Msk | SYS_ALT_MFP3_PA2_Msk );
    SYS->ALT_MFP3 |= (SYS_ALT_MFP3_PA0_PWM0_CH4 | SYS_ALT_MFP3_PA1_PWM0_CH5 | SYS_ALT_MFP3_PA2_PWM1_CH0);

```

3. below is LA capture 

when PWM setting as below , 

```c
    PWM_ConfigOutputChannel(PWM0, 0, 30000, 10);
    PWM_ConfigOutputChannel(PWM0, 1, 30000, 20);
    PWM_ConfigOutputChannel(PWM0, 2, 30000, 30);
    PWM_ConfigOutputChannel(PWM0, 3, 30000, 40);
    PWM_ConfigOutputChannel(PWM0, 4, 30000, 50);
    PWM_ConfigOutputChannel(PWM0, 5, 30000, 60);
    PWM_ConfigOutputChannel(PWM1, 0, 30000, 70);

    // Enable output of PWM0 channel 0
    PWM_EnableOutput(PWM0, PWM_CH_0_MASK|PWM_CH_1_MASK|PWM_CH_2_MASK|PWM_CH_3_MASK|PWM_CH_4_MASK|PWM_CH_5_MASK);
    PWM_EnableOutput(PWM1, PWM_CH_0_MASK);

    // Start
    PWM_Start(PWM0, PWM_CH_0_MASK|PWM_CH_1_MASK|PWM_CH_2_MASK|PWM_CH_3_MASK|PWM_CH_4_MASK|PWM_CH_5_MASK);
    PWM_Start(PWM1, PWM_CH_0_MASK);


```

![image](https://github.com/released/NUC131BSP_PWMx7/blob/main/LA.jpg)		