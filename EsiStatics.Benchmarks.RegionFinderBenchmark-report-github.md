``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-XHGWVY : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  

```
|      Method |      RegionName |     Mean |     Error |    StdDev |      Min |       Q1 |       Q3 |      Max | Rank |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------ |---------------- |---------:|----------:|----------:|---------:|---------:|---------:|---------:|-----:|-------:|------:|------:|----------:|
| **FindRegions** |           **catch** | **3.106 us** | **0.1201 us** | **0.3540 us** | **2.450 us** | **2.806 us** | **3.367 us** | **3.975 us** |    **3** |      **-** |     **-** |     **-** |   **1.21 KB** |
| **FindRegions** |           **delve** | **2.679 us** | **0.0583 us** | **0.1690 us** | **2.408 us** | **2.545 us** | **2.780 us** | **3.131 us** |    **1** | **0.0038** |     **-** |     **-** |   **1.21 KB** |
| **FindRegions** |          **domain** | **2.963 us** | **0.0585 us** | **0.1285 us** | **2.748 us** | **2.871 us** | **3.055 us** | **3.319 us** |    **2** | **0.0038** |     **-** |     **-** |   **1.28 KB** |
| **FindRegions** |         **essence** | **3.419 us** | **0.0676 us** | **0.1110 us** | **3.197 us** | **3.342 us** | **3.503 us** | **3.658 us** |    **4** | **0.0038** |     **-** |     **-** |   **1.25 KB** |
| **FindRegions** |      **metropolis** | **4.158 us** | **0.0868 us** | **0.2531 us** | **3.683 us** | **3.969 us** | **4.327 us** | **4.813 us** |    **5** |      **-** |     **-** |     **-** |   **1.41 KB** |
| **FindRegions** | **the bleak lands** | **5.324 us** | **0.1972 us** | **0.5814 us** | **4.296 us** | **4.840 us** | **5.651 us** | **6.865 us** |    **6** |      **-** |     **-** |     **-** |    **1.5 KB** |
