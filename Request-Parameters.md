## Parameter Access

Request parameters are available through typed accessors

```kotlin
    override fun get() = Page(title = "Hello World") {
        // Note the specified type
        val userId: Int? = parameters["user_id"]
        
        // Or alternatively
        parameter.getInt("user_id")
    
        div("message") {
            +"Hello World $userId"
        }
    }
```