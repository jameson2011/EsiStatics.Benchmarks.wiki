``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-XHGWVY : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  

```
|  Method |   MoonId |     Mean |     Error |    StdDev |      Min |       Q1 |       Q3 |      Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|-------- |--------- |---------:|----------:|----------:|---------:|---------:|---------:|---------:|-----:|------:|------:|------:|----------:|
| **GetMoon** | **40316915** | **13.25 us** | **0.3237 us** | **0.9442 us** | **11.21 us** | **12.54 us** | **13.82 us** | **15.42 us** |    **2** |     **-** |     **-** |     **-** |     **200 B** |
| **GetMoon** | **40316926** | **14.76 us** | **0.6428 us** | **1.8852 us** | **11.77 us** | **13.18 us** | **15.78 us** | **19.32 us** |    **3** |     **-** |     **-** |     **-** |     **200 B** |
| **GetMoon** | **40316964** | **12.60 us** | **0.3328 us** | **0.9811 us** | **11.11 us** | **11.76 us** | **13.27 us** | **15.22 us** |    **1** |     **-** |     **-** |     **-** |     **200 B** |
| **GetMoon** | **40316965** | **12.49 us** | **0.2857 us** | **0.8334 us** | **10.82 us** | **11.89 us** | **13.00 us** | **14.62 us** |    **1** |     **-** |     **-** |     **-** |     **200 B** |
