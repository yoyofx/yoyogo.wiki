## 服务发现
```golang
YoyoGo.NewWebHostBuilder().
	UseConfiguration(configuration).
	ConfigureServices(func(serviceCollection *DependencyInjection.ServiceCollection) {
                // 依赖注入 Eureka 服务发现组件
		Eureka.UseServiceDiscovery(serviceCollection)

        }).Build().Run()
```
### eureka配置：
```yaml
application:
  name: demo_dev
  metadata: "develop"
server_discovery:
  type: "eureka"
  metadata:
     address: "http://localhost:5000/eureka"
```

### 获取服务实例
新建一个Controller，并在GetSD函数中获取demo_dev服务的所有实例
```golang
type UserController struct {
	Mvc.ApiController
	discoveryClient ServerDiscovery.IServerDiscovery
}

func NewUserController(sd ServerDiscovery.IServerDiscovery) *UserController {
	return &UserController{ discoveryClient: sd}
}

func (controller UserController) GetSD() Mvc.ApiResult {
	serviceList := controller.discoveryClient.GetAllInstances("demo_dev")
	return controller.OK(serviceList)
}
```