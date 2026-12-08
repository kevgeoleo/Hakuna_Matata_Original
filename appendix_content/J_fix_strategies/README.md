# How developers fix vulnerabilities

This section will discuss the mitigation strategies used by npm package developers in-order to fix the five different categories of vulnerabilities.
This discussion is limited to the fixed packages within SecBench.js test suite.

## Prototype pollution

Prototype pollution vulnerabilities arise when untrusted input is used to modify the prototype of a base object, typically through the `__proto__` property (or `constructor.prototype`), allowing an attacker to inject or override properties shared across every instance of that type.
Table 1 shows the different techniques used by developers to mitigate prototype pollution for packages in SecBench.js.

| Mitigation Category                                          | # Packages |
| ------------------------------------------------------------ | ---------: |
| Denylist check via equality (`==`/`===`) on dangerous keys   |         40 |
| Array method-based denylist check (`indexOf`/`includes`)     |         13 |
| Combined / multiple mitigation techniques                    |         11 |
| Own-property check (`hasOwnProperty`)                        |         10 |
| String method-based denylist check (`startsWith`/`includes`) |          4 |
| RegExp-based denylist check (`test`)                         |          4 |
| Null-prototype object creation (`Object.create(null)`)       |          2 |
| `Object.defineProperty`-based safe write                     |          1 |
| Delegates to external npm dependency                         |          1 |
| **Total**                                                    |     **86** |

_Table 1: Categorization of Prototype Pollution Mitigation Strategies Across npm Packages_

**Denylist check via equality.** Property keys are compared directly against `__proto__`, `constructor`, or `prototype` using an equality check, and matching keys are skipped or rejected.
For example, `flat` checks whether a key is `===` `'__proto__'` and returns early rather than assigning it.
Eg. assign-deep@1.0.1

**Array method-based denylist check.** Dangerous key names are stored in an array, and incoming keys are tested for membership using `indexOf` or `includes`.
For example, `mpath@0.9.0` uses `Array.prototype.indexOf` to check whether a path segment matches a blocked key.

**Combined or multiple mitigation techniques.** Two or more distinct techniques are layered together rather than relying on a single check.
The npm package `upmerge@0.1.8`, for instance, combines an equality check on `__proto__` with a `hasOwnProperty` check to guard against prototype pollution.

**Own-property check.** Only an object's own enumerable properties are processed using `hasOwnProperty`, skipping properties inherited through the prototype chain.
For example, `just-extend` calls `hasOwnProperty.call()` before copying a property.

**String method-based denylist check.** Keys are tested against dangerous substrings using `startsWith` or `includes`.
For example, `convict@6.2.4` uses `String.prototype.startsWith` to detect and reject keys beginning with `__proto__`.

**RegExp-based denylist check.** A regular expression tests whether a key matches a dangerous pattern.
For example, `shvl@3.0.0` uses `RegExp.prototype.test()` to detect and block dangerous key patterns.

**Null-prototype object creation.** Objects used to hold parsed or merged data are created with no prototype at all via `Object.create(null)`.
For example, `cached-path-relative@1.1.0` npm-package builds its internal cache object this way.

**`Object.defineProperty`-based safe write.** Properties are written using `Object.defineProperty()` rather than plain assignment, creating an own data property directly.
For example, `patchmerge@1.0.2` detects when the recursive merge would reach `Object.prototype` and safely redirect the merge into a new object.

**Delegates to external sanitized dependency.** The package relies on a separate, hardened npm dependency rather than implementing its own mitigation.
For example, `think-helper@1.1.4` merges objects using the external package `lodash.merge`.

## Code injection

Code injection vulnerabilities occur when untrusted input reaches a JavaScript evaluation sink, most commonly `eval()` or the `Function` constructor [mdn_function_constructor], allowing an attacker to execute arbitrary code within the application's own runtime.
Table 2 shows the different techniques used by developers to mitigate code injection for packages in SecBench.js.

| Mitigation Category                                          | # Packages |
| ------------------------------------------------------------ | ---------: |
| Avoidance of dynamic code execution APIs entirely            |          5 |
| Sandboxed execution environment (`vm`/iframe isolation)      |          3 |
| Elimination of `eval`/`Function` (replaced with direct code) |          2 |
| Insufficient/partial mitigation (residual risk remains)      |          2 |
| Safe data escaping before embedding in generated code/output |          2 |
| Property/method access allowlisting (not eval-based)         |          1 |
| Combined/multiple mitigation techniques                      |          1 |
| Input parsing/tokenization hardening (unrelated to `eval`)   |          1 |
| **Total**                                                    |     **17** |

_Table 2: Categorization of Code Injection Mitigation Strategies Across npm Packages_

**Avoidance of dynamic code execution APIs entirely.** The package never calls `eval`, `vm`, or `child_process`, instead using structured parsers or static logic to process input.
Example: `reduce-css-calc@2.1.8` parses CSS values into an AST via `postcss-value-parser` rather than interpreting strings as JavaScript in its previous vulnerable version 1.2.0.

**Sandboxed execution environment (vm/iframe isolation).** Code is still executed dynamically, but inside an isolated context separated from the main process globals.
Example: `realms-shim@1.2.2` creates an isolated global using `vm.runInNewContext` in Node or a hidden iframe in the browser.

**Elimination of eval/Function (replaced with direct code).** A prior `eval` based implementation was rewritten to use direct, static function calls instead. Example: `thenify@3.3.1` removed eval()-based wrapper generation, replacing it with a directly created wrapper function.

**Insufficient/partial mitigation.** Some defenses are applied, but manual analysis identifies a remaining exploitable path.
Example: `mobile-icon-resizer@1.0.0` fixed the original code injection vulnerability by replacing use of `eval` with `Math.eval`.
`Math.eval` may be safer than `eval` but it can still be dangerous when handling un-trusted user input, for instance a computationally intensive mathematical expression can be provided to trigger a DoS.
Furthermore, developer did not apply any patch for a command injection vulnerability that still exists.
An attacker who is able to modify options passed to `resize()` function can perform command injection due to the use of `child_process.exec()`.

**Safe data escaping before embedding in generated code/output.** Untrusted values are embedded into generated code or output only after escaping or serialization.
Example: `is-my-json-valid@2.20.6` passes schema-derived values through `JSON.stringify()` before inserting them into generated validator code.

**Property/method access allowlisting (not eval-based).** Property and method access is restricted to an explicit allowlist, rejecting dangerous inherited members.
Example: `mathjs@15.1.0` restricts access to a whitelist such as length and name, rejecting dangerous members like constructor, call, and apply.

**Combined/multiple mitigation techniques.** Several distinct defenses are layered together rather than relying on one mechanism.
For example, `value-censorship@2.0.0` executes code inside a `vm2` sandbox, rewrites it via an AST so that arguments to every function and constructor call pass through a `censorFn` callback, and also passes the final return value through `censorFn` before returning it to the caller.

**Input parsing/tokenization hardening (unrelated to eval).** A parsing routine was made more robust against malformed input, a general correctness fix rather than a code injection defense.
Example: `local-devices@4.0.0` switched ARP table parsing from tab-based to whitespace-based tokenization.

## Command injection

Command injection vulnerabilities occur when untrusted input reaches a shell execution sink, such as `child_process.exec()`, allowing an attacker to inject additional shell commands or arguments beyond what the application intended to run.
Table 3 shows the different techniques used by developers to mitigate command injection for packages in SecBench.js.

| Mitigation Category                              | # Packages |
| ------------------------------------------------ | ---------: |
| Argument array execution (avoids shell entirely) |          9 |
| Input validation/allowlisting of arguments       |          7 |
| Insufficient/partial mitigation                  |          4 |
| Avoidance of shell invocation entirely           |          3 |
| Escaping/quoting of shell arguments              |          1 |
| Combined/multiple mitigation techniques          |          1 |
| Fixed/hardcoded command                          |          1 |
| **Total**                                        |     **26** |

_Table 3: Categorization of Command Injection Mitigation Strategies Across npm Packages_

**Argument array execution (avoids shell entirely).** User-controlled values are passed as separate elements of an argument array to `execFile/spawn/spawnSync` rather than being concatenated into a shell command string, so no shell is invoked to interpret metacharacters at all.
Example: `clamscan@2.4.0` consistently uses `child_process.execFile` with argument arrays for paths, file names, and options, so the OS executes the binary directly rather than through a shell.

**Input validation/allowlisting of arguments.** User input is checked against a strict allowlist, regex, or type constraint before being placed into a shell command string, blocking common shell metacharacters even though the shell is still ultimately invoked. Example: `macaddress@0.5.4` validates the interface name against a platform-specific allowlist regex (letters and digits only on Unix) before passing it to the underlying command.

**Insufficient/partial mitigation.** Some defensive measures are present, but the analysis explicitly identifies a remaining exploitable path, such as an unsanitized call site elsewhere in the same package. Example: `react-dev-utils@12.0.1` uses a safe `execFileSync` call with an argument array for one command, but other `execSync`
are still used to build commands.

**Avoidance of shell invocation entirely.** The package does not call any shell-invoking API (exec, execSync, or spawn with a shell) anywhere in the relevant code path, removing the attack surface altogether.
Example: `whereis@1.0.0` does not use `child_process.exec()` or `spawn()` at all.

**Escaping/quoting of shell arguments.** User input is still interpolated into a shell command string, but only after being escaped or wrapped in quotes to neutralize special characters.
Example: `command-exists@1.2.9` sanitizes input through a `cleanInput()` routine that shell-quotes values before they reach `exec()/execSync()`.

**Combined/multiple mitigation techniques.** Several distinct defenses are layered together across different code paths rather than relying on a single mechanism.
Example: `strider-git@2.0.0` uses `execFile` with an argument array for non-SSH branches, applies shell-escaping to SSH URLs, and URL-encodes usernames for HTTP URLs.

**Fixed/hardcoded command.** The shell command itself is a fixed, hardcoded string, and user-supplied values are never interpolated into it at all, only processed separately afterward. Example: `diskusage-ng@1.0.4` runs a fixed `WMIC LOGICALDISK GET Name,Size,FreeSpace` command and only uses the user-supplied path afterward, with additional format validation applied to it.

## Path traversal

Path traversal vulnerabilities occur when untrusted input is used to construct a file system path without properly restricting it to an intended base directory, typically by including sequences such as `../` to escape that directory.
Table 4 shows the different techniques used by developers to mitigate path traversal for packages in SecBench.js.

| Mitigation Category                                     | # Packages |
| ------------------------------------------------------- | ---------: |
| Base-directory containment check                        |          6 |
| Blacklist substring removal/stripping of `..` sequences |          5 |
| Path normalization only, without containment check      |          3 |
| Combined/multiple mitigation techniques                 |          1 |
| Delegation to external/injectable validation function   |          1 |
| Blacklist rejection of paths containing `..`            |          1 |
| **Total**                                               |     **17** |

_Table 4: Categorization of Path Traversal Mitigation Strategies Across npm Packages_

**Base-directory containment check.** The path is constructed using `path.resolve()` or `path.join()`, and the result is checked to confirm it still begins with the intended base directory.
For example, `canvas-designer@1.3.0` constructs path with `path.join(filename)` and verifies it begins with the intended `cwd` using `String.indexOf` function, which is globally mutable.

**Blacklist substring removal.** Occurrences of `..` are stripped out of the path string before use, rather than constructing the path and verifying it afterward.
For example, `tinyserver2@0.6.1` removes every literal `..` sequence from the parsed URL pathname using a global regex replace.
There was also a package (`hostr@4.0.3`) that does this inefficiently, only removing two occurences of `../` rather than removing all.

**Path normalization only.** The path is passed through `path.normalize()` or `decodeURI()`, but the result is never checked against the intended base directory.
For example, `pico-static-server@3.0.3` calls `path.normalize()` on the URL pathname but performs no subsequent containment verification.

**Combined or multiple mitigation techniques.** Several distinct traversal defenses are layered together rather than relying on a single check.
For example, `angular-http-server@1.12.0` rejects input containing `../`, requires an absolute `basePath`, and verifies the joined path still starts with `basePath`.

**Delegation to an external validation function.** The traversal check is delegated to a separate helper function not shown in the analyzed code.
For example, `m-server@1.4.2` passes the requested path to `utils.allowPath(requestPath, rootPath)` and only proceeds if it is approved.

**Blacklist rejection of `..`.** The request is rejected outright if the constructed path contains `..` anywhere in it.
For example, `node-simple-router@0.10.2` checks whether the constructed path's `String.indexOf('..')` is `-1` or not and returns HTTP 403 if not.

## Redos

Regular expression denial of service (ReDoS), vulnerabilities occur when a regular expression exhibits catastrophic backtracking on certain crafted inputs, causing evaluation time to grow exponentially and allowing an attacker to exhaust CPU resources with a single request. Table 5 shows the different
techniques used by developers to mitigate ReDoS for packages in SecBench.js.

| Mitigation Category                                               | # Packages |
| ----------------------------------------------------------------- | ---------: |
| Regex hardening/restructuring (rewritten to avoid backtracking)   |         26 |
| Elimination of regex (replaced with manual/deterministic parsing) |          6 |
| Input length/magnitude bounding before regex or computation       |          6 |
| Combined/multiple mitigation techniques                           |          5 |
| Third-party linear-time regex engine (RE2)                        |          1 |
| **Total**                                                         |     **44** |

_Table 5: Categorization of ReDoS Mitigation Strategies Across npm Packages_

**Regex hardening or restructuring.** The vulnerable regular expression is rewritten to remove nested or ambiguous quantifiers, overlapping alternations, or unnecessary backtracking, while still relying on a native regex as the core mechanism. For example, `path-parse@1.0.7` replaces its old vulnerable regex with a new, non-backtracking-prone version.

**Elimination of regex entirely.** Regex-based matching is dropped in favor of manual character-by-character parsing or a standard parsing API, removing the backtracking risk at its source. For example, `nth-check@2.1.1` completely eliminates its regex and replaces it with a linear-time manual parser.

**Input length or magnitude bounding.** Attacker-controlled input is capped in size or magnitude before it reaches the regex engine or an expensive computation, bounding the worst-case work regardless of pattern structure.
For example, `ua-parser-js@2.0.7` truncates the user agent string to a maximum of 500 characters before regex processing.

**Combined or multiple mitigation techniques.** Two or more distinct strategies are layered together, such as regex hardening combined with input bounding or architectural changes.
For example, `rgb2hex@0.2.5` pairs improved input validation with a hardened regular expression, catching malformed input before matching while also making the regex itself more resistant to backtracking.
`d3-color@3.1.0` strengthens its color-parsing regexes with stricter numeric patterns while also adding clamping functions to constrain parsed values.

**Third-party linear-time regex engine.** The native regex engine is swapped for an alternative that guarantees linear-time matching regardless of pattern complexity.
For example, `urlregex@0.6.8` imports and uses the RE2 library instead of the native regex engine for URL matching.
