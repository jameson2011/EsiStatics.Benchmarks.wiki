``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-XHGWVY : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  

```
|             Method | ConstellationName |      Mean |     Error |    StdDev |      Min |       Q1 |        Q3 |       Max | Rank |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------------- |------------------ |----------:|----------:|----------:|---------:|---------:|----------:|----------:|-----:|-------:|------:|------:|----------:|
| **FindConstellations** |            **eugidi** |  **3.462 us** | **0.0975 us** | **0.2861 us** | **2.951 us** | **3.223 us** |  **3.646 us** |  **4.193 us** |    **2** | **0.0038** |     **-** |     **-** |    **1288 B** |
| **FindConstellations** |          **kimotoro** |  **3.708 us** | **0.0747 us** | **0.2190 us** | **3.251 us** | **3.549 us** |  **3.855 us** |  **4.254 us** |    **3** |      **-** |     **-** |     **-** |    **1352 B** |
| **FindConstellations** |             **pecca** | **10.238 us** | **0.2006 us** | **0.3002 us** | **9.732 us** | **9.955 us** | **10.518 us** | **10.823 us** |    **4** |      **-** |     **-** |     **-** |    **2880 B** |
| **FindConstellations** |           **unicorn** |  **3.378 us** | **0.0665 us** | **0.1054 us** | **3.181 us** | **3.297 us** |  **3.454 us** |  **3.637 us** |    **2** | **0.0038** |     **-** |     **-** |    **1312 B** |
| **FindConstellations** |           **zermont** |  **1.712 us** | **0.0396 us** | **0.1155 us** | **1.510 us** | **1.618 us** |  **1.779 us** |  **2.031 us** |    **1** | **0.0019** |     **-** |     **-** |     **728 B** |
