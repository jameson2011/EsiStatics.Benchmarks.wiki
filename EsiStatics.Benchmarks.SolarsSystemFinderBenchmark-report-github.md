``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-XHGWVY : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  

```
|             Method | SolarSystemName |       Mean |      Error |     StdDev |     Median |        Min |         Q1 |         Q3 |        Max | Rank |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------------- |---------------- |-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----:|-------:|------:|------:|----------:|
|    **FindSolarSystem** |          **0OYZ-G** |   **6.146 us** |  **0.1621 us** |  **0.4779 us** |   **5.957 us** |   **5.401 us** |   **5.801 us** |   **6.455 us** |   **7.330 us** |    **2** | **0.0076** |     **-** |     **-** |    **1.9 KB** |
| SearchSolarSystems |          0OYZ-G |  16.621 us |  0.3304 us |  0.8647 us |  16.363 us |  15.160 us |  15.882 us |  17.225 us |  18.536 us |    5 |      - |     - |     - |   4.92 KB |
|    **FindSolarSystem** |          **QX-LIJ** |   **5.704 us** |  **0.1134 us** |  **0.1514 us** |   **5.709 us** |   **5.341 us** |   **5.623 us** |   **5.810 us** |   **5.993 us** |    **1** |      **-** |     **-** |     **-** |   **1.79 KB** |
| SearchSolarSystems |          QX-LIJ |  43.502 us |  0.8318 us |  0.9579 us |  43.806 us |  41.696 us |  42.935 us |  43.988 us |  45.280 us |    7 |      - |     - |     - |  13.36 KB |
|    **FindSolarSystem** |         **adirain** |   **6.624 us** |  **0.1838 us** |  **0.5419 us** |   **6.491 us** |   **5.764 us** |   **6.170 us** |   **7.076 us** |   **7.907 us** |    **3** | **0.0076** |     **-** |     **-** |   **2.36 KB** |
| SearchSolarSystems |         adirain | 888.960 us | 17.2572 us | 24.7498 us | 888.425 us | 844.176 us | 870.710 us | 906.536 us | 940.893 us |   12 |      - |     - |     - | 182.91 KB |
|    **FindSolarSystem** |          **avenod** |   **6.161 us** |  **0.1222 us** |  **0.2732 us** |   **6.120 us** |   **5.699 us** |   **5.927 us** |   **6.378 us** |   **6.979 us** |    **2** | **0.0076** |     **-** |     **-** |   **2.37 KB** |
| SearchSolarSystems |          avenod |  61.801 us |  1.2544 us |  3.3483 us |  61.218 us |  56.651 us |  59.382 us |  63.754 us |  72.581 us |    9 |      - |     - |     - |  20.79 KB |
|    **FindSolarSystem** |         **deepari** |   **6.059 us** |  **0.1207 us** |  **0.3180 us** |   **6.027 us** |   **5.559 us** |   **5.827 us** |   **6.288 us** |   **6.825 us** |    **2** | **0.0076** |     **-** |     **-** |   **2.05 KB** |
| SearchSolarSystems |         deepari | 130.706 us |  5.9673 us | 17.5947 us | 133.379 us | 101.002 us | 111.457 us | 144.241 us | 167.166 us |   10 | 0.1221 |     - |     - |  31.09 KB |
|    **FindSolarSystem** |           **heild** |   **5.929 us** |  **0.1259 us** |  **0.3674 us** |   **5.851 us** |   **5.316 us** |   **5.637 us** |   **6.227 us** |   **6.855 us** |    **2** |      **-** |     **-** |     **-** |    **2.4 KB** |
| SearchSolarSystems |           heild | 218.925 us |  4.2562 us |  5.8259 us | 218.422 us | 206.403 us | 214.275 us | 224.586 us | 230.064 us |   11 | 0.2441 |     - |     - |  61.49 KB |
|    **FindSolarSystem** |            **jita** |   **5.603 us** |  **0.1103 us** |  **0.1651 us** |   **5.603 us** |   **5.276 us** |   **5.493 us** |   **5.706 us** |   **5.938 us** |    **1** | **0.0076** |     **-** |     **-** |   **2.07 KB** |
| SearchSolarSystems |            jita |  52.226 us |  1.1820 us |  3.4667 us |  51.438 us |  46.524 us |  49.503 us |  55.266 us |  60.267 us |    8 | 0.0610 |     - |     - |  16.39 KB |
|    **FindSolarSystem** |         **tsuguwa** |   **7.049 us** |  **0.2497 us** |  **0.7204 us** |   **7.081 us** |   **5.642 us** |   **6.535 us** |   **7.544 us** |   **8.964 us** |    **4** | **0.0076** |     **-** |     **-** |   **2.16 KB** |
| SearchSolarSystems |         tsuguwa |  36.943 us |  0.8708 us |  2.5264 us |  36.603 us |  31.757 us |  35.145 us |  38.571 us |  43.511 us |    6 |      - |     - |     - |  10.73 KB |
|    **FindSolarSystem** |          **zemalu** |   **6.730 us** |  **0.2663 us** |  **0.7851 us** |   **6.543 us** |   **5.419 us** |   **6.086 us** |   **7.342 us** |   **8.473 us** |    **3** |      **-** |     **-** |     **-** |   **2.09 KB** |
| SearchSolarSystems |          zemalu |  36.983 us |  0.9936 us |  2.8827 us |  36.354 us |  33.306 us |  34.716 us |  38.070 us |  45.041 us |    6 |      - |     - |     - |  11.32 KB |
