# AERONAUTIC'S AXIS

In order to standardize all the analyses and tools, the geometric coordinate system (reference for CAD) will first be presented:

![cad_axis](https://github.com/user-attachments/assets/6447fc94-fc17-4eb4-b4a5-c55ed14a9d59)

An interesting point of standardization in the aeronautical world is the definition of the left (left hand - LH) and right (right hand - RH) sides of the aircraft. This nomenclature is always given from the pilot's point of view, i.e. the aircraft seen from behind.

By convention, the aircraft's reference axis is broken down into 3 main axes:

* Body axis
* Stability axis
* Wind axis

Here we have to reflect on the axes presented! The distinction between these axes is due to the need to evaluate the aircraft's response to a given angular attitude.

Therefore, the body axis presents the results seen by the body, without characterizing the angular influences. The stability axis translates the forces on the body in relation to the influence of the aircraft's angle of attack. Finally, the wind axis translates the responses on the body taking into account the influence of the angle of attack and sideslip angle.

$$
\left[ \vec{x}\right]_{s} = f(\alpha)
$$

$$
\left[ \vec{x}\right]_{w} = f(\alpha, \beta)
$$
# U.S. STANDARD ATMOSPHERE 1976

The U.S Standard Atmosphere, 1976 is an idealized, steady-state representation of the earth's atmosphere from surface to 90 km (geometric    altitude)
_______________
REFERENCES:
1. U.S. STANDARD ATMOSPHERE 1976
    [https://ntrs.nasa.gov/api/citations/19770009539/downloads/19770009539.pdf](https://ntrs.nasa.gov/api/citations/19770009539/downloads/19770009539.pdf)

## Gravity acceleration
![gravity](https://github.com/ponceRuhan/utilities/assets/95920192/92a32660-1ced-4a30-aab6-77b0dc5e1ef7)

## Temperature and speed of sound
![temperature_speedSound](https://github.com/ponceRuhan/utilities/assets/95920192/0ce743cc-9c1b-4d61-bdc1-6a5baacd3f8f)


## Dynamic viscosity and coefficient of thermal conductivity
![viscosity_thermalCond](https://github.com/ponceRuhan/utilities/assets/95920192/ba29fb98-7194-48e2-a481-0ca7f8e9d856)

# AIRSPEED

## Symbols


$V_t$ | True airspeed  |  $[m/s]$

$V_e$ | Equivalent airspeed | $[m/s]$

$V_c$ | Calibrated airspeed | $[m/s]$

$\vec{V}_t$ | True airspeed vector |  $[m/s]$

$\vec{V}_g$ | Speed with respect to the ground | $[m/s]$

$\vec{V}_w$ | Windspeed vector | $[m/s]$

$M$   | Mach number |  $[m/s]$

$a$ | Speed of sound | $[m/s]$

$a_{SL}$ | Speed of sound at sea-level | $[m/s]$

$p$ | Absolute static pressure | $[m/s]$

$p_{SL}$ | Absolute static pressure at sea-level | $[m/s]$

$q_c$ | Compressible dynamic pressure or Impact pressure | $[Pa]$

$\bar{q}$ | Dynamic pressure | $[Pa]$

$\gamma$ | ratio specific heat | 1.4 (constant)

$\rho$ | Mass density | $[\tfrac{kg}{m^3}]$

$\rho_{SL}$ | Mass density at sea-level | $[\tfrac{kg}{m^3}]$

## True airspeed
$$
\begin{equation}
 \vec{V}_{t} = \vec{V}_g + \vec{V}_w
\end{equation}
$$

Magnitude of true airspeed:

$$
\begin{equation}
 V_t = M a
\end{equation}
$$

## Mach number

Using the Bernoulli's equation for $M < 1$:

$$
q_c = p \left[ \left[ 1 + \left( \dfrac{(\gamma - 1)}{2} \right) M^2 \right]^{
     \left[ \tfrac{\gamma}{(\gamma-1)} \right] } - 1 \right]
$$

substituting $\gamma = 1.40$ for $M < 1$:

$$
M = \sqrt{5\left[ \left(\tfrac{q_c}{p} + 1 \right)^{\tfrac{2}{7}} - 1 \right]}
$$

and the Rayleight supersonic pitot equation for $M \geq 1$:

$$
 q_c  = p \left[ \left( \dfrac{(\gamma + 1)}{2} \right) M^2 \right]^{\tfrac{\gamma}{(\gamma - 
 1)}}\left[\dfrac{(\gamma + 1)}{\left( 1 - \gamma + 2\gamma M^2 \right)^{\tfrac{1}{(\gamma - 1)}}} 
 \right]^{\tfrac{1}{(\gamma - 1)} - 1 }
$$

solving

$$
M = 0.881285\sqrt{\left(\dfrac{q_c}{p} + 1 \right)\left( 1 - \dfrac{1}{7M^2} \right)^{2.5}}
$$

as can be seen, $M$ appears on both sides of the equation. One method to approach the supersonic M calculation in a computer algorithm is first determine if $M$ is indeed greater than 1.0 by calculating $M$ from the subsonic equation. If $M$ is greater thas 1.0 at that point, then use the value of $M$ from the subsonic equation as the initial condition in the supersonic equation. Then perform a simple iteration until $M$ converges to a value.

## Calibrated airspeed

The gauge is "calibrated" to read true airspeed at sea-level standard pressure and temperature.

for $V_c < a_{SL}$:

$$
V_c = a_{SL} \sqrt{5\left[ \left(\dfrac{q_c}{p_{SL}} + 1\right)^{\tfrac{2}{7}} - 1\right]}
$$

for $V_c \geq a_{SL}$:

$$
V_c = a_{SL} 0.881285 \sqrt{\left(\dfrac{q_c}{p_{SL}} + 1 \right) \left[1 - 
   \left[\dfrac{1}{7 \left(\tfrac{V_c}{a_{SL}} \right)^2}\right]\right]^{2.5}}
$$

note that $V_c$ occurs on both sides of equation. The solution is simply to use the subsonic formula to obtain a first iteration. It should be emphasized that the supersonic formula is $V_c \geq a_{SL}$ and NOT $M \geq 1$.

## Equivalent airspeed

Equivalent airspeed is defined from the incompressible dynamic pressure formula.

$$
\bar{q} = \dfrac{\rho V_t^2}{2} = \dfrac{\rho_{SL} V_e^2}{2}
$$

where

$$
\sigma = \dfrac{\rho}{\rho_{SL}}
$$

thus,

$$
V_e = V_t \sqrt{\sigma}
$$