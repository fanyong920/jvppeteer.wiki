JSHandle的evaluate() 和 evaluateHandle() 方法使用与 Page.evaluate() 和 Page.evaluateHandle() 基本一样。
唯一的区别就是：JSHandle的evaluate() 和 evaluateHandle() 传递给 JS函数 的第一个参数在程序内部已经明确指定了，是JSHandle对象本身
```java
JSHandle button = page.evaluateHandle("() => document.querySelector('button')")
Object evaluate = button .evaluate("el => {\n" +
                "          return el.tagName.toLocaleLowerCase();\n" +
                "        }");//这里不用传递参数给 JS函数了，程序内部已经指定
```
ElementHandle也是一样的。