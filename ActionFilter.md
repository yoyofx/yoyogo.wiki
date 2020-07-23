# ActionFiler
ActionFilter只应用于MVC模式，使用UseMvc开启Mvc中间件；在ControllerBuilder中创建Filter. 支持正则表达式与统配符*.
```golang
func CreateCustomBuilder() *Abstractions.HostBuilder {
	return YoyoGo.NewWebHostBuilder().
		UseFastHttp().
		Configure(func(app *YoyoGo.WebApplicationBuilder) {
			app.UseMvc(func(builder *Mvc.ControllerBuilder) {
				builder.AddController(contollers.NewUserController)
				builder.AddFilter("/v1/user/info", &contollers.TestActionFilter{})
			})
		})
}
```
# ActionFilter定义
它实现了IActionFilter接口，如下是它的实例定义.
```golang
type TestActionFilter struct {
}

func (f *TestActionFilter) OnActionExecuting(context Mvc.ActionFilterContext) bool {
	fmt.Println("TestActionFilter OnActionExecuting")
	return false
}

func (f *TestActionFilter) OnActionExecuted(context Mvc.ActionFilterContext) {
	fmt.Println("TestActionFilter OnActionExecuted")
}

```