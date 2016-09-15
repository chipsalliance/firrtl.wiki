Please make sure you've read [Understanding] and [Traversing a Circuit](https://github.com/ucb-bar/firrtl/wiki/Traversing-a-Circuit) before continuing.

### Adding a statement
Suppose we want to write a pass that splits nested DoPrim expressions, thus transforming this:
```
o <= add(x, add(y, z))
```
into this:
```
node GEN_1 = add(y, z)
o <= add(x, GEN_1)
```

```scala
def splitE(block: mutable.ArrayBuffer[Statement], namespace: Namespace, 
           info: Info)(e: Expression): Expression = e map splitE(block, namespace, info) match {
  case e: DoPrim =>
    val newName = namespace.newTemp
    block += DefNode(info, newName, e)
    Ref(newName)
  case _ => e
}
def splitS(namespace: Namespace)(s: Statement): Statement = {
  val stmts = mutable.ArrayBuffer[Statement]()
  s match {
    case s: HasInfo => s map splitE(stmts, namespace, s.info)
    case s => s map splitS(namespace)
}
def splitM(m: DefModule): DefModule = m map splitS(Namespace(m))
def run(c: Circuit): Circuit = c.copy(modules = c.modules map(splitM(_)))
```
### Deleting a node

### Add a Primop

### Swap a statement
