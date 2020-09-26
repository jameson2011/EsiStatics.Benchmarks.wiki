``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-GSSDPW : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  InvocationCount=1  
UnrollFactor=1  

```
|       Method | SolarSystemName |     Mean |     Error |   StdDev |      Min |       Q1 |       Q3 |      Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------- |---------------- |---------:|----------:|---------:|---------:|---------:|---------:|---------:|-----:|------:|------:|------:|----------:|
| **GetStargates** |         **Adirain** | **37.00 us** | **1.3782 us** | **3.726 us** | **26.90 us** | **34.65 us** | **39.10 us** | **48.20 us** |    **2** |     **-** |     **-** |     **-** |   **2.34 KB** |
| **GetStargates** |          **Avenod** | **38.57 us** | **1.3124 us** | **3.637 us** | **28.10 us** | **35.95 us** | **40.90 us** | **49.20 us** |    **2** |     **-** |     **-** |     **-** |   **2.38 KB** |
| **GetStargates** |           **Heild** | **37.48 us** | **1.2565 us** | **3.564 us** | **27.40 us** | **35.05 us** | **39.55 us** | **44.80 us** |    **2** |     **-** |     **-** |     **-** |   **2.44 KB** |
| **GetStargates** |            **Jita** | **43.25 us** | **1.1470 us** | **3.140 us** | **36.60 us** | **41.30 us** | **44.90 us** | **52.30 us** |    **3** |     **-** |     **-** |     **-** |   **2.99 KB** |
| **GetStargates** |           **Thera** | **30.36 us** | **0.9543 us** | **2.644 us** | **24.80 us** | **28.75 us** | **32.25 us** | **36.80 us** |    **1** |     **-** |     **-** |     **-** |    **1.7 KB** |
