``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-XHGWVY : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  

```
|    Method | PlanetID |      Mean |     Error |    StdDev |      Min |        Q1 |        Q3 |      Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------- |--------- |----------:|----------:|----------:|---------:|----------:|----------:|---------:|-----:|------:|------:|------:|----------:|
| **GetPlanet** | **40316914** |  **9.592 us** | **0.2030 us** | **0.4583 us** | **8.845 us** |  **9.285 us** |  **9.837 us** | **10.66 us** |    **1** |     **-** |     **-** |     **-** |     **392 B** |
| **GetPlanet** | **40316928** |  **9.916 us** | **0.1977 us** | **0.3809 us** | **9.153 us** |  **9.703 us** | **10.127 us** | **10.75 us** |    **2** |     **-** |     **-** |     **-** |      **24 B** |
| **GetPlanet** | **40316961** | **10.233 us** | **0.2153 us** | **0.6279 us** | **8.964 us** |  **9.720 us** | **10.686 us** | **11.76 us** |    **3** |     **-** |     **-** |     **-** |     **280 B** |
| **GetPlanet** | **40316966** | **10.859 us** | **0.2162 us** | **0.4561 us** | **9.529 us** | **10.656 us** | **11.191 us** | **11.74 us** |    **4** |     **-** |     **-** |     **-** |     **280 B** |
