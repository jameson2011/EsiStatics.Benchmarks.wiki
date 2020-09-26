``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-GSSDPW : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  InvocationCount=1  
UnrollFactor=1  

```
|      Method | SolarSystemName |      Mean |     Error |    StdDev |    Median |       Min |        Q1 |        Q3 |       Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------ |---------------- |----------:|----------:|----------:|----------:|----------:|----------:|----------:|----------:|-----:|------:|------:|------:|----------:|
| **GetStations** |         **Adirain** |  **64.39 us** |  **2.683 us** |  **7.343 us** |  **62.00 us** |  **55.80 us** |  **60.20 us** |  **64.80 us** |  **91.00 us** |    **1** |     **-** |     **-** |     **-** |   **3.23 KB** |
| **GetStations** |          **Avenod** |  **91.78 us** |  **5.406 us** | **14.615 us** |  **86.80 us** |  **75.00 us** |  **82.05 us** |  **97.85 us** | **142.20 us** |    **2** |     **-** |     **-** |     **-** |   **5.66 KB** |
| **GetStations** |           **Heild** | **112.09 us** |  **7.501 us** | **20.784 us** | **103.20 us** |  **89.40 us** |  **98.95 us** | **118.80 us** | **180.20 us** |    **3** |     **-** |     **-** |     **-** |   **7.29 KB** |
| **GetStations** |            **Jita** | **177.16 us** | **10.607 us** | **29.567 us** | **165.10 us** | **137.00 us** | **157.00 us** | **190.50 us** | **268.60 us** |    **4** |     **-** |     **-** |     **-** |  **12.34 KB** |
| **GetStations** |           **Thera** |  **97.79 us** |  **8.583 us** | **23.784 us** |  **86.70 us** |  **74.60 us** |  **83.30 us** | **101.15 us** | **171.80 us** |    **2** |     **-** |     **-** |     **-** |   **4.98 KB** |
