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
|             Method | SolarSystemName |      Mean |     Error |     StdDev |       Min |        Q1 |        Q3 |         Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------------- |---------------- |----------:|----------:|-----------:|----------:|----------:|----------:|------------:|-----:|------:|------:|------:|----------:|
|    **FindSolarSystem** |          **0OYZ-G** |  **33.06 us** |  **2.212 us** |   **6.346 us** |  **21.52 us** |  **28.44 us** |  **36.47 us** |    **48.14 us** |    **1** |     **-** |     **-** |     **-** |   **1.91 KB** |
| SearchSolarSystems |          0OYZ-G |  40.28 us |  3.130 us |   8.930 us |  28.08 us |  32.82 us |  45.22 us |    67.10 us |    2 |     - |     - |     - |   4.93 KB |
|    **FindSolarSystem** |          **QX-LIJ** |  **30.03 us** |  **2.300 us** |   **6.524 us** |  **21.15 us** |  **24.43 us** |  **34.10 us** |    **48.87 us** |    **1** |     **-** |     **-** |     **-** |    **1.8 KB** |
| SearchSolarSystems |          QX-LIJ |  69.42 us |  5.833 us |  17.016 us |  46.31 us |  55.07 us |  80.59 us |   117.06 us |    5 |     - |     - |     - |  13.34 KB |
|    **FindSolarSystem** |         **adirain** |  **34.17 us** |  **2.836 us** |   **7.811 us** |  **22.61 us** |  **28.99 us** |  **38.47 us** |    **54.70 us** |    **1** |     **-** |     **-** |     **-** |   **2.38 KB** |
| SearchSolarSystems |         adirain | 675.23 us | 55.754 us | 157.254 us | 509.81 us | 536.43 us | 779.85 us | 1,211.80 us |   10 |     - |     - |     - | 181.26 KB |
|    **FindSolarSystem** |          **avenod** |  **31.42 us** |  **2.426 us** |   **6.802 us** |  **21.52 us** |  **25.89 us** |  **34.64 us** |    **52.88 us** |    **1** |     **-** |     **-** |     **-** |   **2.38 KB** |
| SearchSolarSystems |          avenod |  81.92 us |  6.531 us |  18.422 us |  56.52 us |  66.73 us |  91.17 us |   132.74 us |    7 |     - |     - |     - |  20.74 KB |
|    **FindSolarSystem** |         **deepari** |  **32.73 us** |  **2.272 us** |   **6.220 us** |  **22.97 us** |  **27.72 us** |  **36.47 us** |    **51.78 us** |    **1** |     **-** |     **-** |     **-** |   **2.07 KB** |
| SearchSolarSystems |         deepari | 126.70 us |  9.305 us |  26.547 us |  79.86 us | 110.13 us | 142.22 us |   192.91 us |    8 |     - |     - |     - |  31.02 KB |
|    **FindSolarSystem** |           **heild** |  **34.27 us** |  **2.759 us** |   **7.646 us** |  **21.88 us** |  **29.17 us** |  **38.29 us** |    **55.43 us** |    **1** |     **-** |     **-** |     **-** |   **2.41 KB** |
| SearchSolarSystems |           heild | 228.98 us | 18.696 us |  54.240 us | 150.61 us | 185.44 us | 262.93 us |   373.06 us |    9 |     - |     - |     - |  61.33 KB |
|    **FindSolarSystem** |            **jita** |  **33.73 us** |  **2.802 us** |   **7.948 us** |  **21.15 us** |  **28.08 us** |  **37.93 us** |    **55.79 us** |    **1** |     **-** |     **-** |     **-** |   **2.09 KB** |
| SearchSolarSystems |            jita |  74.34 us |  5.768 us |  16.456 us |  50.32 us |  60.90 us |  83.87 us |   124.35 us |    6 |     - |     - |     - |  16.36 KB |
|    **FindSolarSystem** |         **tsuguwa** |  **33.03 us** |  **2.939 us** |   **8.191 us** |  **21.88 us** |  **25.89 us** |  **36.83 us** |    **57.25 us** |    **1** |     **-** |     **-** |     **-** |   **2.17 KB** |
| SearchSolarSystems |         tsuguwa |  54.55 us |  3.828 us |  10.920 us |  41.21 us |  44.49 us |  62.36 us |    83.87 us |    3 |     - |     - |     - |  10.72 KB |
|    **FindSolarSystem** |          **zemalu** |  **31.97 us** |  **2.415 us** |   **6.773 us** |  **21.52 us** |  **26.99 us** |  **36.10 us** |    **50.32 us** |    **1** |     **-** |     **-** |     **-** |   **2.11 KB** |
| SearchSolarSystems |          zemalu |  60.89 us |  5.640 us |  15.816 us |  40.84 us |  47.77 us |  70.02 us |   114.51 us |    4 |     - |     - |     - |   11.3 KB |
