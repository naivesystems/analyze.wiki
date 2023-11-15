# How to write your own checkers

注：在此文档中，将使用`//`来表示仓库的根目录。

## 如何新建一个自定义规则集

### 步骤一：新建规则集

1. 在根目录新建一个以规则集命名的文件夹 (比如 `//toy_rules`)， 并在其中添加`.gitignore`（参考`//toy_rules/.gitignore`）。

2. 为这个规则集新增 Run 函数(参考`//toy_rules/analyzer/run.go`)并在 `//misra/analyzer/cmd/main.go` 中调用它:

```
func selectRun(rulePrefix string) (runFuncType, error) {
	switch rulePrefix {
        ...
	case "toy_rules":
		return toy_rules.Run, nil
	...
	}
}
```

3. 同时，在`//misra/analyzer/cmd/main.go`的 ruleSet 和 isCPPOnly 里添加新建的规则集，它们让镜像能找到这个新增的规则集。

4. 如果需要用`go test`测试，在`//cruleslib/testlib/testlib.go`的 checkingStandards 里添加新建的规则集，它们让 testlib 能找到这个新增的规则集。

### 步骤二：添加一个 Libtooling checker

以`//toy_rules/rule_1`为例，可以看到它的文件夹结构类似：

```
_bad0001/
  bad.cpp
  expected.textproto
  Makefile
_good0001/
libtooling/
  BUILD
  checker.cc
  checker.h
  lib.h
  main.cc
  Makefile
  rule_1.cc
rule_1_test.go
rule_1.go
```

其中，`_bad0001`和`_good0001`是放测试用例的文件夹，_bad0001 是违规测试用例，_good0001 是合规测试用例，一些 checker 的中间产物将生成在 output 中。`expected.textproto`是期望的测试结果，指定违规出现的位置与报错信息内容，由开发者编写，格式类似：

```
results {
    path: "bad.cc"
    line_number: 6
    error_message: "NULL不得用作整型值"
}
```

在测试过程中，如果运行结果和期望测试结果完全一致，则测试通过。注意，即使是合规测试数据，也需要一个空的 expected.textproto。

`libtooling`文件夹中存放的是该规则的 Libtooling 实现，如果没有 Libtooling 实现，则无此文件夹。其中`checker.h`和`checker.cc`中存放的是 checker 的具体实现，`BUILD`存放的是 Bazel 的定义，`main.cc`中包含用 Clang 调用 Libtooling checker 的逻辑，参数的解析和 checker 分析结果写入指定文件的逻辑。除了 checker 的具体实现逻辑以外，其他的部分基本上所有实现都是差不多的。开发时，可以在此文件夹运行`bazel build rule_1`来生成可供调用的 binary。

`rule_1.go`中是调用 checker 的逻辑，它将调用 [//cruleslib/runner/runner.go](https://github.com/naivesystems/analyze/blob/master/cruleslib/runner/runner.go) 中不同工具的 runner （如 RunLibtooling、RunCppcheck 等）来指定所要运行检查的 checker。

`rule_1_test.go`中是`go test`测试的逻辑，比如

```
func TestBad0001(t *testing.T) {
	tc := testcase.New(t, "_bad0001")
	options, err := testlib.MakeTestOption(tc.Srcdir)
	if err != nil {
		t.Fatalf("failed to init testing env: %v", err)
	}
	testlib.AddSystemHeader(options)
	tc.ExpectOK(testlib.ToTestResult(Analyze(tc.Srcdir, options)))
}
```

ExpectOK 即代表 Analyze 函数的返回结果和 expected.textproto 中的内容一致，ExpectFailure 则
代表不一致。AddSystemHeader 函数是为了添加一些系统库的路径。

### 步骤三：将新建的规则集引入Podman镜像

1. 在`//podman_image/bigmain/BUILD`里添加`toy_rules_deps`和`bigmain_toy_rules`

```
cc_library(
    name = "toy_rules_deps",
    deps = [
        "//toy_rules/rule_1/libtooling:rule_1_lib",
        # 可以继续添加新的自定义规则
    ],
)
...
cc_binary(
    name = "bigmain_toy_rules",
    srcs = ["main.cc"],
    deps = [
        ":rule",
        ":toy_rules_deps",
        "//libtooling_includes:cmd_options",
        "@com_github_google_glog//:glog",
        "@com_google_absl//absl/strings:str_format",
    ],
)
```

2. 在`//podman_image/bigmain_symlink`里添加 bigmain 的 symlinks

```
mkdir /opt/naivesystems/toy_rules
ln -s /opt/naivesystems/bigmain /opt/naivesystems/toy_rules/rule_1
```

3. 新增一个文件 `//podman_image/Containerfile.toyrules`。如果新增的规则集检查 C 语言，则从 `misrac` 中创建镜像，如果检查 C++，则从`misracpp`中创建，再将 bigmain_toy_rules 拷入镜像。如果需要中文镜像，这里`base_tag`用 dev 而不是 dev_en。

```
ARG base_tag=dev

FROM naive.systems/analyzer/misracpp:${base_tag}

COPY "bigmain_toy_rules" "/opt/naivesystems/bigmain"
```

4. 最后在`//podman_image/Makefile`中添加`bigmain_toy_rules`和`build-toy-rules-en`目标来生成镜像。

经过这些步骤之后，在`//podman_image`下运行`make build-toy-rules-en`，便可以得到一个包含新规则集的 Podman 镜像。

## 如何写好一个新的 checker

### 根据问题类型确定 checker

NaiveSytems Analyze 是用来检查项目中代码是否违规，包括但不限于资源泄漏，内存越界，栈地址逃逸等等。比如对于下列代码

```
long l = 100000;
int8_t i = 0;
i = l;
```

该代码可能存在精度丢失的问题，再比如对于下列代码

```
int i = 8 / 0;
```

该代码中存在除零错误。

我们一般将需要检查的问题分成两类，一类是STU (single transaction unit), 即只在单个文件中就能查出来的错误，比如上面的精度缺失问题。另一类是CTU (cross transaction unit), 即需要跨多个文件才能检查出来的错误，比如对于除零错误，可能有如下例子:

``` test.h
int getDiv(int a, int b) {
    return a / b;
}
```

``` main.cc
#include "test.h"

int main() {
    getDiv(10, 0);
    return 0;
}
```
这就需要两个文件一起看，才能检查出来错误。

从另一个角度，我们还可以将问题分成两种，一种是能直接在AST（查看 [IntroductionToTheClangAST](https://clang.llvm.org/docs/IntroductionToTheClangAST.html) 了解AST的基本概念）上看出来的问题，一种是需要静态分析才能解决的问题。比如对于精度缺失问题

```
void test ( void )
{
    long l = 100000;
    int i = 1;
    i = l;
}
```

我们用 Clang dump 出 AST`clang -Xclang -ast-dump -fsyntax-only test.c`

```
`-FunctionDecl 0x1208e23e8 <test.c:1:1, line:6:1> line:1:6 test 'void (void)'
  `-CompoundStmt 0x1208e26e8 <line:2:1, line:6:1>
    |-DeclStmt 0x1208e2588 <line:3:5, col:20>
    | `-VarDecl 0x1208e24e8 <col:5, col:14> col:10 used l 'long' cinit
    |   `-ImplicitCastExpr 0x1208e2570 <col:14> 'long' <IntegralCast>
    |     `-IntegerLiteral 0x1208e2550 <col:14> 'int' 100000
    |-DeclStmt 0x1208e2640 <line:4:5, col:14>
    | `-VarDecl 0x1208e25b8 <col:5, col:13> col:9 used i 'int' cinit
    |   `-IntegerLiteral 0x1208e2620 <col:13> 'int' 1
    `-BinaryOperator 0x1208e26c8 <line:5:5, col:9> 'int' '='
      |-DeclRefExpr 0x1208e2658 <col:5> 'int' lvalue Var 0x1208e25b8 'i' 'int'
      `-ImplicitCastExpr 0x1208e26b0 <col:9> 'int' <IntegralCast>
        `-ImplicitCastExpr 0x1208e2698 <col:9> 'long' <LValueToRValue>
          `-DeclRefExpr 0x1208e2678 <col:9> 'long' lvalue Var 0x1208e24e8 'l' 'long'
```

从AST上我们可以看出，有一些 ImplicitCastExpr 是从 long 到 int，这代表代码违规。这类问题的主
要特征是可以从代码结构上直接看出代码违规。

但对于除零问题，除数可能是一个通过复杂计算得到的结果，比如

```
int d = 5;
int i = 10 / (d - d);
```

这里我们需要简单算一下`d-d`的结果，才能检查到错误。对于更复杂的情况，这个计算可能非常复杂，也可能是从另外一个地方得到的结果，需要使用静态分析技术去解决问题。

对于可以直接从AST上得出结论的问题，我们一般使用 Libtooling, Cppcheck, ClangSema, ClangTidy 等。对于需要静态分析才能解决的问题，我们一般使用 CSA 和 Infer。

### Libtooling checker

Libtooling 是 Clang 官方的工具，可以理解为 Clang 的一种插件。使用者通过编写 [AST Matcher](https://clang.llvm.org/docs/LibASTMatchers.html), 匹配到想要
的 AST node 节点，然后会自动调用预先设定好的回调（Callback）函数，进行处理。

比如对于 MISRA C++:2008 4.10.1 NULL不得用作整型值，我们所编写的代码如下：

```
class Callback : public ast_matchers::MatchFinder::MatchCallback {
 public:
  void Init(ResultsList* results_list, ast_matchers::MatchFinder* finder) {
    results_list_ = results_list;
    finder->addMatcher(
        implicitCastExpr(hasSourceExpression(expr(gnuNullExpr())),
                         hasImplicitDestinationType(isInteger()))
            .bind("cast"),
        this);
  }

  void run(const ast_matchers::MatchFinder::MatchResult& result) override {
    const Expr* expr = result.Nodes.getNodeAs<Expr>("cast");
    string error_message = "NULL不得用作整型值";
    string path =
        misra::libtooling_utils::GetFilename(expr, result.SourceManager);
    int line = misra::libtooling_utils::GetLine(expr, result.SourceManager);
    analyzer::proto::Result* pb_result =
        misra::proto_util::AddResultToResultsList(results_list_, path, line,
                                                  error_message);
  }

 private:
  ResultsList* results_list_;
};
```

这段代码匹配了所有从 gnuNullExpr 的 sourceExpression 到 isInteger 的 implicitDestinationType 的 implicitCastExpr, 匹配到后会自动调用回调函数 run, 这里直接报错。

它是 STU 类型的问题，所以调用时使用`checker_integration.Libtooling_STU`指定类型：
```
runner.RunLibtooling(srcdir, "misra_cpp_2008/rule_4_10_1", checker_integration.Libtooling_STU, opts)
```

完整代码参考 [//misra_cpp_2008/rule_4_10_1](https://github.com/naivesystems/analyze/tree/master/misra_cpp_2008/rule_4_10_1)。

更多关于如何编写 Libtooling checker 的细节，请查看 Libtooling的 [官方文档]( https://clang.llvm.org/docs/LibTooling.html) 及 [相关教程](https://clang.llvm.org/docs/LibASTMatchersTutorial.html)。

### Cppcheck checker

[Cppcheck](https://github.com/danmar/cppcheck) 是一个开源工具，它已经被 check in 到我们的代码库中：[//third_party/cppcheck](https://github.com/naivesystems/analyze/tree/master/third_party/cppcheck)。当我们编译后，会在该文件夹下生成一个名为 `cppcheck`的 binary。

我们分析代码的时候，会先用这个 binary 生成一个 dumpfile, 该文件是一个类似于 Clang AST 的文件信息结构，最后使用一个脚本去分析这个 dumpfile。比如假设我们有代码

```
#include <clocale> // Non-compliant

int main() {
    return 0;
}
```

先生成dumpfile

```
~/analyze/third_party/cppcheck/cppcheck --dump main.cpp
```

然后使用命令

```
~/analyze/third_party/cppcheck/cppcheck --abspath --dump --std=c99 --dump-file=main.cpp.c99.dump main.cpp
~/analyze/third_party/cppcheck/addons/misra.py --check_rules=autosar/rule_A18_0_3 --output_dir output bad1.cpp.c99.dump
```

就能得到分析结果。这些命令一般用于开发，实际调用时被包装在了 runner 里：
```
runner.RunCppcheck(srcdir, "autosar/rule_A18_0_3", checker_integration.Cppcheck_STU, opts)
```

需要注意的是，cppcheck 对于只有 directives 的文件不能正常生成 dumpfile, 编写测试用例时需要再加入一个main函数。

我们的 Cppcheck 实现都在 [//third_party/cppcheck/addons/misra.py](https://github.com/naivesystems/analyze/blob/master/third_party/cppcheck/addons/misra.py) 里，可以搜索相关规则的名字（如 rule_A18_0_3）来查看对应 checker 的内容。

### ClangSema checker

ClangSema 是我们利用 Clang diagnostic flags 来检查一些问题的工具，一般来说，如果 vscode 的 Clang 插件提示代码有问题或者在编译时报了 warning，以 AUTOSAR A-5-3-3 Pointers to incomplete class types shall not be deleted. 为例，编译时它会报 warning：

```
bad1.cpp:6:13: warning: deleting pointer to incomplete type 'C::Impl' may cause undefined behavior [-Wdelete-incomplete]
            delete pimpl;
            ^      ~~~~~
```

我们就可以在 Analyze 里直接以 `-Wdelete-incomplete` 这个 diagnostic flag 调用 ClangSema，并根据其返回的 err 里是否有相关关键词来检查：

```
results, err := runner.RunClangSema(srcdir, "-Wdelete-incomplete", opts)
```

完整示例在 [//autosar/rule_A5_3_3](https://github.com/naivesystems/analyze/blob/master/autosar/rule_A5_3_3)。

ClangSema 能检查的问题列表在 [DiagnosticsReference](https://releases.llvm.org/16.0.0/tools/clang/docs/DiagnosticsReference.html)。

### ClangTidy checker

ClangTidy 也是 Clang 官方提供的工具, 它内部也是用 Libtooling 实现的，相当于他帮我们写好了一些
Libtooling 的 checker, 我们可以直接使用：

```
runner.RunClangTidy(srcdir, args, opts)
```

其中 args 是一个 string list，可以同时用多个 checker 检查同一个规则，比如示例 [//autosar/rule_A7_5_2](https://github.com/naivesystems/analyze/blob/master/autosar/rule_A7_5_2)。

ClangTidy 能检查的问题列表在 [list](https://clang.llvm.org/extra/clang-tidy/checks/list.html)。

### CSA checker

请先阅读 CSA (Clang Static Analyzer) 的 [官方文档](https://clang.llvm.org/docs/ClangStaticAnalyzer.html)
总的来说，CSA 是一个基于符号执行技术的路径敏感的过程间分析工具，我们用它来
解决需要依赖状态的问题，比如上面的除零问题。

我们同样将 CSA check in 到了我们的代码库当中。你可以在
[//third_party/llvm-project/clang/lib/StaticAnalyzer/Checkers](https://github.com/naivesystems/analyze/blob/master/third_party/llvm-project/clang/lib/StaticAnalyzer/Checkers) 中找到当前已经实现的
checker, 其中一部分是 Clang 自带的，带有规则集名字的是我们自己实现的。

以 [DivZeroChecker](https://github.com/naivesystems/analyze/blob/master/third_party/llvm-project/clang/lib/StaticAnalyzer/Checkers/DivZeroChecker.cpp) 这个 checker 为例，文件中的`checkPreStmt`是一个 callback 函数，CSA会在每次遇到新的
 Stmt 的时候自动调用这个函数，这时我们检查 BinaryOperator 是不是除法，如果是的话，拿到他的 rhs,
也就是除数。通过 ConstraintManager 来判断 rhs 有没有为0的可能。其中 ConstraintManager 和
 CheckerContext 会存储变量和符号的状态，如果可能为0则报错。
 
具体的 checker 实现后，可以用`-analyzer-checker`来调用相关的 CSA checker，可以同时调用多个 CSA checker，用`,`分隔。
```
runner.RunCSA(srcdir, "-analyzer-checker=core.DivideZero", opts)
```

相关示例在 [//autosar/rule_A5_6_1](https://github.com/naivesystems/analyze/blob/master/autosar/rule_A5_6_1) 和 [//autosar/rule_A0_4_4](https://github.com/naivesystems/analyze/blob/master/autosar/rule_A0_4_4)。

### Infer checker

[Infer](https://fbinfer.com) 是一个类似于 CSA 的工具，它能检查的问题列表在 [all-issue-types](https://fbinfer.com/docs/all-issue-types)。

我们用对应的 issue type 来调用
```
runner.RunInfer(srcdir, "--liveness", opts)
```

相关示例在 [//misra_c_2012_crules/rule_2_2](https://github.com/naivesystems/analyze/blob/master/misra_c_2012_crules/rule_2_2)。

### Go checker

还有一些问题我们可能既不需要借助于 AST，也不需要静态分析。可能只需要对文件进行字符串处理就可以解决，比如
https://review.corp.naive.systems:9443/c/analyzer/+/9710

### 其它工具

我们还集成了一些其它的工具，比如可以根据 Clang（RunClangForErrorsOrWarnings）、GCC （RunGCC）、Cpplint（RunCpplint） 的报错来分析，具体可参考 [//cruleslib/runner/runner.go](https://github.com/naivesystems/analyze/blob/master/cruleslib/runner/runner.go)。

### 多种 checker 合并

如果需要使用多种 checker 来检查同一条规则，只需要最后将所有 checker 产生的 results 合并起来即可，相关示例在 [//misra_c_2012_crules/rule_2_2](https://github.com/naivesystems/analyze/blob/master/misra_c_2012_crules/rule_2_2)。