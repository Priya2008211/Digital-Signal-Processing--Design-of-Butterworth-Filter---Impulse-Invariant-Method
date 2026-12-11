# Digital-Signal-Processing--Design-of-Butterworth-Filter---Impulse-Invariant-Method
## AIM:
To design of 2nd order Low Pass Butterworth Filter using using Impulse Invariant Transformation 
## SOFTWARE REQUIRED: 
MAT LAB R2012
## ALGORITHM:
Step 1: Open MAT LAB. Write the program. 

Step 2: Read the values of Ap,As,Pass band frequency,Stop band frequency.

Step 3: Initialise some conditions find out the order (N) value.

Step 4: Find out the transfer function of the filter and magnitude of that filter. 

Step 5: Plot the magnitude spectrum with x-label and y-label with suitable title. 

Step 6: Terminate the program.

## PROGRAM:
clc  

clear all  

close all  

Ap=input('enter the value of Ap');  

As=input('enter the value of As');  

wp=input('enter the PB frequency');  

ws=input('enter the SB frequency');  

T=input('enter the value of time');  

omega_p=(wp/T) 
omega_s=(ws/T)  

alpha_p=20*log10(Ap)  

alpha_s=20*log10(As)  

[N wc]=buttord(omega_p,omega_s,alpha_p,alpha_s,'s')  

[num den]=butter(N,1,'s')  

display('normalised transfer function');  

hs=tf(num,den)  

[num1 den1]=butter(N,wc,'s')  

display('unnormalised transfer function');  

hs1=tf(num1,den1)  

[numz denz]=impinvar(num1,den1,1/T)  

hz=tf(numz,denz,T)  

display('digital transfer function');  

w=0:pi/16:pi  

y=freqz(numz,denz,w); 

%MAGNITUDE SPECTRUM  

y1=abs(y);  

plot(w,y1);  

xlabel('frequency');  

ylabel('magnitude');  

title('magnitude response butterworth LPF');




## OUTPUT:
<img width="1600" height="801" alt="WhatsApp Image 2026-12-10 at 2 04 06 PM" src="https://github.com/user-attachments/assets/6269ea78-7bf4-437f-a530-6379c5ff8f2c" />


## RESULT:
<img width="1599" height="1235" alt="WhatsApp Image 2026-12-11 at 10 37 56 PM" src="https://github.com/user-attachments/assets/3ae004ab-6710-42fc-bc4d-075aab843d43" />

