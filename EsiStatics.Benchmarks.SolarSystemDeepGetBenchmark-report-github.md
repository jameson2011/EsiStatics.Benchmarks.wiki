``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.17134.706 (1803/April2018Update/Redstone4)
Intel Core i7-7700HQ CPU 2.80GHz (Kaby Lake), 1 CPU, 8 logical and 4 physical cores
Frequency=2742194 Hz, Resolution=364.6715 ns, Timer=TSC
.NET Core SDK=2.2.105
  [Host]     : .NET Core 2.2.3 (CoreCLR 4.6.27414.05, CoreFX 4.6.27414.05), 64bit RyuJIT DEBUG  [AttachedDebugger]
  Job-GYQSZG : .NET Core 2.2.3 (CoreCLR 4.6.27414.05, CoreFX 4.6.27414.05), 64bit RyuJIT

Runtime=Core  Server=True  InvocationCount=1  
UnrollFactor=1  

```
|        Method | SolarSystemName |     Mean |    Error |    StdDev |       Min |        Q1 |       Q3 |        Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|-------------- |---------------- |---------:|---------:|----------:|----------:|----------:|---------:|-----------:|-----:|------:|------:|------:|----------:|
| **GetCelestials** |         **Adirain** | **727.0 us** | **43.19 us** | **124.61 us** | **494.49 us** | **634.16 us** | **801.4 us** |   **999.6 us** |    **4** |     **-** |     **-** |     **-** |  **17.49 KB** |
| **GetCelestials** |          **Avenod** | **765.2 us** | **43.95 us** | **125.39 us** | **526.22 us** | **682.67 us** | **845.3 us** | **1,090.0 us** |    **4** |     **-** |     **-** |     **-** |  **23.62 KB** |
| **GetCelestials** |           **Heild** | **666.0 us** | **34.88 us** |  **99.52 us** | **478.63 us** | **593.87 us** | **729.9 us** |   **926.4 us** |    **3** |     **-** |     **-** |     **-** |  **23.52 KB** |
| **GetCelestials** |            **Jita** | **297.8 us** | **15.76 us** |  **44.72 us** | **200.93 us** | **272.04 us** | **325.1 us** |   **407.7 us** |    **2** |     **-** |     **-** |     **-** |  **18.08 KB** |
| **GetCelestials** |           **Thera** | **100.9 us** | **10.32 us** |  **27.89 us** |  **61.63 us** |  **80.23 us** | **110.9 us** |   **194.0 us** |    **1** |     **-** |     **-** |     **-** |   **8.47 KB** |
