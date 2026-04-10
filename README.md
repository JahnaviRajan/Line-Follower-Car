# Line-Follower-Car
Overview

A 2-wheel line follower robot using Arduino and dual IR sensors to detect and follow a black line on a white surface.

 Components
Arduino (ATmega328P)
2 × IR Sensors
Motor Driver (L298N)
2 × DC Motors
Chassis + Wheels + Battery

Working
White → LOW, Black → HIGH
Both white → move forward
Right black → turn left
Left black → turn right
Both black → move forward

Motors are controlled using PWM for speed and direction.

Improvements
PID control for smoother tracking
More sensors for accuracy
Encoder-based closed-loop control
