``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.17134.706 (1803/April2018Update/Redstone4)
Intel Core i7-7700HQ CPU 2.80GHz (Kaby Lake), 1 CPU, 8 logical and 4 physical cores
Frequency=2742194 Hz, Resolution=364.6715 ns, Timer=TSC
.NET Core SDK=2.2.105
  [Host]     : .NET Core 2.2.3 (CoreCLR 4.6.27414.05, CoreFX 4.6.27414.05), 64bit RyuJIT DEBUG  [AttachedDebugger]
  Job-JYNWLM : .NET Core 2.2.3 (CoreCLR 4.6.27414.05, CoreFX 4.6.27414.05), 64bit RyuJIT

Runtime=Core  Server=True  

```
|      Method |     Mean |     Error |   StdDev |      Min |       Q1 |       Q3 |      Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------ |---------:|----------:|---------:|---------:|---------:|---------:|---------:|-----:|------:|------:|------:|----------:|
| ScanSystems | 21.79 ms | 0.5878 ms | 1.724 ms | 18.71 ms | 20.39 ms | 23.05 ms | 26.39 ms |    1 |     - |     - |     - |  10.24 MB |
