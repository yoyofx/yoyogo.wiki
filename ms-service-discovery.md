## 服务发现
```golang
YoyoGo.NewWebHostBuilder().
	UseConfiguration(configuration).
	ConfigureServices(func(serviceCollection *DependencyInjection.ServiceCollection) {
		serviceCollection.AddTransientByImplements(models.NewUserAction, new(models.IUserAction))
		ServerDiscovery.UseNacos(serviceCollection)
        }).Build().Run()
```
### Nacos配置：
```yaml
application:
  name: demo_dev
  metadata: "develop"
server_discovery:
  type: "nacos"
  metadata:
    url: "localhost"
    port: 8848
    namespace: "public"
    #group_name: ""
    #clusters: [""]
```