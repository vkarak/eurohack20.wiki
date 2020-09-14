Several debugging tools are available on Piz Daint. This section should help
you getting started. Feel free to contact us on
[Slack](https://cscshack2020.slack.com/archives/C018AQT7CUR) for more
information.

[//]: # (This is a comment NVIDIA)

<details><summary>NVIDIA cuda-gdb and cuda-memcheck</summary>
<p>

* [cuda-gdb](https://docs.nvidia.com/cuda/cuda-gdb/index.html) is NVIDIA debugging tool,
* [cuda-memcheck](https://docs.nvidia.com/cuda/cuda-memcheck/index.html#cuda-memcheck-tools) is NVIDIA memory access error and leak detection tool.

* You man find useful the following example directories: 
  * cuda-gdb: \
  `/scratch/snx3000/piccinal/PrgEnv-gnu/sphexa_cudagdb_sqpatch_001mpi_001omp_30n_0steps/*.sh`
  * cuda-memcheck: \
  `/scratch/snx3000/piccinal/PrgEnv-gnu/sphexa_cudamem_sqpatch_001mpi_001omp_30n_0steps_memcheck/*.sh`

</p>
</details>

[//]: # (This is a comment DDT)

<details><summary>ARM Forge DDT</summary>
<p>

![DDT on Piz Daint](img/ddt.gif "DDT on Piz Daint")

* ARM Forge [DDT](https://developer.arm.com/products/software-development-tools/hpc/downloads/download-arm-forge)
provides source-level debugging of Fortran, C, and C++ codes. It can be
used for debugging serial, multi-threaded (OpenMP), multi-process (MPI) and
accelerated (Cuda, OpenACC) executables. It can be started either as a
graphical user interface (`ddt --connect`) using the remote client or in script
batch mode (`ddt --offline`).

To use ddt on _Piz Daint_, load the modulefiles:

```c
module load daint-gpu
module load ddt

> ddt -v
    Arm DDT
    Version: 20.1.1
```

To improve your debugging experience, we recommend to install the DDT client on
your laptop. Have a look at our documentation: 

* [user.cscs.ch/computing/analysis/ddt/](https://user.cscs.ch/computing/analysis/ddt/)

You may find useful the following compile/run scripts: \
`/scratch/snx3000/piccinal/PrgEnv-gnu/sphexa_cudaddt_sqpatch_001mpi_001omp_30n_0steps/*.sh`

</p>
</details>
