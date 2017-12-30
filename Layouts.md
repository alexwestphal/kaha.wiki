
```kotlin
class SimpleLayout(pageTitle: String): Layout() {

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
                    // Inject the block into the layout
                    blockContent()
                }
                div("footer") {  }
            }
        }
    }
}

// Using the layout
override fun get() = Handler {
    SimpleLayout("Some Page").renderBlock { 
        div("message") {
            +"Hello World"
        }
    }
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