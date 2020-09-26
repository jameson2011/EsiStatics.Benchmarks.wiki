``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-XHGWVY : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  

```
|          Method |   BeltId |     Mean |     Error |    StdDev |      Min |       Q1 |       Q3 |      Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------------- |--------- |---------:|----------:|----------:|---------:|---------:|---------:|---------:|-----:|------:|------:|------:|----------:|
| **GetAsteroidBelt** | **40316916** | **3.577 us** | **0.1092 us** | **0.3185 us** | **2.846 us** | **3.346 us** | **3.781 us** | **4.324 us** |    **2** |     **-** |     **-** |     **-** |     **200 B** |
| **GetAsteroidBelt** | **40316920** | **3.284 us** | **0.0816 us** | **0.2356 us** | **2.831 us** | **3.100 us** | **3.422 us** | **3.846 us** |    **1** |     **-** |     **-** |     **-** |     **200 B** |
| **GetAsteroidBelt** | **40316962** | **3.465 us** | **0.0812 us** | **0.2382 us** | **2.907 us** | **3.277 us** | **3.630 us** | **4.018 us** |    **2** |     **-** |     **-** |     **-** |     **200 B** |
| **GetAsteroidBelt** | **40316963** | **3.373 us** | **0.1116 us** | **0.3273 us** | **2.761 us** | **3.127 us** | **3.599 us** | **4.285 us** |    **1** |     **-** |     **-** |     **-** |     **200 B** |
