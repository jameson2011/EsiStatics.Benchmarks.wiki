``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-GSSDPW : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  InvocationCount=1  
UnrollFactor=1  

```
|     Method | SolarSystemName |     Mean |     Error |    StdDev |   Median |      Min |       Q1 |       Q3 |      Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|----------- |---------------- |---------:|----------:|----------:|---------:|---------:|---------:|---------:|---------:|-----:|------:|------:|------:|----------:|
| **GetPlanets** |         **Adirain** | **221.5 us** | **14.979 us** | **42.978 us** | **208.2 us** | **173.6 us** | **187.8 us** | **242.8 us** | **357.3 us** |    **4** |     **-** |     **-** |     **-** |   **4.66 KB** |
| **GetPlanets** |          **Avenod** | **164.6 us** |  **9.228 us** | **24.948 us** | **156.0 us** | **139.6 us** | **147.5 us** | **172.1 us** | **242.5 us** |    **2** |     **-** |     **-** |     **-** |   **4.66 KB** |
| **GetPlanets** |           **Heild** | **173.5 us** |  **7.264 us** | **20.008 us** | **165.8 us** | **148.7 us** | **159.4 us** | **184.2 us** | **245.0 us** |    **3** |     **-** |     **-** |     **-** |   **4.96 KB** |
| **GetPlanets** |            **Jita** | **124.0 us** |  **2.890 us** |  **7.714 us** | **122.1 us** | **112.1 us** | **118.7 us** | **128.3 us** | **150.4 us** |    **1** |     **-** |     **-** |     **-** |   **3.84 KB** |
| **GetPlanets** |           **Thera** | **300.9 us** | **17.982 us** | **50.423 us** | **280.2 us** | **242.8 us** | **266.6 us** | **323.7 us** | **457.7 us** |    **5** |     **-** |     **-** |     **-** |   **5.34 KB** |
