Layouts
=======

```kotlin
object SimpleLayout: Layout() {

    override val render: LayoutRender = {
        html {
            head {
                title(pageTitle)
                script(type = ScriptType.textJavaScript, src = "https://code.jquery.com/jquery-1.12.4.min.js") {}
            }
            body {
                div("header") {  }
                div("sidebar") {  }
                div("main") {
                    // Inject the page into the layout
                    pageContent()
                }
                div("footer") {  }
            }
        }
    }
}

// Using the layout
override fun get() = Page(SimpleLayout, title = "Some Page") { 

}
```

Responds to a GET request with:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Some Page</title>
    <script type="text" src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
</head>
<body>
    <div class="header"></div>
    <div class="sidebar"></div>
    <div class="main">
        <div class="message">Hello World</div>
    </div>
    <div class="footer"></div>
</body> 
</html>
```