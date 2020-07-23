# Controller定义
```golang 
type UserController struct {
	Mvc.ApiController
	userAction models.IUserAction
}

func NewUserController(userAction models.IUserAction) *UserController {
	return &UserController{userAction: userAction}
}

func (controller UserController) GetInfo() Mvc.ApiResult {
	return controller.OK(controller.userAction.Login("zhang"))
}

```
# Main.go
```golang
package main
import ...

func main() {
    YoyoGo.NewWebHostBuilder().
           SetEnvironment(Context.Prod).
           UseFastHttp().
           Configure(func(app *YoyoGo.WebApplicationBuilder) {
               app.UseMvc(func(builder *Mvc.ControllerBuilder) {
                   builder.AddController(contollers.NewUserController)
               })
          }).Build().Run()
}
```