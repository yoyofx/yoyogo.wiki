## 视图配置
```golang
//...
.Configure(func(app *YoyoGo.WebApplicationBuilder) {
        app.UseMvc(func(builder *Mvc.ControllerBuilder) {
                 builder.AddViews(Mvc.ViewOption{Pattern: "Static/templates/**"})
        }
}
```

## hello.tmpl 
```
<h1>{[{.name}]}</h1>
```

## 控制器
```golang
func (controller UserController) GetHtmlHello() ActionResult.IActionResult {
	return controller.View("hello.tmpl", map[string]interface{}{
		"name": "hello world!",
	})
}
```