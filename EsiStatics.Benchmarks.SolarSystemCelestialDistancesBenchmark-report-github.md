``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-GSSDPW : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  InvocationCount=1  
UnrollFactor=1  

```
|               Method | SolarSystemName |       Mean |    Error |    StdDev |     Median |        Min |         Q1 |         Q3 |        Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|--------------------- |---------------- |-----------:|---------:|----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----:|------:|------:|------:|----------:|
| **GetCelestialDistance** |         **Adirain** | **1,328.6 us** | **68.10 us** | **196.50 us** | **1,303.6 us** | **1,026.2 us** | **1,177.4 us** | **1,455.7 us** | **1,787.5 us** |    **3** |     **-** |     **-** |     **-** |  **57.97 KB** |
| **GetCelestialDistance** |          **Avenod** | **1,372.0 us** | **56.65 us** | **159.79 us** | **1,322.8 us** | **1,141.5 us** | **1,262.3 us** | **1,465.3 us** | **1,853.9 us** |    **3** |     **-** |     **-** |     **-** |  **80.47 KB** |
| **GetCelestialDistance** |           **Heild** | **1,382.5 us** | **77.60 us** | **216.31 us** | **1,311.2 us** | **1,114.9 us** | **1,238.2 us** | **1,491.2 us** | **1,959.4 us** |    **3** |     **-** |     **-** |     **-** |  **80.04 KB** |
| **GetCelestialDistance** |            **Jita** |   **763.8 us** | **38.87 us** | **112.77 us** |   **727.6 us** |   **593.1 us** |   **670.9 us** |   **854.0 us** | **1,065.3 us** |    **2** |     **-** |     **-** |     **-** |  **59.55 KB** |
| **GetCelestialDistance** |           **Thera** |   **437.4 us** | **30.34 us** |  **88.51 us** |   **400.8 us** |   **331.1 us** |   **371.1 us** |   **506.4 us** |   **682.9 us** |    **1** |     **-** |     **-** |     **-** |  **24.27 KB** |
