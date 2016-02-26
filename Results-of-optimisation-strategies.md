We list here the significant results on the several optimisation strategies.

### 1st approach, all accelerometers of left leg, raw measures, options below
```
For FUNCTION 'fminunc'
Display: 'iter'
MaxFunEvals:
MaxIter:
TolFun:  1e-7
TolX: 0.1 (Encoders accuracy => 12 bits for 360 deg => 1 tick =
0.087 deg ~ 0.1 deg)
FunValCheck: 'on'
ActiveConstrTol:
Algorithm: 'interior-point'
```

### 1st approach, all accelerometers of left leg, sensor frames corrected, options below

Correction is applied as follows:
- we consider 10B6 and 10B7 frames as is
- for 10B3 / 4 / 8 / 12, we invert the x & y coordinated returned by the estimator.

```
Final optimization results. Each column stands for a random init of the data subset.
Optimal offsets Dq (in radians):

optimalDq =

    0.0310    0.0310    0.0311    0.0310    0.0310
   -0.0107   -0.0107   -0.0108   -0.0107   -0.0108
    0.0370    0.0370    0.0371    0.0370    0.0370
   -0.0100   -0.0100   -0.0100   -0.0100   -0.0100
   -0.0013   -0.0013   -0.0013   -0.0013   -0.0013
   -0.0002   -0.0002   -0.0003   -0.0003   -0.0002

Mean cost (in (m.s^{-2})^2):

ans =

   59.9777   59.9777   59.9778   59.9776   59.9777

optimization function exit flag:

exitflag =

     2     2     2     2     2

other optimization info:

output = 

1x5 struct array with fields:
    iterations
    funcCount
    stepsize
    firstorderopt
    algorithm
    message

Standard deviation for each joint offset:

std_optDq =

   1.0e-04 *

    0.4558
    0.0444
    0.4646
    0.0352
    0.0164
    0.0363
```
Mean cost ~7m.s^-2
Variance is still good, and `optimalDq < 0.04 rad < 0.01*pi ~ 2.3 deg`

### 1st approach, accelerometers 10B3/4, 10B6/7, 10B8, 10B12 of left leg, sensor frames corrected, options below

```
Final optimization results. Each column stands for a random init of the data subset.
Optimal offsets Dq (in radians):

optimalDq =

   -0.1834   -0.1833   -0.1833   -0.1833   -0.1834
    0.0293    0.0293    0.0293    0.0293    0.0293
   -0.1870   -0.1868   -0.1868   -0.1868   -0.1869
   -0.5056   -0.5056   -0.5056   -0.5056   -0.5056
    0.8287    0.8287    0.8288    0.8288    0.8287
    0.1920    0.1920    0.1920    0.1920    0.1919

Mean cost (in (m.s^{-2})^2):

ans =

   15.2521   15.2520   15.2520   15.2519   15.2520

optimization function exit flag:

exitflag =

     2     2     2     2     2

other optimization info:

output = 

1x5 struct array with fields:
    iterations
    funcCount
    stepsize
    firstorderopt
    algorithm
    message

Standard deviation for each joint offset:

std_optDq =

   1.0e-04 *

    0.6464
    0.2619
    0.6582
    0.1944
    0.2205
    0.1214
```
We get a worse result than with all the accelerometers.
