``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.2457 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2697 v3 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET Core SDK=2.2.203
  [Host]     : .NET Core 2.2.4 (CoreCLR 4.6.27521.02, CoreFX 4.6.27521.01), 64bit RyuJIT DEBUG
  Job-TCSZNQ : .NET Core 2.2.4 (CoreCLR 4.6.27521.02, CoreFX 4.6.27521.01), 64bit RyuJIT

Runtime=Core  Server=True  InvocationCount=1  
UnrollFactor=1  

```
|             Method | SolarSystemName |      Mean |      Error |    StdDev |       Min |        Q1 |        Q3 |       Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------------- |---------------- |----------:|-----------:|----------:|----------:|----------:|----------:|----------:|-----:|------:|------:|------:|----------:|
|    **FindSolarSystem** |          **0OYZ-G** |  **36.91 us** |  **0.7432 us** |  **1.647 us** |  **33.80 us** |  **35.60 us** |  **37.90 us** |  **41.70 us** |    **1** |     **-** |     **-** |     **-** |   **1.91 KB** |
| SearchSolarSystems |          0OYZ-G |  45.68 us |  0.9088 us |  1.836 us |  42.60 us |  44.20 us |  46.80 us |  50.70 us |    2 |     - |     - |     - |   4.93 KB |
|    **FindSolarSystem** |          **QX-LIJ** |  **35.10 us** |  **0.6498 us** |  **1.342 us** |  **32.30 us** |  **34.05 us** |  **35.85 us** |  **38.70 us** |    **1** |     **-** |     **-** |     **-** |    **1.8 KB** |
| SearchSolarSystems |          QX-LIJ |  71.88 us |  1.4289 us |  2.182 us |  68.40 us |  70.40 us |  72.80 us |  78.30 us |    4 |     - |     - |     - |  13.34 KB |
|    **FindSolarSystem** |         **adirain** |  **36.43 us** |  **0.7359 us** |  **1.568 us** |  **33.90 us** |  **35.30 us** |  **37.40 us** |  **40.50 us** |    **1** |     **-** |     **-** |     **-** |   **2.38 KB** |
| SearchSolarSystems |         adirain | 754.45 us | 14.3110 us | 17.036 us | 720.30 us | 749.65 us | 765.75 us | 788.10 us |    9 |     - |     - |     - | 181.26 KB |
|    **FindSolarSystem** |          **avenod** |  **36.64 us** |  **0.7314 us** |  **1.977 us** |  **32.70 us** |  **35.05 us** |  **38.25 us** |  **42.70 us** |    **1** |     **-** |     **-** |     **-** |   **2.38 KB** |
| SearchSolarSystems |          avenod |  87.81 us |  1.7552 us |  3.297 us |  83.30 us |  85.20 us |  90.25 us |  97.30 us |    6 |     - |     - |     - |  20.74 KB |
|    **FindSolarSystem** |         **deepari** |  **36.13 us** |  **0.7228 us** |  **1.571 us** |  **33.00 us** |  **34.80 us** |  **37.40 us** |  **38.90 us** |    **1** |     **-** |     **-** |     **-** |   **2.07 KB** |
| SearchSolarSystems |         deepari | 119.41 us |  2.3530 us |  3.375 us | 115.40 us | 116.85 us | 122.10 us | 130.30 us |    7 |     - |     - |     - |  31.02 KB |
|    **FindSolarSystem** |           **heild** |  **36.70 us** |  **0.7296 us** |  **1.523 us** |  **34.20 us** |  **35.40 us** |  **38.00 us** |  **39.80 us** |    **1** |     **-** |     **-** |     **-** |   **2.41 KB** |
| SearchSolarSystems |           heild | 206.66 us |  4.0731 us |  6.577 us | 197.90 us | 200.90 us | 211.20 us | 220.70 us |    8 |     - |     - |     - |  61.33 KB |
|    **FindSolarSystem** |            **jita** |  **36.30 us** |  **0.7219 us** |  **2.024 us** |  **32.50 us** |  **34.70 us** |  **37.70 us** |  **41.60 us** |    **1** |     **-** |     **-** |     **-** |   **2.09 KB** |
| SearchSolarSystems |            jita |  76.36 us |  1.4832 us |  2.675 us |  71.60 us |  74.20 us |  78.35 us |  82.70 us |    5 |     - |     - |     - |  16.36 KB |
|    **FindSolarSystem** |         **tsuguwa** |  **35.82 us** |  **0.7157 us** |  **1.571 us** |  **33.40 us** |  **34.60 us** |  **36.70 us** |  **39.50 us** |    **1** |     **-** |     **-** |     **-** |   **2.17 KB** |
| SearchSolarSystems |         tsuguwa |  60.76 us |  1.1986 us |  2.192 us |  57.35 us |  58.85 us |  62.15 us |  65.75 us |    3 |     - |     - |     - |  10.72 KB |
|    **FindSolarSystem** |          **zemalu** |  **35.94 us** |  **0.7198 us** |  **1.739 us** |  **33.50 us** |  **34.60 us** |  **37.15 us** |  **40.80 us** |    **1** |     **-** |     **-** |     **-** |   **2.11 KB** |
| SearchSolarSystems |          zemalu |  62.27 us |  1.6288 us |  2.060 us |  59.40 us |  61.00 us |  63.30 us |  69.00 us |    3 |     - |     - |     - |   11.3 KB |
