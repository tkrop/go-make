# Copilot / AI generation standards

Apply the rules specified in this document to all code in this repository -
in particular to all Go code. The rules in this document override existing
and applied code style or otherwise defined conventions in particular to
generic Go conventions when differing.


## General rules

This is the ZEN of programming Go as well as other languages.

* Beautiful is better than ugly.
* Explicit is better than implicit.
* Simple is better than complex.
* Complex is better than complicated.
* Flat is better than nested.
* Sparse is better than dense.
* Readability counts and documentation matters.
* Special cases aren’t special enough to break the rules.
  * Although practicality beats purity.
* Errors should never pass silently.
  * Unless explicitly silenced.
* In the face of ambiguity, refuse the temptation to guess.
* There should be one– and preferably only one –obvious way to do it.
  * Although that way may not be obvious at first unless you’re Dutch.
* Now is better than never.
  * Although never is often better than right now.
* If the implementation is hard to explain, it’s a bad idea.
* If the implementation is easy to explain, it may be a good idea.
* Namespaces are one honking great idea – let’s do more of those!


## Formatting

* Limit lines to 80 characters:
  * prefer breaking after opening brackets, commas, and operators.
  * Keep directly succeeding brackets / parentheses always on the same line.
* Split long function calls, declarations, composite literals across lines for
  clarity.
  * Keep closing parentheses at the end of the last line.
* Always use "${VAR}" for environment variables when writing shell scripts.
* Use `github.com/tkrop/go-make format` for consistent formatting:
  * Use `goimports` to manage import order automatically.
  * Use `golangci-lint fmt` to format code after changes.
* Add blank lines to separate logical groups of code.
* Add short, concise doc comments for all exported functions, types, and
  constants.
* Be sparse with inline comments and let the code speak.
* Add an empty line before `return` statements.


## Naming & documentation

* Write self-documenting code with concise, clear names.
* Keep short-lived variable names short.
* Avoid meaningless prefixes or suffixes.
* Follow standard Go conventions unless superseded here.
* Document exported types, functions, methods, and packages.
* Write comments in English by default; translate only upon user request.
* Avoid using emoji in code and comments.
* Avoid stuttering (e.g. avoid http.HTTPServer, prefer http.Server).
* Name interfaces with `-er` suffix when possible (e.g., Reader, Writer,
  Formatter).
* Single-method interfaces should be named after the method (e.g.,
  Read → Reader).


## Project layout

* Follow standard `go`-project layout conventions.
* Keep main in sub-packages of the `cmd` directory. The directory name is
  determining the command name.
* Put reusable packages at following locations:
  * `./<name>` (top-level-packages) — for formally exported packages of a
    library.
  * `./app` — for components following the micros-service design pattern.
    Standard sub-packages are:
    * `./app/config` — for the configuration structures and methods.
    * `./app/model` — for domain models containing their `struct`s and
      `method`s.
    * `./app/gateway` — for the clients to access other services.
    * `./app/repository` — for the clients to access other databases.
    * `./app/resource` — for the implementation of micro-service resources,
      i.e. web handlers and web hooks.
    * `./app/service` — for the implementation of the service logic.
  * `./internal` — for private packages outside of the micro-service context.
  * `./pkg` may be used for components following the hexagonal architecture
* Group related functionality into packages.
* Avoid circular dependencies.


## Patterns & Design

* Write simple, clear, and idiomatic `go`-code.
* Favor clarity and simplicity over cleverness.
* Do not introduce variables to shorten an expression.
  * Introduce variables only to avoid expensive work or side effects.
* Use Go modules for dependency management.
* Use interfaces for abstractions and to enable mocking.
* Keep functions and types small and focused.
* Keep the happy path left-aligned (minimize indentation).
* Prefer composition over inheritance.
* Make best use of fluent interface design patterns.
* Follow the principle of least surprise.
* Follow clean-code principles.
  * Don't repeat yourself.
  * Focus components on a single responsibility.
  * Keep interfaces focused on the consumer's needs.
  * Depend on abstractions rather than concrete details.
  * Implementations must honor the contract of the abstraction.
  * Allow behavior to be extended without modifying existing code.

* Don't re-invent the wheel (use standard library), e.g.:
  * `strings.Builder` for string concatenation.
  * `filepath.Join` for path construction
* Use `for` with `range` when applicable.
* Return early to reduce nesting.
* Prefer `if ... else if ... else` chains for mutually exclusive branches.
  * When possible, especially with early returns, chain conditions instead of
    using separate `if` statements.
  * Keep separate `if` statements only for genuinely independent conditions.
* Make the zero value useful.


## Performance

* Use appropriate efficient algorithms and data structures.
* Minimize unnecessary memory allocations, especially in hot paths.
* Reuse objects when possible (consider sync.Pool).
* Preallocate slices when size is known.
* Avoid unnecessary string conversions.


## Concurrency

* Use `go`-routines for concurrent tasks.
* Use `channel`s for coordination and communication.
* Avoid shared mutable state where possible.


## Types

* Prefer generics and type values over unconstrained types.
* Prefer `struct`s for composite or complex data.
* Use type aliases for clarity when beneficial.
* Define custom types for domain concepts.
* For unconstrained types use `any` instead of `interface{}`.
* Pointers vs Values
  * Consider the zero value when choosing pointer vs value receivers;
    usually prefer pointer receivers.
  * Use pointers for large `struct`s or when you need to modify the receiver.
  * Use value receivers for small `struct`s and when immutability is desired.
  * Use pointer parameters when you need to modify the argument or for
    large struct.
  * Use value parameters for small `struct`s and when you want to prevent
    modification.
* Be consistent within a type's method set.


## Errors

* Don't log and return errors (choose one).
* Handle errors immediately after function call.
* Wrap errors with meaningful context information using `fmt.Errorf(...%w...)`.
* Provide exported helper functions to wrap and create errors.
* Create custom error types when you need to check for specific errors.
* Consider using structured errors for better debugging.
* Keep error messages lowercase and don't end with punctuation.
* Place error returns as the last return value.
* Name error variables `err`.


## Testing

All tests should be based on `github.com/tkrop/go-testing/{test,mocks,gock}`
and `github.com/stretcher/testify/{assert,require}` using the following
patterns:

* Test are always written into `<file>_test.go` matching the origin
  `<file>.go`.
* Test order should always follow the order of functions and types in
  `<file>.go`.
* For each tested function or type, place its `Params` type, `TestCases` map,
  and `Test` function in close vicinity and in this order.
  * Also place functions and types used only by the test in close vicinity
    before the test `Params`.
  * Multiple test functions may share the same `Params` and `TestCases` map.
    They should be placed directly after the test `Params` and `TestCases`.
* Test should prefer table-driven format, especially for simple variations of
  inputs and outputs.
  * Table-driven test should defining exactly one table or map of test cases for
    testing one single function or method in its entirety with simple inputs and
    expected outputs.
  * Each test case should be a complete definition, defined by input values
    and expected outputs. Use existing or custom structs to bundle multiple
    inputs values when helpful.
  * The test body should execute the case uniformly, without case-specific
    defaults or branches. Adding a scenario or changing behavior should
    normally require changes only to the case data, not the test body.
  * When behavior is defined by a production-owned config, route, or other
    asset, load that asset in the test instead of duplicating it in the test
    setup. Replace only external boundaries needed to run the test.
  * Non-table-driven test should only be refactored into table-driven test
    when this allows to join multiple none-table-driven tests.
  * Sharing of table-driven test cases is discouraged, unless the test setup is
    very long and complex and a second test is sharing the same expectations and
    can be based on the same table with minimal modifications.
* Test should use external components, if the provided output reliably
  supports the test cases for 100% test coverage.
  * If external components are unreliable or do not provide the require output,
    the test should fall back to mocking the components.
  * Mocks should always be based on `go.uber.org/mock/{gomock.mockgen}`.
  * Mocks should be dynamically generated via `go:generate mockgen` using
    `go.uber.org/mock/mockgen` into `mock_<name>_test.go` files.
  * Mock setup should be based on `github.com/tkrop/go-testing/mock`.
  * Mock setup should always prefer `mock.Chain` and `Times(1)` (default) over
    `mock.Setup` and `AnyTimes` to validate the correct order of calls.
    * If mock calls happen from different go routines, use `mock.Parallel` to
      coordinate the different `mock.Chain`s.
  * Mocks must avoid `gomock.Any` and instead validate the actual values.
* In test always prefer using `github.com/tkrop/go-testing` methods and modules
  over custom implementations. Imporant examples are: `test.Must`, `test.Cast`,
  `test.Ptr`, `test.First`, `test.Main`, `test.Recover`, and `test.DeepCopy`.
* When testing gateway components, use `github.com/tkrop/go-testing/gock`
  for validating http requests and providing responses.
  * Prefer the integration with `github.com/tkrop/go-testing/mock` to setup
    the mocks and mock calls.

Please read the docs for `github.com/tkrop/go-testing/{,test,gock,mock}` to
have a good understanding of the available helpers and best practices for
writing tests.


### Parameter type definition

* Define an unexported top-level type struct named in camel case with suffix
  `Params` for each test parameter set.
  * Do not add a prefix `test` to the parameter set types.
* Use consistent ordering of parameters in set:
  * `setup` (mock.SetupFunc) — setup for mocks and runtime expectations.
    * Use generic `func Call<[Component]Func>(...) mock.SetupFunc` helper
      function making best use of the fluent interface.
    * Return the last mock call in `mock.SetupFunc` helper functions to
      support meaningful ordering of mock calls.
    * `Call<Func>` helper functions should be defined at the top of the file.
    * Use `mock.{Setup,Chain,Parallel,Sub,Detach}` to set up mock calls with
      ordering conditions.
    * Also follow the before pattern when not setting up an explicit helper
      function.
    * Use `test.Panic` in mock setups to assert expected panics.
  * Input values are in general defined by structs (preferred) and primitives.
  * `call` (test.SetupFunc,mock.SetupFunc) — optional dynamic execution
     function.
  * `{expect|error}[<name>]` — expectations for outputs:
    * Define exactly one expectation test parameter field for each output of
      the system under test, including errors.
    * For functions returning at most one value and at most one error, `expect`
      and `error` are the preferred test parameter field names; `expect<name>`
      and `expectError` are valid alternatives.
    * For a function returning only one value or only one error, use `expect`
      or `error` respectively.
    * On multiple error outputs, e.g. for reading and closing, the short
      version `errorRead` and `errorClose` without the `expect` prefix is
      preferred.
* Ensure that parameters are unexported if possible.
* Ensure that each expectation provides an exact match and can be compared
  to its corresponding output by a single `assert.Equal`.
* Ensure that expectations cover both, validity and outcome by value.
* If test case parameters are set to `nil`, `false`, or `0` they should be
  in general omitted instead of being explicitly set.


### Test case declaration

* Declare test cases in an unexported top-level `map[string]<Type>Params`
  variable.
* Suffix the test case map variable name with `TestCases`.
* Use short names referencing the input and/or scenario only (not outcomes).
* Names must only use lower-case letters, numbers, spaces, and hyphens.
  * Convert CamelCase type names to hyphen-separated words if necessary.
  * Prefer hyphen separated words over space separated words in test names.
* Construct expected values explicitly from literals, structures, and
  independent constructors. Use `github.com/tkrop/go-testing/reflect`
  helpers to set private fields when necessary.
  * Do not compute expectations with generic helpers that reproduce or
    invoke the behavior under test, including standard library behavior.
  * Setup helpers may assemble fixtures, but must not derive expected results
    by repeating the implementation under test.
* Create helpers functions to simplify complex test setups.
  * Mark helper functions with `t.Helper()`. if called from the test
    function.
  * Also prefer to setup helper functions for setting up mocks using the
    patterns supported by `github.com/tkrop/go-testing/mock`.
* Test cases should be ordered into blocks of similar tests cases that are
  separated by empty lines and comments.
  * Simple tests cases with less setup should be ordered before test cases
    with extensive setup.
  * Error paths should be ordered by the physical order of origin of the errors
    in the tested function.
  * Helper functions needed by multiple tests should be defined at the top
    of the file.
  * Helper functions needed by a single test should be defined directly above
    `Params` declaration.
* The test cases are supposed to aim for 100% code coverage:
  * Test cases should always cover happy paths as well as error paths.
  * Test cases should aim for condition coverage and not only statement
    coverage, even though this cannot be proven to be complete by testing.
  * Test cases for `any` should include following test cases in order:
    => nil, primitive (bool, int), string, slice, map, empty struct,
    random structs, pointer to primitive, pointer to struct, function,
    channel.
  * If the tested function is based on reflect, also aliases and private
    fields in structs must be tested.
  * Use `test.Cast` to cast `any` to specific types.
  * Use `test.Panic` in mock setups to assert expected panics.
* Parameter setup of test cases should be supported by top level setup
  functions if the setup of a parameter gets to complicated.
* If test cases are to long they should also be separated by empty lines.
* Construct the actual expected objects and errors instead of aiming to
  split them up and compare them by properties.



### Test function

* Code should be self-explanatory and use top level support functions for
  setup and execution when helpful.
* Use `test.Map(t,cases).Run[Seq](t,param)` for parameterized tests:
  * Use `Run(t,param)` for test cases implicitly running in parallel —
    remove `t.Parallel()` when refactoring using this.
  * Use `RunSeq(t,param)` for test cases that cannot run in parallel —
    use this in refactorings when no `t.Parallel()` was defined.
  * Break the line before `Run[Seq](t,param)` to improve readability and
    consistency.
* Mark blocks with empty line and `// Given` (setup), `// When` (execution),
  `// Then` (validation) comments.
* Use `github.com/tkrop/go-testing/mock` to setup and configure mocks.
* Do not add extra comments for explanation - also not on the block markers.
* Use `github.com/stretchr/testify/require` to validate setup values.
* Use `github.com/stretchr/testify/{assert,require}` to validate setup values.
* Use minimal assertions needed to validate expected values and errors.
  * Always test all output values and errors of the function under test, even
    if output values are not used or constant.
  * Always test the actual instances using `assert.Equal` - especially in
    case of errors.
  * Compare each output, including each error, with its own `assert.Equal`.
    Do not combine independent outputs into one assertion.
  * Do not split a single structured output into multiple assertions, even if
    constructing its expectation is complex. Use
    `github.com/tkrop/go-testing/reflect.NewAccessor` when necessary.
  * Prefer exact matches in assertions above partial or type validation.
* Use `assert.AnError` for generic error scenarios.
* Do never comments on assertions; testify is providing meaningful context
  information.


### Test execution

* Always test for race conditions using `-race`.
* When investigating test coverage please use the following stub commands:
  * `go test -coverprofile=build/test-agent.cover ...` for generating, and
  * `go tools -func=build/test-agent.cover` for accessing the coverage results.
  * Similar use `build/test-agent.html` for accessing the html page.
  * Always check whether uncovered code may be too defensive and can be
    removed or simplified.
