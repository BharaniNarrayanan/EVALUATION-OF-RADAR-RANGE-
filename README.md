# EVALUATION-OF-RADAR-RANGE
# Aim:
To calculate the maximum range of a radar system using the Radar Range Equation and verify the results through Scilab programming.
# Theory:
The Radar Range Equation is a fundamental relation used in radar system design to determine the maximum range at which a radar can detect a target. It is expressed as:

<img width="668" height="728" alt="image" src="https://github.com/user-attachments/assets/5374f296-5b8c-4a7a-9602-e7cb86582048" />

# Procedure:

1)Set Up the Scilab Environment: Open Scilab software and create a new script file (.sce).

2)Define the Input Parameters: Specify the transmitted power, transmitter and receiver gains, operating frequency, radar cross section, and minimum detectable power.

3)Compute the Wavelength: Calculate wavelength using the speed of light and operating frequency. 

4)Implement the Radar Range Equation: Use Scilab’s mathematical functions to compute the maximum radar range based on the formula. 

5)Execute the Script: Run the program to obtain and display the maximum radar range.

# Code:
```
lambda = 0.03;
sigma = 1;
const = (4 * %pi)^3;
Pt_vals = 0.1:0.1:30;
Gt_const1 = 30;
Pm_const1 = 1e-13;

Rmax_Pt = ((Pt_vals .* Gt_const1.^2 .* lambda.^2 .* sigma) ./ (const .* Pm_const1)).^(1/4);
Gt_vals = 1:1:500;
Pt_const2 = 2;
Pm_const2 = 1e-13;

Rmax_Gt = ((Pt_const2 .* Gt_vals.^2 .* lambda.^2 .* sigma) ./ (const .* Pm_const2)).^(1/4);
Pm_vals = logspace(-15, -10,40);
Pt_const3 = 2;
Gt_const3 = 30;

Rmax_Pm = ((Pt_const3 .* Gt_const3.^2 .* lambda.^2 .* sigma) ./ (const .* Pm_vals)).^(1/4);
subplot(3,1,1);
plot(Pt_vals, Rmax_Pt, 'r', 'LineWidth', 2);
xlabel("Transmitted Power Pt (W)");
ylabel("Max Range R (m)");
title("Rmax vs Pt");
subplot(3,1,2);
plot(Gt_vals, Rmax_Gt, 'g', 'LineWidth', 2);
xlabel("Antenna Gain Gt");
ylabel("Max Range R (m)");
title("Rmax vs Gt");
subplot(3,1,3);
plot(Pm_vals, Rmax_Pm, 'b', 'LineWidth', 2);
set(gca(), "x_scale", "log");
xlabel("Minimum Detectable Power Pm (W)");
ylabel("Max Range R (m)");
title("Rmax vs Pm");

```
# Output waveform:

<img width="1894" height="1012" alt="image" src="https://github.com/user-attachments/assets/8d434d4a-e337-4757-a3e4-2622c88ef68b" />

# Calculations:
![WhatsApp Image 2025-11-28 at 22 16 58_cb31c2e5](https://github.com/user-attachments/assets/da45213c-461e-4175-95c3-7d7e3ffce603)


# Result:
Thus, the maximum range of a radar system using the Radar Range Equation is calculated and verified through Scilab programming.
