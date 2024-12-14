Welcome to the SSSIHL_ROADSHOW wiki!

Sai Ram
This is with reference to the workshop conducted in our institute.

AIM OF THE WORKSHOP: VSD Squadron Mini circuit designing with blink/fade light codes

Required applications: Oracle virtualbox, Visual studio code, git.

STEP 1:
1.1 Run the oracle virtual box application as shown in fig.1
![image](https://github.com/user-attachments/assets/bbe88799-5c78-4103-9606-014e7e0ed6d0)
Fig.1

1.2 Start the ubuntu software as shown in fig.2
![image](https://github.com/user-attachments/assets/6e821a2f-cb99-4c66-b03a-bddf758b0075)
Fig.2

1.3 Ubuntu software now runs as shown
![image](https://github.com/user-attachments/assets/a44dcce4-c62a-4e35-817e-42fbce396c2f)

STEP 2:
2.1.1 Open command prompt
2.1.2 Run the command 
      sudo apt install gedit
![image](https://github.com/user-attachments/assets/7552ad4d-5c4f-4b74-89e8-d2ace7d74f2c)

This is done to ensure the latest software is installed in system

2.2 Run the command 
    gedit
![Screenshot 2024-12-13 100939](https://github.com/user-attachments/assets/f072a956-d3f2-41cf-bae4-e9987d751c15)

STEP 3:
3.1 Run the command in the text editor as mentioned below

#include<stdio.h>
int main(){
    int sum = 0, i, n;
    printf("Enter the value of n = ");
    scanf("%d",&n);
    for(i = 1;i <= n;i++){
       sum = sum + i;
    }
    printf("The Sum of numbers from 1 to %d is %d\n",n,sum);
    return 0;
}





 