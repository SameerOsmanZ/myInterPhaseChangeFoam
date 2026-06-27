# Numerical Simulation of Boiling Regimes

Boiling is a complex phenomenon to model and to validate. It is one of the most challenging physics of Computational Fluid Dynamics (CFD), due to its multi-phase nature and the presence of dynamic interfaces. In this project the OpenFOAM multiphase solver `interPhaseChangeFoam` is modified based on work done by Anderson [1]. The mass transfer model used in this solver is Kunz [2]. This project proves the ability of the modified `interPhaseChangeFoam` solver in the prediction of phase change due to heat and mass transfer.

[1] Martin Andersen. A interphasechangefoam tutorial. CFD with OpenSource Software, A course at Chalmers University of Technology, 2011.

[2] Robert F Kunz, David A Boger, David R Stinebring, Thomas S Chyczewski, Jules W Lindau, Howard J Gibeling, Sankaran Venkateswaran, and TR Govindan. A preconditioned navier stokes method for twophase flows with application to cavitation prediction. Computers & Fluids, 29(8):849-875, 2000.

---

## Features

`myInterPhaseChangeFoam` is an extended solver designed for simulating **non-isothermal boiling** (nucleate, transition, and film boiling). 
- **Temperature Equation**: A custom energy transport equation is solved coupled with the momentum and phase fraction equations.
- **Dynamic Saturation Pressure**: Instead of a uniform constant, the saturation pressure (`pSat`) is calculated dynamically across the domain as a function of the local temperature field using the **August-Roche-Magnus formula**.

## OpenFOAM v2506 Compatibility Updates

This solver was originally written by [Milad Bagheri](https://github.com/MiladBagheri/Numerical-Simulation-of-Boiling-Regimes) for OpenFOAM v1806. It has been thoroughly refactored and ported to be fully compatible with the modern **OpenFOAM v2506** API. Key updates include:

- **MULES API Update**: Replaced hardcoded `1` and `0` arguments with `oneField()` and `zeroField()` in implicit/explicit MULES solver calls. Added support for `alphaPhi10` caching.
- **Modernized Dictionaries**: Upgraded legacy `lookup()` and `readLabel()` methods to the modern `get<Type>()` and `readEntry()` syntaxes. Replaced `min(max())` with `clamp()`.
- **Runtime Selection Tables (RTS)**: Completely rewrote the phase change model factory (`phaseChangeTwoPhaseMixtureNew.C`) to utilize the v2506 `componentsConstructorTable` API and `FatalIOErrorInLookup`.
- **Solver & Mesh Overhauls**: Removed the deprecated `mesh.solver()` wrapper from pressure equation solvers. Accounted for mesh motion fluxes (`mesh.phi()`) in `alphaEqnSubCycle.H` for the DyMFoam variant.
- **Build System Fixes**: Reorganized `Make/options` and library structures to prevent duplicate RTS registrations that would otherwise cause `double free or corruption` runtime errors when overriding default models.

---

## Building the Solver

To compile the solver and its phase change libraries, ensure you have an active OpenFOAM v2506 environment.

```bash
# 1. Source OpenFOAM environment
source /usr/lib/openfoam/openfoam2506/etc/bashrc

# 2. Navigate to the solver directory
cd myInterPhaseChangeFoam

# 3. Generate the required symlinks for the custom mixture library
cd phaseChangeTwoPhaseMixtures
wmakeLnInclude .
cd ..

# 4. Compile the solver and the library
./Allwmake -j
```
The compiled binaries (`myInterPhaseChangeFoam` and `interPhaseChangeDyMFoam`) will be placed automatically into your `$FOAM_USER_APPBIN` directory, ready to be used from anywhere.

---

## Included Test Case: NucleateBoiling3D

A 3D test case is included to demonstrate and validate the solver's capabilities. 
The case simulates water pool boiling from a heated horizontal flat surface.
- **Mesh**: Generated using `blockMesh`.
- **Boundary Conditions**: The bottom patch (`wallHot`) is held at a constant `378.15 K`, while the `outlet` patch is at `278.15 K`.
- **Phase Change Model**: Uses the custom `Kunz` model defined in `constant/transportProperties` with coefficients $C_c = 0.9$ and $C_v = 0.9$. Thermal diffusivity `DT` is set to $2.3 \times 10^{-5}$.

### Running the Case

```bash
cd NucleateBoiling3D
blockMesh
myInterPhaseChangeFoam
```
