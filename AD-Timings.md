## Stabilized incompressible Navier Stokes

### Test specs

- MOOSE's Navier-Stokes `ad_lid_driven_stabilized.i`
- 200x200 mesh
- default backing array size of 50
- Computer specs:
    - MacBook Pro running Mojave 10.14.5
    - 2.4 GHz Intel Core i9
    - 32 GB 2400 MHz DDR4

### SNESComputeJacobian timing

- MOOSE non-sparse config: 9.61 seconds
- MOOSE sparse config: 9.22 seconds