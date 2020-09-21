Several performance analysis tools are available on Piz Daint. This section
should help you getting started. Feel free to contact us on
[Slack](https://cscshack2020.slack.com/archives/C018AQT7CUR) for more
information.

[//]: # (This is a comment nsight)

<details><summary>Nvidia nsight</summary>
<p>

* Nsight™ [Systems](https://developer.nvidia.com/nsight-systems) is NVIDIA®
  system-wide performance analysis tool. It is installed on Piz Daint.
* Nsight™ [Compute](https://developer.nvidia.com/nsight-compute) is not supported
on Piz Daint Pascal P100 gpus.

To use nsight systems on _Piz Daint_, load the modulefiles:

```c
module load daint-gpu
module load nvidia-nsight-systems

> nsys -v
    NVIDIA Nsight Systems version 2020.3.1.72-e5b8014
```

To improve your user experience, we recommend to install the
[client](https://developer.nvidia.com/gameworksdownload#?dn=nsight-systems-2020-3)
on your laptop. After transferring the files created by the tool to your
laptop, open them in the client to get a graphical report:

![nsys on Piz Daint](img/nsys.gif)

You may find useful the following compile/run scripts: \
`/scratch/snx3000/piccinal/PrgEnv-gnu/sphexa_nsyscuda_sqpatch_002mpi_001omp_40n_3steps/*.sh
`

</p>
</details>

[//]: # (This is a comment NVPROF)

<details><summary>Nvidia nvvp/nvprof</summary>
<p>

* [NVVP](https://developer.nvidia.com/nvidia-visual-profiler) is NVIDIA® visual
  profiler. It uses [nvprof](https://docs.nvidia.com/cuda/profiler-users-guide/index.html#profiling-modes)
  to collect performance data on GPUs.

To use nvprof on _Piz Daint_, load the modulefiles:

```c
module load daint-gpu
module load craype-accel-nvidia60

> nvprof -V
    Release version 10.2.89 (21)
```

To improve your user experience, we recommend to install the nvvp on your
laptop: either use `sudo apt install nvidia-visual-profiler` or download it
[here](https://developer.nvidia.com/nvidia-hpc-sdk-download). After
transferring the files created by the tool to your laptop, open them in the
nvvp client to get a graphical report:

![nvvp1 on Piz Daint](img/nvvp_1.gif)

Kernel Guided Analysis is available too:

![nvvp2 on Piz Daint](img/nvvp_2.gif)

You may find useful the following compile/run scripts: \
`/scratch/snx3000/piccinal/PrgEnv-gnu/sphexa_nvprofcuda_sqpatch_002mpi_001omp_40n_3steps/*.sh`

</p>
</details>

[//]: # (This is a comment PGI_ACC)

<details><summary>PGI_ACC_TIME/PGI_ACC_NOTIFY (OpenACC)</summary>
<p>

* If you set the environment variable `PGI_ACC_TIME` to 1, the runtime will
summarize the time taken for data movement between the host and GPU, and
computation on the GPU.
* If you set the environment variable `PGI_ACC_NOTIFY`, the runtime will write
out a line for each kernel launch and/or data movement. When set to an
integer value, the value, is used as a bit mask to print information about
kernel launches (value 1), data transfers (value 2), region entry/exit (value
4), wait operations or synchronizations with the device (value 8), and device
memory allocates and deallocates (value 16).
* If you need to separate the performance data into 1 file per mpi rank, you
may want to use a wrapper script:

> cat tool.sh

```bash
#!/bin/bash
export PGI_ACC_TIME=1
./myexe $@ 2> `hostname`.$SLURM_NODEID.$SLURM_PROCID.rpt
```
and run your executable with:
```
chmod u+x tool.sh
srun ./tool.sh
```
</p>
</details>

[//]: # (This is a comment P100/V100)

<details><summary>P100/V100</summary>
<p>

* Piz Daint is CSCS Cray XC systems. Eacn comput node has 1 Pascal NVIDIA gpu.
* OpenACC compilers:
![OpenACC](img/compilers.png)
* deviceQuery:
![deviceQuery](img/deviceQuery.png)
* nvaccelinfo:
![nvaccelinfo](img/img/nvaccelinfo.png)

</p>
</details>
