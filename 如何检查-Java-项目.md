NaiveSystems Analyze 社区版将陆续集成多个可对 Java 项目进行静态分析的工具。

## PMD（Programming Mistake Detector）

[PMD](https://pmd.github.io/) 是一个开源的静态代码分析工具，旨在帮助开发者发现和修复 Java、JavaScript、PLSQL、XML 和 XSL 代码中的常见编码错误。PMD执行静态代码分析不需要实际运行代码，也不需要对代码进行编译。

PMD 支持的所有 Java 规则在 [Java Rules](https://docs.pmd-code.org/latest/pmd_rules_java.html)，它将规则分为了八大类：Best Practices（bestpractices）、Code Style（codestyle）、Design（design）、Documentation（documentation）、Error Prone（errorprone）、Multithreading（multithreading）、Performance（performance）、Security（security）。

我们可以通过自定义规则集的方式来运行 PMD，示例代码在[`//pmd/assignment_to_non_final_static`](https://github.com/naivesystems/analyze/blob/master/pmd/assignment_to_non_final_static)，也可在 [pmd-demo](https://github.com/naivesystems/pmd-demo) 上试用

1. 在`.naivesystems`文件夹新建`pmd_java_rules`，它将自定义所要检查的 built-in 的规则合集。
```
errorprone/AssignmentToNonFinalStatic
```
上面只包含了一个 Error Prone 类别的 [AssignmentToNonFinalStatic](https://docs.pmd-code.org/latest/pmd_rules_java_errorprone.html#assignmenttononfinalstatic) 这一个 built-in 的规则。如需检查更多的规则，将更多的规则以相同的格式列在此文件中。

NaiveSystems Analyze 将根据此文件自动生成一个 PMD 所需要的`*.xml`文件，路径在 `output/logs/pmd_java_rules.xml`。

2. 运行镜像得到 PMD 的规则结果，将同样保存至`output/results.nsa_results`。在这个过程中，它将生成一个 SARIF 格式的中间文件，保存在`output/logs/pmd_java_results.json`。

3. （Optional）如果需要`go test`测试，在`*test.go`里调用`runner.RunPMD`：
```golang
runner.RunPMD(tc.Srcdir, srcDir, logDir, testlib.GetPMDBinPath())
```

## Error Prone

TODO