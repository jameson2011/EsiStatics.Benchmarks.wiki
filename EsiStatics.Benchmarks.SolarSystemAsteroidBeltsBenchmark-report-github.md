``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-GSSDPW : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  InvocationCount=1  
UnrollFactor=1  

```
|           Method | SolarSystemName |     Mean |    Error |    StdDev |   Median |      Min |       Q1 |       Q3 |      Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|----------------- |---------------- |---------:|---------:|----------:|---------:|---------:|---------:|---------:|---------:|-----:|------:|------:|------:|----------:|
| **GetAsteroidBelts** |         **Adirain** | **431.1 us** | **26.88 us** |  **76.26 us** | **408.1 us** | **337.2 us** | **368.2 us** | **473.5 us** | **693.2 us** |    **4** |     **-** |     **-** |     **-** |  **10.38 KB** |
| **GetAsteroidBelts** |          **Avenod** | **348.6 us** | **24.68 us** |  **70.42 us** | **324.0 us** | **266.4 us** | **290.7 us** | **403.1 us** | **554.5 us** |    **2** |     **-** |     **-** |     **-** |  **10.97 KB** |
| **GetAsteroidBelts** |           **Heild** | **416.1 us** | **34.14 us** |  **93.46 us** | **380.5 us** | **321.7 us** | **354.8 us** | **441.6 us** | **747.5 us** |    **3** |     **-** |     **-** |     **-** |  **12.84 KB** |
| **GetAsteroidBelts** |            **Jita** | **230.6 us** | **18.42 us** |  **51.66 us** | **207.9 us** | **178.2 us** | **192.1 us** | **255.3 us** | **402.7 us** |    **1** |     **-** |     **-** |     **-** |   **6.95 KB** |
| **GetAsteroidBelts** |           **Thera** | **509.3 us** | **38.58 us** | **105.61 us** | **474.9 us** | **384.6 us** | **431.2 us** | **566.1 us** | **859.7 us** |    **5** |     **-** |     **-** |     **-** |  **10.09 KB** |
