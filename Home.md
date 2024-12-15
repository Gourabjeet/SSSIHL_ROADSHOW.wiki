**Welcome to the SSSIHL_ROADSHOW wiki!**

_Sai Ram_



_This is with reference to the workshop conducted in our institute._

**AIM OF THE WORKSHOP:** VSD Squadron Mini circuit designing with blink/fade light codes

**Required applications:** Oracle virtualbox, Visual studio code, git.

_STEP 1:_

**1.1 Run the oracle virtual box application as shown in fig.1**

![image](https://github.com/user-attachments/assets/bbe88799-5c78-4103-9606-014e7e0ed6d0)
Fig.1

**1.2 Start the ubuntu software as shown in fig.2**

![image](https://github.com/user-attachments/assets/6e821a2f-cb99-4c66-b03a-bddf758b0075)
Fig.2

**1.3 Ubuntu software now runs as shown**

![image](https://github.com/user-attachments/assets/a44dcce4-c62a-4e35-817e-42fbce396c2f)

_STEP 2:_



**2.1.1 Open command prompt**





**2.1.2 Run the command **




      `sudo apt install gedit`


![image](https://github.com/user-attachments/assets/7552ad4d-5c4f-4b74-89e8-d2ace7d74f2c)

This is done to ensure the latest software is installed in system

**2.2 Run the command **

      `gedit`


![Screenshot 2024-12-13 100939](https://github.com/user-attachments/assets/f072a956-d3f2-41cf-bae4-e9987d751c15)

_STEP 3:_

**3.1 Run the command in the text editor as mentioned below in the text editor.**




`#include<stdio.h>`
`int main(){`
    `int sum = 0, i, n;`
    `printf("Enter the value of n = ");`
    `scanf("%d",&n);`
    `for(i = 1;i <= n;i++){`
       `sum = sum + i;`
    `}`
    `printf("The Sum of numbers from 1 to %d is %d\n",n,sum);`
    `return 0;`
`}`


![image](https://github.com/user-attachments/assets/64d951c9-69cd-48a9-9ab9-fa8800f44983)

**3.2 Name the file then as**

 `gcc happy`

(for e.g.).

**3.3 Keep it in some folder and then type**

 `gcc happy.c`

**3.4 Try for the commands given in the screenshot.**

![Screenshot 2024-12-13 103323](https://github.com/user-attachments/assets/9323800e-a793-4bbc-b4b4-6269848fcf7c)

**3.5 Then run the command mentioned below.**

**#1**

`riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o gcc.o gcc.c`

**Then run the command below.**

**#2**

`riscv64-unknown-elf-objdump -d gcc.o`



![image](https://github.com/user-attachments/assets/50e8084c-d98d-4536-8e54-c27f964b5381)

**The screenshot below shows the running command.**

![Screenshot 2024-12-13 105433](https://github.com/user-attachments/assets/2cfcfae9-65a2-491e-aa89-8c048b634ffa)

_STEP 4:_

**4.1 Run the command given below in command prompt in desktop.**

# Change directory to openlane flow directory
`cd Desktop/work/tools/openlane_working_dir/openlane`

![Screenshot 2024-12-13 121441](https://github.com/user-attachments/assets/f4106ae9-cb65-42a2-95b1-f44f53bbcf28)


**4.2 Then type**

`package require openlane 0.9`

![Screenshot 2024-12-13 121655](https://github.com/user-attachments/assets/f47d34e6-444b-40fb-98fb-9f413ca0dc40)




**4.3 Then type **

`prep -design picorv32a`

![Screenshot 2024-12-13 121736](https://github.com/user-attachments/assets/ee1a19ae-5d47-4b70-aef1-aa92eebdac85)

The output looks like this as synthesis is successful.


![Screenshot 2024-12-13 122522](https://github.com/user-attachments/assets/6a850a07-7a30-42a3-89b6-f04baddf213b)


![Screenshot 2024-12-13 123713](https://github.com/user-attachments/assets/d1962a54-bb7d-40d1-8f4b-005259b1b3a3)


Then we get the png file of the circuit designs as shown below and use the code given below.

`eog designs/picorv32a/runs/13-12_06-45/results/floorplan/picorv32a.floorplan.def.png`



![Screenshot 2024-12-13 124700](https://github.com/user-attachments/assets/865f183c-4e06-4e16-a1a5-8b9208b04265)

![Screenshot 2024-12-13 141023](https://github.com/user-attachments/assets/0069326c-fe3c-495e-ad84-1095e89fb8bb)


**4.4 Then run the command.**

`cd Desktop/work/tools/openlane_working_dir/openlane`
`docker`
`./flow.tcl -interactive`
`package require openlane 0.9`
`run_placement`
`prep -design picorv32a`
`run_synthesis`
`run_floorplan`
`eog designs/picorv32a/runs/13-12_07-00/results/floorplan/picorva32a.floorplan.def.png`
`run_placement`
`eog designs/picorv32a/runs/13-12_07-00/results/placement/picorva32a.placement.def.png`
`run_cts`
`run_routing`


![Screenshot 2024-12-13 144852](https://github.com/user-attachments/assets/c506e540-5bd0-4ebe-8b31-515c98428d5c)



![Screenshot 2024-12-13 145258](https://github.com/user-attachments/assets/1ec71711-0e76-43a0-b8bd-7da9dbb0123f)


_STEP 5:_

**5.1 Now open the vs code application.**

**5.2 Run the command **

`#include "debug.h"`
`#define TIME_PERIOD 1000`
`#define PRESC       0`
`#define PULSE       632`
`#define STEP_SIZE   10`
`volatile u16 val;`
`volatile u8 dir;`
`void TIM1_PWMOut_Init(void){`
    `GPIO_InitTypeDef GPIO_InitStructure={0};`
    `TIM_OCInitTypeDef TIM_OCInitStructure={0};`
    `TIM_TimeBaseInitTypeDef TIM_TimeBaseInitStructure={0};`
    `//RCC_APB2PeriphClockCmd( RCC_APB2Periph_GPIOC | RCC_APB2Periph_TIM1, ENABLE );`
    `RCC_APB2PeriphClockCmd( RCC_APB2Periph_GPIOD | RCC_APB2Periph_AFIO, ENABLE );`
    `RCC_APB1PeriphClockCmd( RCC_APB1Periph_TIM2, ENABLE );`
    `GPIO_PinRemapConfig(GPIO_FullRemap_TIM2, ENABLE);`
    `GPIO_InitStructure.GPIO_Pin = GPIO_Pin_6;`
    `GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF_PP;`
    `GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;`
    `GPIO_Init( GPIOD, &GPIO_InitStructure);`
    `TIM_TimeBaseInitStructure.TIM_Period = TIME_PERIOD;`
    `TIM_TimeBaseInitStructure.TIM_Prescaler = PRESC;`
    `TIM_TimeBaseInitStructure.TIM_ClockDivision = TIM_CKD_DIV1;`
    `TIM_TimeBaseInitStructure.TIM_CounterMode = TIM_CounterMode_Up;`
    `TIM_TimeBaseInit( TIM2, &TIM_TimeBaseInitStructure);`
    `TIM_OCInitStructure.TIM_OCMode = TIM_OCMode_PWM2;`
    `TIM_OCInitStructure.TIM_OutputState = TIM_OutputState_Enable;`
    `TIM_OCInitStructure.TIM_Pulse = PULSE;`
    `TIM_OCInitStructure.TIM_OCPolarity = TIM_OCPolarity_High;`
    `TIM_OC3Init( TIM2, &TIM_OCInitStructure );`
    `TIM_CtrlPWMOutputs(TIM2, ENABLE );`
    `//TIM_OC3PreloadConfig( TIM1, TIM_OCPreload_Disable );`
    `//TIM_ARRPreloadConfig( TIM1, ENABLE );`
    `TIM_Cmd( TIM2, ENABLE );`
`}`
`int main(void)`
`{`
    `NVIC_PriorityGroupConfig(NVIC_PriorityGroup_1);`
    `SystemCoreClockUpdate();`
    `Delay_Init();`
    `TIM1_PWMOut_Init();`
    `val = 0;`
    `dir = 0;`
    `// Loop`
    `while(1){`
        `val += (dir) ? -STEP_SIZE : STEP_SIZE;`
        `TIM_SetCompare3(TIM2, val);`
        `dir ^= (val == 1000 || val == 0) ? 1 : 0;`
        `Delay_Ms(15);`
    `}`
`}`



This command is used to fade the light in VSD Squadron Mini as shown in the video.









https://github.com/user-attachments/assets/18c9ea22-d408-49f9-b6eb-ac26bada4d6c



**5.3 This command given below is for the blinking light.**


`#include <ch32v00x.h>`
`#include <debug.h>`

`#define BLINKY_GPIO_PORT GPIOD`
`#define BLINKY_GPIO_PIN GPIO_Pin_6`
`#define BLINKY_CLOCK_ENABLE RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOD, ENABLE)`

`void NMI_Handler(void) __attribute__((interrupt("WCH-Interrupt-fast")));`
`void HardFault_Handler(void) __attribute__((interrupt("WCH-Interrupt-fast")));`
`void Delay_Init(void);`
`void Delay_Ms(uint32_t n);`

`int main(void)`
`{`
	`NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2);`
	`SystemCoreClockUpdate();`
	`Delay_Init();`

	`GPIO_InitTypeDef GPIO_InitStructure = {0};`

	`BLINKY_CLOCK_ENABLE;`
	`GPIO_InitStructure.GPIO_Pin = BLINKY_GPIO_PIN;`
	`GPIO_InitStructure.GPIO_Mode = GPIO_Mode_Out_PP;`
	`GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;`
	`GPIO_Init(BLINKY_GPIO_PORT, &GPIO_InitStructure);`

	`uint8_t ledState = 0;`
	`while (1)`
	`{`
		`GPIO_WriteBit(BLINKY_GPIO_PORT, BLINKY_GPIO_PIN, ledState);`
		`ledState ^= 1; // invert for the next run`
		`Delay_Ms(1000);`
	`}`
`}`

`void NMI_Handler(void) {}`
`void HardFault_Handler(void)`
`{`
	`while (1)`
	`{`
	`}`
`}`

https://github.com/user-attachments/assets/807f973b-bd7a-4064-af77-ab54c9f3dfec



******************************************Thank You******************************************

























 