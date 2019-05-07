``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.17134.706 (1803/April2018Update/Redstone4)
Intel Core i7-7700HQ CPU 2.80GHz (Kaby Lake), 1 CPU, 8 logical and 4 physical cores
Frequency=2742194 Hz, Resolution=364.6715 ns, Timer=TSC
.NET Core SDK=2.2.105
  [Host]     : .NET Core 2.2.3 (CoreCLR 4.6.27414.05, CoreFX 4.6.27414.05), 64bit RyuJIT DEBUG  [AttachedDebugger]
  Job-JYNWLM : .NET Core 2.2.3 (CoreCLR 4.6.27414.05, CoreFX 4.6.27414.05), 64bit RyuJIT

Runtime=Core  Server=True  

```
|    Method | SolarSystemId |     Mean |     Error |    StdDev |      Min |       Q1 |       Q3 |      Max | Rank |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------- |-------------- |---------:|----------:|----------:|---------:|---------:|---------:|---------:|-----:|-------:|------:|------:|----------:|
| **GetSystem** |      **30000142** | **1.407 us** | **0.0279 us** | **0.0363 us** | **1.363 us** | **1.380 us** | **1.434 us** | **1.487 us** |    **1** | **0.0191** |     **-** |     **-** |   **1.14 KB** |
| **GetSystem** |      **30002089** | **1.674 us** | **0.0248 us** | **0.0207 us** | **1.632 us** | **1.662 us** | **1.685 us** | **1.708 us** |    **4** | **0.0210** |     **-** |     **-** |   **1.37 KB** |
| **GetSystem** |      **30002390** | **1.532 us** | **0.0303 us** | **0.0562 us** | **1.462 us** | **1.489 us** | **1.567 us** | **1.675 us** |    **3** | **0.0267** |     **-** |     **-** |   **1.43 KB** |
| **GetSystem** |      **30005003** | **1.477 us** | **0.0224 us** | **0.0198 us** | **1.450 us** | **1.457 us** | **1.490 us** | **1.512 us** |    **2** | **0.0248** |     **-** |     **-** |   **1.33 KB** |
| **GetSystem** |      **31000005** | **1.765 us** | **0.0347 us** | **0.0325 us** | **1.692 us** | **1.750 us** | **1.787 us** | **1.832 us** |    **5** | **0.0210** |     **-** |     **-** |   **1.35 KB** |
