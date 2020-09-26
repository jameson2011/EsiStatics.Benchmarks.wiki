``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.3930 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2673 v4 2.30GHz, 1 CPU, 4 logical and 2 physical cores
.NET Core SDK=3.1.402
  [Host]     : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT DEBUG
  Job-GSSDPW : .NET Core 2.1.22 (CoreCLR 4.6.29220.03, CoreFX 4.6.29220.01), 64bit RyuJIT

Runtime=Core  Server=True  InvocationCount=1  
UnrollFactor=1  

```
|        Method | SolarSystemName |       Mean |    Error |    StdDev |     Median |        Min |         Q1 |         Q3 |        Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|-------------- |---------------- |-----------:|---------:|----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----:|------:|------:|------:|----------:|
| **GetCelestials** |         **Adirain** | **1,254.2 us** | **81.82 us** | **221.22 us** | **1,169.2 us** |   **982.3 us** | **1,101.8 us** | **1,338.3 us** | **1,903.2 us** |    **3** |     **-** |     **-** |     **-** |  **20.08 KB** |
| **GetCelestials** |          **Avenod** | **1,313.8 us** | **47.99 us** | **136.92 us** | **1,290.7 us** | **1,058.2 us** | **1,210.4 us** | **1,385.0 us** | **1,715.5 us** |    **4** |     **-** |     **-** |     **-** |  **26.99 KB** |
| **GetCelestials** |           **Heild** | **1,236.6 us** | **51.22 us** | **144.47 us** | **1,197.0 us** | **1,030.1 us** | **1,117.5 us** | **1,312.5 us** | **1,625.9 us** |    **3** |     **-** |     **-** |     **-** |  **28.12 KB** |
| **GetCelestials** |            **Jita** |   **697.6 us** | **32.16 us** |  **92.78 us** |   **674.0 us** |   **559.2 us** |   **629.5 us** |   **750.1 us** |   **937.1 us** |    **2** |     **-** |     **-** |     **-** |  **25.27 KB** |
| **GetCelestials** |           **Thera** |   **373.5 us** | **18.20 us** |  **52.80 us** |   **360.4 us** |   **298.5 us** |   **331.8 us** |   **409.0 us** |   **524.7 us** |    **1** |     **-** |     **-** |     **-** |  **13.38 KB** |
