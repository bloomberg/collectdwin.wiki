## WriteHttp plugin
The WriteHttp plugin is a write plugin that publishes metrics to the configured HTTP server using POST requests in JSON format. Metrics can be published to more than one HTTP server by setting multiple nodes.

## Configuration
```xml
<WriteHttp>
  <Nodes>
    <Node Name="example-node-1" Url="http://mydevhost-1:9223/collectd" Timeout="10000" BatchSize="25" MaxIdleTime="600000">
      <Proxy Enable="false" Url="" />
    </Node>
    <Node Name="example-node-2" Url="http://mydevhost-2:9223/collectd" Timeout="10000" BatchSize="25" MaxIdleTime="600000">
      <Proxy Enable="true" Url="http://mydevproxy.abc.com:80" />
    </Node>
  </Nodes>
</WriteHttp>
```
### Properties
Name |Description
----|------------
Name |Name of the site that one is publishing to.
Url |URL to which the metrics are published
Timeout |The maximum time in milliseconds given for HTTP POST operations to complete. When this limit is reached, the POST operation will be aborted, and all the data in the current POST request will be lost. 
BatchSize | The name of the "virtual host" (or vhost) that specifies the namespace for entities (exchanges and queues) referred to by the protocol. Virtual hosts provide a way to segregate applications using the same message broker instance.
MaxIdleTime| The maximum idle time in milliseconds for the TCP connection. If the TCP connection is idle for longer than this configured value, TCP connection will be closed.
Proxy Enable| true to set HTTP proxy, false to not explicitly set HTTP proxy
Proxy Url | If Proxy is enabled via above configuration, this Url will be set as HTTP proxy.  This is only required if Proxy Enable is set to true.
