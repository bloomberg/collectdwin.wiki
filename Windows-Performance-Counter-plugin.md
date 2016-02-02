## Windows Performance Counter plugin 
Microsoft Windows provides a very good metric framework.  It provides access to it's metric values via the PerformanceCounter component under the System.Diagnostics namespace. This plugin use  the Windows PerformanceCounter component to collect the configured metrics. Collected metric values can be scaled up or down, for example if the Windows metric vlaue is in bytes, it can be converted to kilo-bytes by setting the scale down factor to 1024.

app.config comes with a few standard performance counters(eg: cpu, memory, swap, file I/O, disk), for a complete list of metric values, refer to the [Windows Performance Counters](https://technet.microsoft.com/en-us/library/cc783073(v=ws.10).aspx)

Collectd (Unix version) has some meta data (plugin name, plugin instance, type, type instance) for each metric. Each performance counter can be mapped to it's Collectd equivalent meta data via configuration. 

### Configuration
```xml
<WindowsPerformanceCounter>
   <ReloadConfiguration Enable="true" Interval="900" />
   <Counters>
      <Counter Category="Processor" Name="% Idle Time" Instance="_Total" CollectdPlugin="aggregation" CollectdPluginInstance="cpu-average" CollectdType="cpu" CollectdTypeInstance="idle" />
      <Counter Category="LogicalDisk" Name="% Free Space" Instance="*" CollectdPlugin="df" CollectdType="percent_bytes" CollectdTypeInstance="free" />
      <Counter Category="Network Interface" Name="Packets Received/Sec,Packets Sent/Sec" Instance="*" CollectdPlugin="interface" CollectdType="if_packets" CollectdTypeInstance="" />
   </Counters>
</WindowsPerformanceCounter>
```

### Properties
Name|Description
-------------|------------
RefreshInstancesConfiguration Enable | Set to true to refresh WindowsPerformanceCounter instances and thus re-evaluate any new counter instances that might have been added since startup or last configuration load. It works when Instance="*".
RefreshInstancesConfiguration Interval | Interval controls how often WindowsPerformanceCounter instances are reloaded. Interval is defined as number of seconds, the default is 900 seconds. This interval is used only if RefreshInstancesConfiguration is enabled.
Counter Category | The name of the performance counter category (performance object) with which this performance counter is associated.
Counter Name | Comma separated performance counter names
Counter Instance | Some performance counters have multiple instances, for example category "LogicalDisk" has an instance for every file system. Either an instance name can be provided or "*" for all instances
Counter Transformer | No need to use this attribute if the metric value is directly coming from WindowsPerformanceCounter. Use it when you want to do transformation of the values returned by WindowsPerformanceCounter. See [Available Transformers and its Parameters](Windows-Performance-Counter-plugin#available-transformers-and-its-parameters) for details.
Counter TransformerParameters | No need to use this attribute if Transformer is not defined or Transformer does not need parameters. See [Available Transformers and its Parameters](Windows-Performance-Counter-plugin#available-transformers-and-its-parameters) for details.
Counter CollectdPlugin | Collectd plugin name 
Counter CollectdPluginInstance | Collectd plugin instance name. For multi-instance performance counter, if above "Instance" field is "*", then this field will be copied over from actual "Instance" value
Counter CollectdType | Collectd type name, this field should be already defined in [types.db](../blob/master/src/CollectdWinService/TypesDB.cs)
Counter CollectdTypeInstance | Collectd type instance

### Available Transformers and its Parameters
Transformer|Description|Parameters
-------------|------------|------------
MegaBytesToBytes | Convert megabytes to bytes | N/A
PercentageToRemainingPercentage | Convert percentage to its opposite percentage (100 - percentage) | N/A
MemoryAvailableBytesToUsedPercentage | Convert available memory in bytes to used memory in percentage | N/A
Average | Average the metric in intervals in seconds | Average Intervals in seconds. e.g. "60, 300, 900"
CountInstances | Count the number of instances of the performance counter | N/A
CountProcessesAndThreads | Get the total number of processes and threads | N/A
