Initial thoughts on the type of diagnostics we want to carry out on the AMM7_zgr ensemble. 

### Pressure Gradient Testing
- Time evolution of `np.max( ( u**2 + v**2 )**0.5 )`
- Velocity errors relative to mean flow (make use of MIN and MAX in the XML output control files)
- Time evolution of basin averaged kinetic energy
- Time evolution of kinetic energy averaged over different depth ranges
- https://link.springer.com/article/10.1007/s10236-018-1189-x
- ...

### Re-analysis
- Time evolution of cross shelf transport ([@jdha](https://github.com/jdha) particularly interested in Ekman drain)
- Slope current variability
- Overflow across the Wyville Thomson Ridge into the Rockall Trough ([@oceandie](https://github.com/oceandie) particularly interested in overflows and cascading)
- Water masses (e.g. issue with Mediterranean water in O'Dea et al. 2017) 
- Time evolution of along slope and cross shelf transport on upper slope below the shelfbreak (500m?)
- Vertical structure of transports along/cross depth contour
- ...

### Skill Assessment:
- Tidal performance: harmonic analysis and comparison against NW European shelf gauges.
- SST performance: different? levels of mixing at the shelf edge would modify shelf edge SST
- Assessment against old (2012?) FASTNEt shelfedge moorings?
- MLD: assessment against climatology?
- https://www.sciencedirect.com/science/article/pii/S1463500305000120


### Other
- Time step limits for each `domain_cfg`
- Sensitivity of lateral viscosity and PGE
- ...