# Quadrotor Modeling and Simulation Project

## Author:‌E.Borzouei

This project implements the modeling and physical simulation of a quadrotor using **MATLAB/Simulink** and **Simscape Multibody**.  
The work covers parameter definition, coordinate frame selection, nonlinear dynamics formulation, hover linearization, and physical modeling/validation in Simscape.

---

## Project Objectives

The main goals of this project were:

- Define the physical parameters of the quadrotor
- Specify the body and inertial coordinate frames
- Derive the translational and rotational equations of motion
- Build a physical model in **Simscape Multibody**
- Validate the dynamic behavior of the model in simple simulation scenarios

> The optional state-space model generation step was not included in the final implementation.

---

## Project Structure
~~~text
quadrotor-project/
├── models/
│   └── quadrotor_simscape.slx
├── scripts/
│   └── init_quadrotor_params.m
├── docs/
├── .gitignore
└── README.md
~~~
---

## Implemented Steps

### 1. Quadrotor Parameter Definition

The basic quadrotor physical parameters were defined in the initialization script.

Defined parameters include:

- Mass
- Gravitational acceleration
- Principal moments of inertia
- Hover thrust

Example values used in this project:

matlab
m  = 0.468;          % kg
g  = 9.81;           % m/s^2
Ix = 4.856e-3;       % kg*m^2
Iy = 4.856e-3;       % kg*m^2
Iz = 8.801e-3;       % kg*m^2

U1_hover = m*g;

---

### 2. Coordinate Frames

Two coordinate systems were considered:

#### Inertial Frame
A fixed world reference frame used to describe the quadrotor position and orientation with respect to the environment.

#### Body Frame
A frame attached to the quadrotor body, used to express thrust and control torques.

The project follows the standard rigid-body modeling approach where:

- Translational motion is expressed with respect to the inertial frame
- Forces and torques are applied in the body frame
- Orientation relates the body frame to the inertial frame

> The final project configuration is based on **X-configuration** as the selected quadrotor layout convention.

---

### 3. Dynamic Modeling

The quadrotor dynamics were developed using rigid-body mechanics.

#### Translational Dynamics
The translational motion includes the effect of:

- gravity
- total thrust
- attitude-dependent coupling between body thrust and inertial acceleration

#### Rotational Dynamics
The rotational motion includes:

- roll, pitch, and yaw angles
- angular rates
- external control torques
- rigid-body inertia terms

The nonlinear model includes trigonometric terms and cross-coupling angular velocity terms.

---

### 4. Hover Linearization

For analysis and understanding, the nonlinear model was linearized around the **hover equilibrium point**.

Hover operating point:

- roll = 0
- pitch = 0
- yaw rate = 0
- angular rates = 0
- translational velocities = 0
- thrust = \( mg \)
- control torques = 0

The linearized model around hover becomes:

\[ \dot x = v_x,\qquad \dot y = v_y,\qquad \dot z = v_z \]

\[ \dot v_x = -g\theta,\qquad \dot v_y = g\phi,\qquad \dot v_z = -\frac{1}{m}u_1 \]

\[ \dot \phi = p,\qquad \dot \theta = q,\qquad \dot \psi = r \]

\[ \dot p = \frac{1}{I_x}u_2,\qquad \dot q = \frac{1}{I_y}u_3,\qquad \dot r = \frac{1}{I_z}u_4 \]

where:

- \(u_1 = U_1 - mg\)
- \(u_2 = U_2\)
- \(u_3 = U_3\)
- \(u_4 = U_4\)

This linearization step was used as a theoretical reference, although the optional state-space generation step was not included in the final project scope.

---

### 5. Simscape Multibody Physical Model

A physical quadrotor model was built using **Simscape Multibody**.

#### Main Blocks Used

- Solver Configuration
- Mechanism Configuration
- World Frame
- 6-DOF Joint
- Solid
- External Force and Torque
- Transform Sensor
- Simulink-PS Converter
- PS-Simulink Converter
- Scope

#### Physical Structure

text
World Frame --> 6-DOF Joint --> Solid

Additional blocks:

- **External Force and Torque** for applying total thrust and body torques
- **Transform Sensor** for measuring motion relative to the world frame

#### Gravity Setting

Gravity was defined in the `Mechanism Configuration` block as:

matlab
[0 0 -9.81]

#### Body Properties

The rigid body was defined with:

- mass = `m`
- inertia tensor based on `Ix`, `Iy`, `Iz`

---

### 6. Input Mapping Used in Simulation

At the physical model level, the quadrotor was simulated using equivalent rigid-body inputs:

\[ F_B = \begin{bmatrix}0\\0\\U_1\end{bmatrix}, \qquad \tau_B = \begin{bmatrix}U_2\\U_3\\U_4\end{bmatrix} \]

where:

- \(U_1\) is the total thrust
- \(U_2\) is roll torque
- \(U_3\) is pitch torque
- \(U_4\) is yaw torque

These were applied to the body using the **External Force and Torque** block.

---

### 7. Simulation and Validation

The physical model was tested in simple scenarios to verify that the observed behavior matched theoretical expectations.

#### Hover Test
Input:
- total thrust equal to hover thrust
- zero roll, pitch, and yaw torques

Expected result:
- approximately constant position
- no rotation
- zero net acceleration around equilibrium

Observed result:
- the model behaved as expected in hover conditions

#### Constant Torque Tests
Simple torque inputs were applied independently around roll, pitch, and yaw axes.

Expected theoretical behavior:
- angular acceleration proportional to applied torque
- angular rate increasing approximately linearly
- angle increasing approximately quadratically for short durations

Observed result:
- simulation trends were consistent with theoretical rigid-body dynamics

---

## Files

### `scripts/init_quadrotor_params.m`
Initialization script containing the physical parameters of the quadrotor.

### `models/quadrotor_simscape.slx`
Main Simscape Multibody model of the quadrotor rigid body.

---

## How to Run

1. Open MATLAB
2. Run the initialization script:

matlab
run('scripts/init_quadrotor_params.m')

3. Open the Simulink model:

matlab
open('models/quadrotor_simscape.slx')

4. Start the simulation from Simulink

---

## Notes

- The implemented physical model is a **rigid-body-level quadrotor model**
- Motor-level thrust allocation was not included in the final project scope
- The project uses **X-configuration** as the selected quadrotor layout convention
- State-space model generation was considered optional and was intentionally omitted

---

## Summary of Completed Work

This project successfully completed the following tasks:

- quadrotor parameter definition
- coordinate frame selection
- nonlinear dynamic modeling
- hover linearization for analysis
- physical implementation in Simscape Multibody
- simulation-based validation in simple test cases

---

## Future Extensions

Possible future improvements include:

- motor/propeller-level modeling
- thrust allocation for X-configuration
- automatic linearization from Simulink/Simscape
- controller design (PID, LQR, nonlinear control)
- trajectory tracking

---

## Tools Used

- MATLAB
- Simulink
- Simscape Multibody

---

Project prepared as a quadrotor modeling and simulation study using MATLAB/Simulink and Simscape Multibody.
