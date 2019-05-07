``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.17134.706 (1803/April2018Update/Redstone4)
Intel Core i7-7700HQ CPU 2.80GHz (Kaby Lake), 1 CPU, 8 logical and 4 physical cores
Frequency=2742194 Hz, Resolution=364.6715 ns, Timer=TSC
.NET Core SDK=2.2.105
  [Host]     : .NET Core 2.2.3 (CoreCLR 4.6.27414.05, CoreFX 4.6.27414.05), 64bit RyuJIT DEBUG  [AttachedDebugger]
  Job-GYQSZG : .NET Core 2.2.3 (CoreCLR 4.6.27414.05, CoreFX 4.6.27414.05), 64bit RyuJIT

Runtime=Core  Server=True  InvocationCount=1  
UnrollFactor=1  

```
|               Method | SolarSystemName |     Mean |    Error |    StdDev |       Min |       Q1 |       Q3 |        Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|--------------------- |---------------- |---------:|---------:|----------:|----------:|---------:|---------:|-----------:|-----:|------:|------:|------:|----------:|
| **GetCelestialDistance** |         **Adirain** | **758.7 us** | **48.19 us** | **139.82 us** | **541.90 us** | **640.7 us** | **865.7 us** | **1,139.6 us** |    **3** |     **-** |     **-** |     **-** |  **53.26 KB** |
| **GetCelestialDistance** |          **Avenod** | **838.8 us** | **39.54 us** | **115.34 us** | **586.39 us** | **770.2 us** | **907.3 us** | **1,112.2 us** |    **4** |     **-** |     **-** |     **-** |  **74.03 KB** |
| **GetCelestialDistance** |           **Heild** | **856.6 us** | **65.35 us** | **187.51 us** | **536.80 us** | **714.4 us** | **975.9 us** | **1,373.0 us** |    **4** |     **-** |     **-** |     **-** |  **72.48 KB** |
| **GetCelestialDistance** |            **Jita** | **360.4 us** | **25.21 us** |  **72.33 us** | **229.01 us** | **305.6 us** | **403.3 us** |   **541.2 us** |    **2** |     **-** |     **-** |     **-** |  **50.38 KB** |
| **GetCelestialDistance** |           **Thera** | **130.8 us** | **10.80 us** |  **29.76 us** |  **82.05 us** | **106.5 us** | **149.3 us** |   **230.8 us** |    **1** |     **-** |     **-** |     **-** |  **18.77 KB** |
