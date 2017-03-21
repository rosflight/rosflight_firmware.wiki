- Introduction
    + Purpose
    + Parts List
    + Best Practices
- Installing and running Software
    + Installing software (ros, eigen, 32-bit dependencies, stm32flash etc...)
    + Description of `fcu_*` and `ros_*` packages
    + Flashing ROSflight
    + Running fcu_io
    + Base Station Setup? (This is mostly ROS networking, maybe we can punt to the ROS tutorials?)
- Putting the Hardware Together
    + Wiring Diagram
    + Motor Layouts
    + External Sensors (GPS, Sonar, Airspeed)
- Preflight Checks
    + Common Parameters to check
    + Checking control surface deflections/motor directions
    + Perfoming Sensor Calibration
- Getting good performance
    + Multirotor Gain Tuning guide
    + RC Calibration and trim calculation
- Autonomous Flight
    + Provide control from onboard computer
    + Fly waypoints with `ros_copter`
    + Fly waypoints with `ros_plane`

- Advanced - These may or may not be important to RC1.0
    + Custom Mixers
    + Temperature Calibration
    + Saving parameter files and sharing them to other aircraft
    + Extending `ros_copter` and `ros_plane` example classes
    + Simulating ROSflight with `fcu_sim`
    + Developing custom firmware code
    + Extending ROSflight to other flight controllers (board layer API)

- Technical Papers (Appendix of sorts, these are latex documents that have already been written)
    + Estimator Paper
    + State Machine Paper