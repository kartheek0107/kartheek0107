# hey, i'm Kartheek.

I build numerical code in C++ and experiment with MLIR. I like the part where a better algorithm meets a better memory layout, and the profiler gets less depressing.

Currently digging into compiler transformations, data locality, and how much intermediate data a pipeline really needs to keep around.

### worth a look

**[Fast-DQLCT](https://github.com/kartheek0107/Fast-DQLCT)** · C++23 / numerical computing  
Quaternion signal processing with a Bluestein-based **O(N log N)** transform, a custom radix-2 FFT, precomputed chirps, and reusable per-thread scratch buffers. Numerical tests compare the fast path against a direct Hamilton-sum reference, including non-power-of-two inputs.

**[auvio](https://github.com/kartheek0107/auvio)** · C++ / MLIR / work in progress  
An audio dialect with a rewrite pass lowering `audio.gain` to `arith` operations and FileCheck coverage. Early days: the broader goal is to bring DSP pipelines into compiler IR and reason about their memory costs.

**[dvf](https://github.com/kartheek0107/dvf)** · Go / C / QEMU  
Driver-validation infrastructure with custom device models, guest-side tests, and VM orchestration. The hardware-facing side of my systems work.

---

`C++` · `MLIR` · `OpenMP` · `Python` · `Linux`

Open to compiler / performance engineering internships.

[Email](mailto:kartheekbudime@gmail.com) · [LinkedIn](https://linkedin.com/in/kartheek-budime)
