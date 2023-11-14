## Create a new rule set

1. Create a folder for the new rule set (like `//toy_rules`).

2. Add `.gitignore` and `Makefile`.

3. Add a Run() function for the rule (as in `//toy_rules/analyzer/run.go`) and call it in the `//misra/analyzer/cmd/main.go`:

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
4. Add the rule set name to ruleSet and isCPPOnly (in `//misra/analyzer/cmd/main.go`).

## A typical implementation of libtooling checkers

Take `//autosar/rule_A13_5_2` as an example.

```
_bad0001/
  bad1.cpp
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
  rule_A13_5_2.cc
rule_A13_5_2_test.go
rule_A_13_5_2.go
```
- `_bad0001` is the violation test data, and `_good0001` is the compliance data. 
- `expected.textproto` records the expected test results, written by the developer. 
- `libtooling` stores the libtooling folder. Among them, `checker.h` and `checker.cc` are stored in
ASTMatcher code, `BUILD` stores the definition of bazel, `main.cc` contains the logic of calling matcher, parameter analysis and
The logic of writing analysis results in the specified file. Except for the implementation logic of ASTMatcher (`checker.h` and `checker.cc`), the other parts are basically the same.
- `rule_A_13_5_2.go` includes the logic for calling checker. 
- `rule_A13_5_2_test.go` contains the test logic, for example:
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
`ExpectOK` means that the return results are consistent with the content in expected.textproto, and `ExpectFailure` means
they are inconsistent.

## Include rule set in Podman image

1. Add build target `toy_rules_deps` and `bigmain_toy_rules` to `//podman_image/bigmain/BUILD`;

2. Add symlinks to bigmain to `//podman_image/bigmain_symlink`;

3. Add `//podman_image/Containerfile.toyrules`. If the new rule set mainly checks C codes, build from the image `misrac`, otherwise, from `misracpp`.

4. Add build targets `bigmain_toy_rules` and `build-toy-rules-en` to `//podman_image/Makefile`.

After these steps, by running `make build-toy-rules-en` under `//podman_image`, you can get an image that can check the new rule set.

## References for implementing different types of checkers

You may search for examples in our repository. All runners of different types of checkers are in `//cruleslib/runner/runner.go`.

### Libtooling checker

https://clang.llvm.org/docs/IntroductionToTheClangAST.html
https://clang.llvm.org/docs/LibASTMatchers.html
https://clang.llvm.org/docs/LibTooling.html
https://clang.llvm.org/docs/LibASTMatchersTutorial.html

### Cppcheck checker

https://github.com/danmar/cppcheck

### ClangSema checker

https://releases.llvm.org/16.0.0/tools/clang/docs/DiagnosticsReference.html

### ClangTidy checker

https://clang.llvm.org/extra/clang-tidy/checks/list.html

### CSA checker

https://clang.llvm.org/docs/ClangStaticAnalyzer.html

### Infer checker

https://fbinfer.com
https://fbinfer.com/docs/all-issue-types