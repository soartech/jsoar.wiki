# Introduction

Legilimens is a web-based debugging interface for JSoar agents. Once it is enabled in an application, it will start a lightweight web server through which you can monitor and debug your agents. From the web interface you can

- View the agent trace
- Execute commands
- View and edit production
- Inspect working memory
- etc.

# Requirements

To use Legilimens, **jsoar-legilimens.jar** must be on your class path. Additionally, Legilimens is only compatible with `ThreadedAgent`-based systems. The raw `Agent` class does not provide the concurrency guarantees required to build an effective general debugging interface.

# Enabling Legilimens

To enable Legilimens you need only call the method `org.jsoar.legilimens.LegilimensServer.start()`. Once called, Legilimens will automatically detect new agents and hook into them as needed.

Alternatively, if the auto-start system property (see below) is enabled, Legilimens will be started when the first `ThreadedAgent` is constructed.

# Configuration

Legilimens is mostly configured through system properties:

<table>
  <tr><td>**Property**</td><td>**Default**</td><td>**Description**</td></tr>
  <tr><td>jsoar.legilimens.autoStart</td><td>false</td><td>If `true`, then Legilimens will be started automatically when the first `ThreadedAgent` instance is created. If Legilimens is not on the classpath, a warning is printed and this property is ignored.</td></tr>
  <tr><td>jsoar.legilimens.root</td><td>"/jsoar"</td><td>The "application root" of the web-app. For example, the default value makes the web-app accessible at "http://localhost:12122/jsoar"</td></tr>
  <tr><td>jsoar.legilimens.port</td><td>12122</td><td>The default port that the web server listens on.</td></tr>
  <tr><td>jsoar.legilimens.trace.size</td><td>256000</td><td>The default size, in characters, of the in-memory trace buffer. The full trace is stored on disk, but the most recent agent output is stored in memory to improve performance.</td></tr>
  <tr><td>jsoar.legilimens.trace.deleteOnExit</td><td>true</td><td>If true, the on-disk version of the trace will be deleted when the JVM exits.</td></tr>
</table>