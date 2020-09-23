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


[//]: # (This is a comment cuda-gdb with slurm)

<details><summary>cuda-gdb interactive mode</summary>
<p>

It is possible to use cuda-gdb on the compute node, provided that your
executable is compiled with `nvcc -g -G`. The `--pty` slurm flag is required
for interactive use:

```
srun -Cgpu --pty -n1 cuda-gdb ./mpi+cuda.exe 
```

`set cuda break_on_launch application` will pause the debugger inside the first
cuda kernel.  A typical output will look like this:

```
NVIDIA (R) CUDA Debugger 10.2 release
(cuda-gdb) set cuda break_on_launch application
(cuda-gdb) run -s 10 -n 40

Starting program: ...
# domain::distribute: 0.0120922s
# mpi::synchronizeHalos: 6.5925e-05s
# domain::buildTree: 0.00993199s
# updateTasks: 7.0373e-05s
[New Thread 0x2aab24fbd700 (LWP 15699)]
[Switching focus to CUDA kernel 0, grid 1, block (0,0,0), thread (0,0,0),
device 0, sm 0, warp 0, lane 0]

sphexa::sph::cuda::kernels::findNeighbors<double><<<(4,1,1),(256,1,1)>>>
(o=..., clist=0x2aab549f4000, n=1000, x=0x2aab54800000, y=0x2aab5487d000,
z=0x2aab548fa000, h=0x2aab54977000, displx=1, disply=1, displz=1, max=2, may=2, 
    maz=2, ngmax=150, neighbors=0x2aab54a00000, neighborsCount=0x2aab549f5000) 
    at include/sph/cuda/cudaFindNeighbors.cu:167
167	    const int pi = blockDim.x * blockIdx.x + threadIdx.x;

(cuda-gdb) print blockDim.x
$1 = 256
```

Another way is to insert breakpoint(s) inside the cuda kernel source file:

```
(cuda-gdb) break include/sph/cuda/cudaDensity.cu:23
Breakpoint 2 at 0x4178a9: file include/sph/cuda/cudaDensity.cu, line 23.
(cuda-gdb) continue
Continuing.
# domain::distribute: 0.0121143s
# mpi::synchronizeHalos: 6.8191e-05s
# domain::buildTree: 0.00945133s
# updateTasks: 5.6015e-05s
[New Thread 0x2aab24dbc700 (LWP 14181)]
[New Thread 0x2aab24fbd700 (LWP 14182)]
# FindNeighbors: 1.61212s
[Switching focus to CUDA kernel 0, grid 65, block (0,0,0), thread (0,0,0),
device 0, sm 0, warp 0, lane 0]

Thread 1 "mpi+omp+cuda.se" hit Breakpoint 2,
sphexa::sph::cuda::kernels::density<double><<<(4,1,1),(256,1,1)>>> (n=1000,
sincIndex=6, K=0.79043937697438049, ngmax=150, bbox=0x2aab653f4200,
clist=0x2aab653f4400, neighbors=0x2aab65548400, neighborsCount=0x2aab653f5400,
x=0x2aab65200000, y=0x2aab6527d000, z=0x2aab652fa000, h=0x2aab65377000,
m=0x2aab65400000, wh=0x2aab654fa000, whd=0x2aab65521200, ltsize=20000,
ro=0x2aab6547d000) at include/sph/cuda/cudaDensity.cu:23 

23	    const int tid = blockDim.x * blockIdx.x + threadIdx.x;
(cuda-gdb) print blockDim.x
$1 = 256
```

This [link](https://docs.nvidia.com/cuda/cuda-gdb/index.html) will take to the
documentation of cuda-gdb.

</p>
</details>
