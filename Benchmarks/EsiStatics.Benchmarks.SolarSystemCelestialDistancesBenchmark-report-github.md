``` ini

BenchmarkDotNet=v0.11.5, OS=Windows 10.0.14393.2457 (1607/AnniversaryUpdate/Redstone1), VM=Hyper-V
Intel Xeon CPU E5-2697 v3 2.60GHz, 1 CPU, 2 logical and 2 physical cores
.NET Core SDK=2.2.203
  [Host]     : .NET Core 2.2.4 (CoreCLR 4.6.27521.02, CoreFX 4.6.27521.01), 64bit RyuJIT DEBUG
  Job-HVVFYQ : .NET Core 2.2.4 (CoreCLR 4.6.27521.02, CoreFX 4.6.27521.01), 64bit RyuJIT

Runtime=Core  Server=True  

```
|               Method | SolarSystemId |      Mean |     Error |    StdDev |       Min |        Q1 |        Q3 |       Max | Rank | Gen 0 | Gen 1 | Gen 2 | Allocated |
|--------------------- |-------------- |----------:|----------:|----------:|----------:|----------:|----------:|----------:|-----:|------:|------:|------:|----------:|
| **GetCelestialDistance** |      **30000142** | **332.84 us** |  **6.512 us** | **11.575 us** | **306.70 us** | **333.00 us** | **340.65 us** | **349.90 us** |    **2** |     **-** |     **-** |     **-** |  **51.52 KB** |
| **GetCelestialDistance** |      **30002089** | **766.06 us** | **20.808 us** | **61.026 us** | **680.50 us** | **711.00 us** | **812.00 us** | **957.30 us** |    **5** |     **-** |     **-** |     **-** |   **75.4 KB** |
| **GetCelestialDistance** |      **30002390** | **672.53 us** | **15.020 us** | **42.609 us** | **602.40 us** | **635.95 us** | **701.90 us** | **803.70 us** |    **4** |     **-** |     **-** |     **-** |  **73.91 KB** |
| **GetCelestialDistance** |      **30005003** | **624.68 us** | **14.974 us** | **22.412 us** | **598.30 us** | **608.40 us** | **636.80 us** | **697.50 us** |    **3** |     **-** |     **-** |     **-** |  **54.59 KB** |
| **GetCelestialDistance** |      **31000005** |  **87.12 us** |  **1.721 us** |  **4.442 us** |  **81.20 us** |  **83.10 us** |  **89.00 us** |  **99.70 us** |    **1** |     **-** |     **-** |     **-** |  **20.12 KB** |
