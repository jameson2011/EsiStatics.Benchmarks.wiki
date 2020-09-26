``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-GSSDPW : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  InvocationCount=1  
UnrollFactor=1  

```
|  Method | SolarSystemName |     Mean |    Error |   StdDev |      Min |       Q1 |       Q3 |      Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|-------- |---------------- |---------:|---------:|---------:|---------:|---------:|---------:|---------:|-----:|------:|------:|------:|----------:|
| **GetStar** |         **Adirain** | **32.77 us** | **2.073 us** | **5.709 us** | **20.60 us** | **28.90 us** | **34.70 us** | **49.70 us** |    **1** |     **-** |     **-** |     **-** |   **1.63 KB** |
| **GetStar** |          **Avenod** | **30.94 us** | **1.262 us** | **3.497 us** | **21.10 us** | **28.80 us** | **32.45 us** | **40.70 us** |    **1** |     **-** |     **-** |     **-** |   **1.67 KB** |
| **GetStar** |           **Heild** | **31.58 us** | **1.529 us** | **4.055 us** | **23.60 us** | **28.80 us** | **33.70 us** | **45.20 us** |    **1** |     **-** |     **-** |     **-** |   **1.73 KB** |
| **GetStar** |            **Jita** | **31.05 us** | **1.166 us** | **3.093 us** | **22.35 us** | **28.75 us** | **32.35 us** | **39.75 us** |    **1** |     **-** |     **-** |     **-** |   **1.45 KB** |
| **GetStar** |           **Thera** | **32.16 us** | **1.608 us** | **4.482 us** | **23.75 us** | **28.75 us** | **34.45 us** | **45.85 us** |    **1** |     **-** |     **-** |     **-** |   **1.66 KB** |
