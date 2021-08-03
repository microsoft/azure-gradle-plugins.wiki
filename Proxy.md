## Proxy
All the Azure Maven/Gradle plugins now supports http proxy, if your network requires proxy, you may need to enable it by: 

1. [System Proxy](#system-proxy)
1. [Java Command Line Arguments](#java-command-line-arguments)
1. [Maven Configuration](#maven-configuration)

### System Proxy
The most convenient way to configure proxy is to configure system proxy, if you are using Window 10, you can configure system proxy by:
1. Press `#` to show startup menu, type `settings` and click on the system settings button.
2. In System Settings page, search `proxy` and click the 'Proxy settings' button.
3. Input the proper host name and port and click the `save` button.
4. Execute the maven goal directly(no need to to add `-Djava.net.useSystemProxies=true`) or execute gradle tasks by adding command-line argument:`-Djava.net.useSystemProxies=true --no-daemon`.

![image](https://user-images.githubusercontent.com/17075863/105955340-14d65200-60b1-11eb-829d-dd214f744ad1.png)

> Note: Gradle plugins require you to add command argument:`-Djava.net.useSystemProxies=true --no-daemon` to use system proxy

### Java Command Line Arguments

Execute your maven commands with proxy arguments, eg:`-Dhttps.proxyHost=192.168.1.100 -Dhttps.proxyPort=8080`, please replace the host and port with your proxy. You can refer [here](https://docs.oracle.com/javase/8/docs/technotes/guides/net/proxies.html) for more details.

> Note: Gradle plugins require you to add command argument:`--no-daemon` to avoid use previous proxy configuration caused by gradle daemon, eg: 
`-Dhttps.proxyHost=192.168.1.100 -Dhttps.proxyPort=8080 --no-daemon`

### Maven Configuration
see [here](https://maven.apache.org/guides/mini/guide-proxies.html) for how to configure maven proxies.
