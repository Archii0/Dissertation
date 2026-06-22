# An IR-Based Code Generation Framework for the OPS DSL using xDSL and MLIR

My third year project in partial requirement for a BSc Computer Science at the University of Warwick. This project was supervised by [Dr Gihan Mudalige](https://warwick.ac.uk/fac/sci/dcs/people/gihan_mudalige/).

## Abstract

> Stencil computations are widely used in scientific computing applications such as fluid dynamics, image processing, and seismic imaging, and require efficient execution across heterogeneous hardware architectures. Domain-specific languages (DSLs) address this challenge by providing higher-level abstractions that improve productivity while enabling performance portability. Modern compiler infrastructures such as MLIR and xDSL enable the construction of extensible, multi-level compilation pipelines through reusable intermediate representations and systematic lowering.
>
> This work develops an IR-based compilation pipeline for the OPS DSL. It is built on the experimental xDSL stencil compiler stack and introduces an OPS-specific compiler dialect within a multi-level IR framework. This is combined with a structured lowering pipeline that translates OPS programs into hardware-specific representations using composable xDSL and MLIR transformations. The framework is further extended with support for structured reduction operations over stencil fields. This is the first MLIR-based lowering compiler pipeline for the OPS DSL.
>
> The resulting pipeline produces numerically equivalent results to the original OPS implementation across sequential CPU and OpenMP executions, demonstrating correctness. It is additionally extended towards GPU code generation, establishing a foundation for lowering to heterogeneous execution, mapping out a path for full GPU support. The work benchmarks and compares performance against code generated using OPS’s existing source-to-source translation framework, highlighting opportunities for future optimisation.

**Keywords:** High Performance Computing (HPC), Compiler Design, Stencil Computations, Intermediate Representation (IR), Domain-Specific Language (DSL), xDSL, Multi-Level Intermediate Representation (MLIR)

## Code

The code for this project is split between two main repositories.

The first is a fork of OPS: [OPS-xDSL-MLIR](https://github.com/Archii0/OPS-xDSL-MLIR)

The second is fork of xDSL: [xDSL Fork](https://github.com/Archii0/xdsl)

## Open Source Contributions

My upstreamed work into xDSL can be seen in the [xDSL Repository](https://github.com/xdslproject/xdsl)

## Performance Improvements

If you actually took the time to read through my report (thank you) you will realise that the performance results of my solution are not nice to look at. This work was improved after the final report submission, and giving performance results that beat the original OPS solution.

This can be found in the `Performance_Update.pdf` file.


## Credits

The title page used in the dissertation final report is credited to Edmund Goodman, whose own dissertation [can be found here](https://github.com/EdmundGoodman/rust-in-hpc/tree/main).
