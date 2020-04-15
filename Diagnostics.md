Initial thoughts on the type of diagnostics we want to carry out on the AMM7_zgr ensemble. 

### Pressure Gradient Testing
- Time evolution of `np.max( ( u**2 + v**2 )**0.5 )`
- Time evolution of errors relative to mean flow etc (make use of MIN and MAX in the XML output control files)
- ...

### Re-analysis
- Time evolution of cross shelf transport ([@jdha](https://github.com/jdha) particularly interested in Ekman drain)
- ...

### Other
- Time step limits for each `domain_cfg`
- ...