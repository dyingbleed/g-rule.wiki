## Groovy 规则

### 示例

g-rule 支持使用 Groovy 脚本实现规则，以[主页](https://github.com/dyingbleed/g-rule/wiki)第一个应用为例，使用 Groovy 脚本实现其功能。

AdultAction.groovy 文件

```
class AdultAction {

    def run(context) {
        println "没问题！"
    }

}
```

ChildAction.groovy 文件

```
class ChildAction {

    def run(context) {
        println "还不行！"
    }

}
```

AgeCondition.groovy 文件

```
class AgeCondition {

    def run(context) {
        println "我可以访问成人网站么？"
        context.get("age") > 18
    }

}
```

执行规则

```
Condition age = new GroovyCondition(new File("AgeCondition.groovy"));
Action adult = new GroovyCondition(new File("AdultAction.groovy"));
Action child = new GroovyCondition(new File("ChildAction.groovy"));

age.registerTrueUnit(adult);
age.registerFalseUnit(child);

Context context = new SimpleContext();
context.put("age", new Integer(16));

RuleEngine.getInstance().setEntry(age).run(context);

// output: 
// 我可以访问成人网站么？
// 还不行！
```