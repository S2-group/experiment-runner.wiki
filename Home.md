# Experiment-Runner

Experiment Runner is a generic framework to automatically execute measurement-based experiments on any platform. The experiments are user-defined, can be completely customized, and expressed in python code!

*(Experiment Runner is a generalization of our previous successful tool, [Robot Runner](https://github.com/S2-group/robot-runner), for which you can read more in our [ICSE 2021 tool demo paper](https://github.com/S2-group/robot-runner/tree/master/documentation/ICSE_2021.pdf).)*

**Contents**
* [Features](https://github.com/S2-group/experiment-runner/wiki/Features)
  * [Experiment Events](https://github.com/S2-group/experiment-runner/wiki/Features#Experiment-events)
* [Running](https://github.com/S2-group/experiment-runner/wiki/Running)
  * [Requirements](https://github.com/S2-group/experiment-runner/wiki/Running#requirements)
* [Plugins & Uses](https://github.com/S2-group/experiment-runner/wiki/Plugins-&-Uses)
  * **Wrappers:**
    * [CodecarbonWrapper](https://github.com/S2-group/experiment-runner/tree/master/experiment-runner/Plugins#codecarbonwrapperpy)
    * [WattsUpPro](https://github.com/S2-group/experiment-runner/tree/master/experiment-runner/Plugins#wattsuppropy)
  * **Profilers:**
    * [EnergiBridge](https://github.com/S2-group/experiment-runner/tree/master/examples/profilers/EnergiBridge)
    * [JoularCore](https://github.com/S2-group/experiment-runner/tree/master/examples/profilers/JoularCore)
    * [Linux PS](https://github.com/S2-group/experiment-runner/tree/master/examples/profilers/linux-ps-profiling)
    * [NvidiaML](https://github.com/S2-group/experiment-runner/tree/master/examples/profilers/NvidiaML)
    * [PicoCM3](https://github.com/S2-group/experiment-runner/tree/master/examples/profilers/PicoCM3)
    * [PowerJoular](https://github.com/S2-group/experiment-runner/tree/master/examples/profilers/PowerJoular)
    * [PowerLetrics](https://github.com/S2-group/experiment-runner/tree/master/examples/profilers/PowerLetrics)
    * [PowerMetrics](https://github.com/S2-group/experiment-runner/tree/master/examples/profilers/PowerMetrics)
  * **Example Projects:**
    * [Hello World](https://github.com/S2-group/experiment-runner/tree/master/examples/hello-world)
    * [Hello World Fibonacci](https://github.com/S2-group/experiment-runner/tree/master/examples/hello-world-fibonacci)
    * [Builtin Self Measurement](https://github.com/S2-group/experiment-runner/tree/master/examples/profilers/measure-self-profiling)
* [Internal Details](https://github.com/S2-group/experiment-runner/wiki/Internal-Details)

Demo:

[![ER Demo](http://img.youtube.com/vi/dZRhKRHlGXI/0.jpg)](https://www.youtube.com/watch?v=dZRhKRHlGXI "Experiment Runner Demo")
