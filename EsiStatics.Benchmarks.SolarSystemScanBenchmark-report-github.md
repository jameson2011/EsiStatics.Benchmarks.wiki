``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-XHGWVY : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  

```
|      Method |     Mean |    Error |   StdDev |      Min |       Q1 |       Q3 |      Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------ |---------:|---------:|---------:|---------:|---------:|---------:|---------:|-----:|------:|------:|------:|----------:|
| ScanSystems | 37.01 ms | 1.716 ms | 5.007 ms | 28.86 ms | 33.03 ms | 40.20 ms | 49.69 ms |    1 |     - |     - |     - |   10.3 MB |
