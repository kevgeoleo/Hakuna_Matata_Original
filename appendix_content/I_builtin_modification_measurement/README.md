# Ecosystem Measurement of Built-in Modification

Section "sec:discussion:barriers" summarizes this measurement; we give the full
method, numbers, and limitations here.

RQ3 bypassed real, shipped security fixes that press a built-in method into
service as the barrier itself (overriding `Array.prototype.includes` or
`RegExp.prototype.test` so that the check silently passes), and these
bypasses were accepted as vulnerabilities, with CVEs assigned.
How often, though, is such a built-in really not the function the maintainer tested
against?
We measured the ecosystem directly, in the two environments where the corpus's
guards run: browser-delivered code, and server-side.

### Client-side modifications

Scanning the JavaScript shipped by the Tranco top-1000 sites, we find that 64% of
the JS-bearing sites modify a built-in, and 24.7% override exactly the
`String`/`Array` methods that guards dispatch through, overwhelmingly
benign polyfills such as `core-js`.
The consequence is one of *detectability*: a guard-defeating override of
`includes` or `startsWith` is, at the level of *which* method
was changed, indistinguishable from the polyfills already shipping on a quarter of
the most popular sites.
Screening a modification by its target is therefore inadequate: the malicious
change hides in a population of benign ones.

### Server-side modifications

Our server population is 173 self-hostable applications drawn from the
externally-curated `awesome-selfhosted` catalogue; the prevalence figures
below are taken over their server-entry dependency closures.
Loading 30 curated server-side modifiers (`core-js`, `dd-trace`,
other application-monitoring agents, and single-method shims) each alone in an
instrumented Node process (`v26.5.0`) and diffing built-in identities across
the load, we recorded 120 replaced built-in prototype and static methods and
*zero* on the guard-dispatch surface.
The machinery is present and active (`core-js` reaches the server entry in
25.4–37.3% of applications and replaces 120 built-ins on import), but it leaves the
classic guard methods (`includes`, `startsWith`, `test`) alone
only because they predate every engine it runs on, which no maintainer arranged;
a guard reaching for a more recent method,
such as `String.prototype.at`, falls squarely within the set it does replace
where the engine lacks it.
Which methods are replaced is decided at runtime by feature detection, making it a
property of the *deployment*, not of the dependency graph: no analysis of the
source or lockfile can say which built-ins a given deployment actually
modifies; only executing in the target engine can.
Modification is meanwhile pervasive but aimed elsewhere: `dd-trace` alone
replaces 228 core-module slots on import, 115 of them in `fs`, while touching
no built-in prototype at all.

### Verifying the barrier is itself unreliable

A defensive maintainer might respond by checking, at load, that a barrier method is
the native function they tested against, either by capturing a private reference to it or by
testing whether it reports as native code.
Neither recourse is sound in these environments.
Capturing a reference early does not help against a replacement that has already
happened, and `core-js` and its kind patch at import, before a dependent
guard's own module is evaluated.
And the primitive one would reach for to tell a native function from a
replacement, `Function.prototype.toString`, whose output distinguishes
`[native code]` from an ordinary function body, is itself among the methods
the ecosystem replaces.
`core-js` overrides `Function.prototype.toString` at import in the same
quarter of server applications, and the browser arm found it modified on 97 of the
top-1000 sites.
The tool one would use to detect tampering has, in these environments, already been
tampered with.

### Scope

The two environments fail the maintainer differently, but to the same end.
In the browser, benign modification of the guard surface is pervasive, so a
guard-defeating override cannot be told apart from the polyfills around it: the
barrier's integrity is undetectable by *target*.
Server-side the guard surface is quiet, but its integrity rests on the age of the
methods a fix happens to use and cannot be checked from within the process, because
the primitive that would check it is itself replaced: undetectable by
*introspection*.
Either way, the maintainer cannot, from where they stand, establish that the barrier
they wrote is the barrier that runs. Whether a defense holds is a property of the
execution environment, not of the artifact.

### Limitations of the ecosystem measurement

The `awesome-selfhosted` catalogue is externally curated, so its denominator is not self-selected, but it is product-shaped and under-represents commercial monitoring (`dd-trace` reaches 1.4% of production closures, `newrelic` 0.7%); the prevalence percentages therefore characterize this population, whereas the dynamic result (that `core-js` skips the guard methods) is a property of the library and runtime rather than of the sample.
Static reachability counts presence in a closure, not execution, and the gap is large: 21 of the 30 modifiers change nothing when loaded in isolation.
Our dynamic measurement also covers Node.js only; the guard-surface null should hold on Deno and Bun, whose classic guard methods are equally ancient, but which *other* built-ins each replaces remains unmeasured.
