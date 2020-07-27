
## 对象依赖检查终结点
使用**Endpoints.UseHealth** 可以为应用程序及路由添加健康检查的Endpoint用于Http输出应用状态  

## 实例
```golang
func main() {
	webHost := YoyoGo.CreateDefaultBuilder(func (router Router.IRouterBuilder) {
	                Endpoints.UseHealth(router)
        }
	webHost.Run()
}
```
## 访问地址  
/actuator/health


## 返回值
```json
{
    "status": "UP"
}
```