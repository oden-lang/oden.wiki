Caused by referring to values not in the current lexical scope. In the following example the symbol `i-am-not-defined-yet` is not in scope. 

```clojure
(pkg main)

(import fmt)

(def (main) (fmt.Println i-am-not-defined-yet))
``` 

Which causes a compile error:

```
Error: `i-am-not-defined-yet` is not in scope
```