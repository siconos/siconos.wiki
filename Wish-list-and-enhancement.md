Here is a wish list for siconos. update 31-03-2020

Do not hesitate to open a PR or an issue when we start to work on a subject.

Do not also to open a new wiki pages for discussion or use  gitter siconos forum.

### General

* Improve use of siconos as a library. Siconos error handling. [Issue #97](https://github.com/siconos/siconos/issues/97)
* Swig wrappers splitting and without directors [Issue #289](https://github.com/siconos/siconos/issues/289)

### CI/port/packages
* Serialization build and test is missing in travis [Issue #290](https://github.com/siconos/siconos/issues/290)
* [windows] port of Siconos [Issue #269](https://github.com/siconos/siconos/issues/269)
### Numerics
* Use OOQP to solve QP. Ex remove ql0001_ from the siconos sources [Issue #251](https://github.com/siconos/siconos/issues/251)
* Rework NEWTONMIN solver [Issue #175](https://github.com/siconos/siconos/issues/175)
* Merge all Newton loops [Issue #168](https://github.com/siconos/siconos/issues/168)
* Implement infinite bounds in Relay [Issue #17](https://github.com/siconos/siconos/issues/17)
* Implementation of Mixed FC3D in place of generic Mechanical system

### Kernel

* High level nsds [PR #264](https://github.com/siconos/siconos/pull/264)

   [see details here](https://github.com/siconos/siconos/wiki/High-level-formulation-for-NSDS)
* [Coupling NewtonEulerDS with nonlinear links (spring, dashpot, ...)](https://github.com/siconos/siconos/wiki/Coupling-NewtonEulerDS) [Issue #185](https://github.com/siconos/siconos/issues/185)
* One Step NS problem "blocks" computation [Issue #184](https://github.com/siconos/siconos/issues/184)
* SiconosVector implementation [Issue #127](https://github.com/siconos/siconos/issues/127)
* Ergonomics of SiconosVector initialization[Issue #145](https://github.com/siconos/siconos/issues/145)
* [Kernel] use sundials integrators (CVODE and ARKode) as OSI for EventDriven Strategy instead of odepack [Issue #23](https://github.com/siconos/siconos/issues/23)
* [Kernel] Do not selfthrow if Lsodar fails [Issue #44](https://github.com/siconos/siconos/issues/44)
* Constraints at the position level for mechanical systems [Issue #108](https://github.com/siconos/siconos/issues/108)


### Mechanics
* move occ/mechanisms under collision (transfer mechanisms into mechanics using mechanics_hdf5) [Issue #234](https://github.com/siconos/siconos/issues/234)

   Part of this work has already been done (see the watch escapement mechanism).
   We are now waiting to test on serious benchmarks of circuit breakers.

* tests are needed for mechanics_io and vview [Issue #260](https://github.com/siconos/siconos/issues/260)
* Reading and completing the documentation of mechanics interface [Issue #248](https://github.com/siconos/siconos/issues/248)
* Force calculation utilities [Issue #167](https://github.com/siconos/siconos/issues/167)
* File format discussion [Issue #153](https://github.com/siconos/siconos/issues/153)

### Control
* Reading and completing the documentation of mechanics interface [Issue #248](https://github.com/siconos/siconos/issues/248)
