Here are listed the tasks for implementing the calibration approaches and data processing...

## 1st approach: gravity estimation projected on sensors frames

- implementation
- [ ] initial implementation on Matlab
- [ ] sanity tests: plot and check measured and estimated data
    - [ ] vector norm of gravity measurement
    - [ ] final cost function value
    - [ ] variance of computed offsets across random data subsets
    - [ ] apply computed offsets to initial offsets and run again: computed offsets should be null
    - [ ] check computed offsets on the real robot
- current issues:
- [ ] [faulty sensors](https://github.com/naveenoid/jointOffsetCalibInertial/issues/2)

## Integrate accelerometers in Gazebo iCub model for further easier testing of algorithms

- [ ] integrate 1 IMU into model
- [ ] full integration of IMUs from all URDF model accelerometers
- [ ] format IMUs outputs (through YARP port listener) to match accelerometer output format

## 2nd approach: projection on links

- implementation
- [ ] initial implementation on Matlab
- [ ] same sanity tests: plot and check measured and estimated data
- current issues:

## 3rd approach: reducing the scope of used accelerometers

- implementation
- [ ] initial implementation on Matlab
- [ ] same sanity tests: plot and check measured and estimated data
- current issues:

## compare 3 approaches:

- use Gazebo simulation to produce expected plots
