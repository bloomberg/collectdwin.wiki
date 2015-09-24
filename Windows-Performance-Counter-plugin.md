## Windows Performance Counter plugin 
Microsoft Windows provides a very good metric framework.  It provides access to it's metric values via the PerformanceCounter component under the System.Diagnostics namespace. This plugin use  the Windows PerformanceCounter component to collect the configured metrics. Collected metric values can be scaled up or down, for example if the Windows metric vlaue is in bytes, it can be converted to kilo-bytes by setting the scale down factor to 1024.

app.config comes with a few standard performance counters(eg: cpu, memory, swap, file I/O, disk), for a complete list of metric values, refer to the [Windows Performance Counters](https://technet.microsoft.com/en-us/library/cc783073(v=ws.10).aspx)

Collectd (Unix version) has some meta data (plugin name, plugin instance, type, type instance) for each metric. Each performance counter can be mapped to it's Collectd equivalent meta data via configuration. 

### Configuration
```xml
<WindowsPerformanceCounter>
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
Category | The name of the performance counter category (performance object) with which this performance counter is associated.
Name | Comma separated performance counter names
Instance | Some performance counters have multiple instances, for example category "LogicalDisk" has an instance for every file system. Either an instance name can be provided or "*" for all instances
CollectdPlugin | Collectd plugin name 
CollectdPluginInstance | Collectd plugin instance name. For multi-instance performance counter, if above "Instance" field is "*", then this field will be copied over from actual "Instance" value
CollectdType | Collectd type name, this field should be already defined in [types.db](../blob/master/src/CollectdWinService/TypesDB.cs)
CollectdTypeInstance | Collectd type instance