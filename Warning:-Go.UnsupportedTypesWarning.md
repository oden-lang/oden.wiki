When importing a Go package, containing constructs not supported by Oden, the unsupported constructs will not be imported and this warning will be printed. For example, when importing the `fmt` package in [Oden 0.2.0-RC3](https://github.com/oden-lang/oden/releases/tag/0.2.0-RC3):

```clojure
(pkg main)

(import fmt)

(def (main) (fmt.Println "omg" "it" "prints" "stuff" "again!"))
```

... the compiler output contains:

```
Warning: Some definitions could not be imported from package `fmt`:
  `Fscanln` (Interfaces are not supported)
  `Fscanf` (Interfaces are not supported)
  `Fscan` (Interfaces are not supported)
  `Fprintln` (Interfaces are not supported)
  `Fprintf` (Interfaces are not supported)
  `Fprint` (Interfaces are not supported)
  `Errorf` (Interfaces are not supported)
...
```