``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.2457 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2697 v3 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET Core SDK=2.2.203
  [Host]     : .NET Core 2.2.4 (CoreCLR 4.6.27521.02, CoreFX 4.6.27521.01), 64bit RyuJIT DEBUG
  Job-HVVFYQ : .NET Core 2.2.4 (CoreCLR 4.6.27521.02, CoreFX 4.6.27521.01), 64bit RyuJIT

Runtime=Core  Server=True  

```
|      Method |     Mean |     Error |   StdDev |      Min |       Q1 |       Q3 |      Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------ |---------:|----------:|---------:|---------:|---------:|---------:|---------:|-----:|------:|------:|------:|----------:|
| ScanSystems | 22.24 ms | 0.4429 ms | 1.053 ms | 20.41 ms | 21.17 ms | 22.91 ms | 24.50 ms |    1 |     - |     - |     - |  10.24 MB |
