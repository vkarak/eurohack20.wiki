Welcome to the Eurohack20 wiki!

This page contains material for the Eurohack20 GPU Hackathon, held online from Sep. 21 to Sep. 20, 2020. The goal of the GPU Hackathon is to provide application development teams a conducive environment to jump-start development of accelerator-capable versions of their applications by providing access to the best mentors from the GPU community from supercomputing centers, vendors and universities.

# Slack workspace

Eurohack20 has a dedicated [Slack](https://cscshack2020.slack.com) workspace where we are going to share comments, material etc. during the hackathon.
Each team will also have its own slack channel for coordinating.
Please make sure to register to the workspace!


# Presentations

The teams are expected to do an initial and a final short presentations during the hackathon.
More details and templates will be shared in the  Slack channel.


# The Teams


## ARTisans

"The ICOsahedral Non-hydrostatic (ICON) model is a next generation, multiscale atmospheric general circulation model (AGCM) used by a growing number of weather centers and researchers for weather, climate and atmospheric transport simulations. In the coming years, it will replace a number of other models including the regional AGCM COSMO and the global AGCM ECHAM. ICON has been ported to GPUs with OpenACC directives, and is now in active scientific production on Piz Daint at CSCS. The ICON team successfully optimized the model at EuroHack19. Now teams like ours would like to leverage off that success to build a wider spectrum of GPU-enabled high-performance ICON-based modeling tools.


## Hack 'n' Splash

SPH-EXA has less than 3,000 modern C++ 14 LOC. It is open source and it runs both in pure CPU or hybrid CPU and GPU.
Our code solves the Lagrangian fluid equations within the Smoothed Particle Hydrodynamics framework and it can perform numerical simulations that are characteristic of CFD and Astrophysics. It also evaluates self-gravity, which is capital for astrophysical applications.

## ICOceaNics

ICON-O is a global ocean model and part of the ICON earth system model, which can be used to study climate dynamics on time scales from a season to millennia. ICON-O can also be run on its own with prescribed fluxes from the atmosphere. It simulates physical and thermodynamical processes in the ocean.

## IconicUSI

The numerical simulation of cardiac electrophysiology poses significant challenges. Most notably, traveling wave solutions show steep gradients in space and stiff dynamics in time. Such behavior is however limited to a narrow band in the space-time domain, advocating adaptive mesh refinement (AMR) in space-time as potentially beneficial. At ICS/USI we actively develop the software M.A.R.S., which implements 4-D AMR, and Propag-5, which is an established software for simulating cardiac electrophysiology.

## Nek5000

Nek5000 (nek5000.mcs.anl.gov) is an open-source code for the simulation of incompressible flow, including low-Mach number approximation. Nek5000 is widely used in a broad range of applications, including the study of thermal hydraulics in nuclear reactor cores, the modeling of ocean currents and the simulation of combustion in mechanical engines.

## Relastro

GReX solves the equations of general relativistic magnetohydrodynamics in dynamical space times. This allows for the modeling of accretion flows and mergers â€¨of compact objects. In particular the code can be used to compute gravitational waveforms and model the outflow from binary merger products that can be used to study the recent gravitational wave merger event from neutron stars, GW170817, and the associated optical counterparts.


## Trajectorists

The COSMO model (www.cosmo-model.org) is a numerical weather and regional climate model which is already employed on GPUs for operational weather prediction at MeteoSwiss and for weather and climate research at ETH Zurich. We are targeting a specific module of COSMO, the air parcel trajectory module, which computes Lagrangian air parcel trajectories (Miltenberger et al., 2013, https://doi.org/10.5194/gmd-6-1989-2013). This means that a large number of air parcels are tracked as they are advected by the wind through the four-dimensional model world. We are currently in the process of porting the module to GPUs, so a basic GPU version will be available by the time of the event. However, we do not expect optimal performance from this first “naive” implementation. Optimizing the performance of the module may require adaptations to the algorithm, the decomposition approach, and/or the communication strategy. We would strongly profit from the expert guidance provided during the hackathon.


## VeloxChem

Release version 1.0 of VeloxChem (https://veloxchem.org) encompasses response theory simulations of general linear (one-photon) electronic spectroscopies at the level of Hartree-Fock and Kohn-Sham DFT employing standard localized Gaussian basis sets. In the case of DFT, a set of standard exchange-correlation functionals are provided in the categories of pure, GGA, hybrid, long-range corrected, and short-range corrected.

## WIRE-EPFL

Focusing its application on wind energy, WiRE-LES is a large-eddy simulation (LES) solver developed in-housed by Wind Engineering and Renewable Energy Laboratory (WIRE) at Ã‰cole polytechnique fÃ©dÃ©rale de Lausanne (EPFL), for modelling atmospheric boundary layer (ABL) flows over terrains and wind farms. Numerically, it solves the spatial-filtered Navier-Stokes equations using pseudo-spectral method on the horizontal directions and finite difference method on the vertical direction, with the terrain modelled by the coordinate transform and the wind turbines parameterized as permeable disks in the flow.
