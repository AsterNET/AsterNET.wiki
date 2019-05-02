To enable logging in AsterNET, add the following to your app.config or web.config

```xml
<system.diagnostics> 
<trace autoflush="false" indentsize="4"> 
<listeners> 
<add name="EventLogListener" type="System.Diagnostics.XmlWriterTraceListener"
              initializeData="c:\asternet.svclog" />
</listeners> 
</trace> 
</system.diagnostics>
```` 