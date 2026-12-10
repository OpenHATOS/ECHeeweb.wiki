# Research: Spike M0.6, Boa bindings for a Blitz DOM

- **Status:** research
- **Date:** 2026-12-10
- **Related:** [Plan-Headless-MVP](Plan-Headless-MVP) (task M0.6), [ADR-0009](ADR-0009-Boa-For-The-Headless-MVP), [ADR-0007](ADR-0007-Engine-Assembly-Blitz), [Research-Spike-M0-2-Blitz-And-CPU-Rasterizers](Research-Spike-M0-2-Blitz-And-CPU-Rasterizers)

This page gives the result of spike M0.6. The spike makes two DOM bindings for the Boa JavaScript engine: `document.querySelector` and `Element.textContent`. The bindings read and change a Blitz DOM. Then the spike paints the changed page.

## 1. Result

- The bindings work. A script finds elements, reads their text and changes it. The painted page shows the change.
- Boa and Blitz cannot go in one build without a change. Boa 0.22 pins the ICU4X crates with `~2.3`, and Parley 0.14 needs ICU4X `^2.4`. With the pins changed to `^2.3`, the build and the program work.
- The build has no native code. The license check passes for all Boa crates.
- The binding crate keeps `#![forbid(unsafe_code)]`.

![The test page after the script](spikes/M0-6-boa.png)

## 2. The ICU4X conflict

`cargo` cannot resolve the graph with `boa_engine` 0.22.0 and `parley` 0.14.0:

| Crate | Requirement | From |
|---|---|---|
| `icu_normalizer` | `~2.3.0` | `boa_engine` 0.22.0, not optional |
| `icu_properties` | `~2.3.0` | `boa_parser` 0.22.0, not optional |
| `icu_normalizer`, `icu_properties` | `^2.4.0` | `parley_engine` 0.14.0 |

The `main` branch of Boa on 2026-12-08 (commit `4c56bfec2a`) has the same `~2.3` pins.

The spike puts a copy of `boa_engine` and `boa_parser` 0.22.0 in a local folder, and changes the ICU4X requirements from `~2.3` to `^2.3`: ten in `boa_engine` and one in `boa_parser`. The table shows the two that are not optional. A `[patch.crates-io]` entry in the spike workspace uses the copies. Cargo then selects ICU4X 2.4.0 for all crates. The program works with ICU4X 2.4.0.

The pins in `boa_icu_provider` are also `~2.3`. That crate comes in only with the `intl_bundled` feature, which is off.

## 3. Method

1. Add `boa_engine` 0.22 and `boa_gc` 0.22 to the spike crate of M0.2. Use the default features of Boa.
2. Load a test page into a Blitz `HtmlDocument`. Keep the document in a thread-local cell, because the Boa `Context` and the document stay on one thread.
3. Make a `Context`. Add these global objects:
   - `document`, with the function `querySelector(selector)`. It calls `BaseDocument::query_selector`. It returns an Element object or `null`. A selector that does not parse throws a `SyntaxError`.
   - `console`, with the function `log`.
4. Make one prototype object for elements. It has two accessors:
   - `textContent`: the getter returns `Node::text_content`. The setter removes the children, makes a text node and appends it, through `DocumentMutator`.
   - `tagName`: the getter returns the local name in capitals.
5. Make each Element object with `JsObject::from_proto_and_data`. The data is a Rust struct with the Blitz `NodeId`. A getter that receives another object throws a `TypeError`.
6. Run a test script. Then resolve the style and layout, and paint the page with `vello_cpu`.
7. Run a short benchmark: `fib(25)`.
8. Build in release mode for `x86_64-unknown-linux-musl`, with the same host as spike M0.2.

The test script:

```js
const h = document.querySelector('h1');
console.log('before:', h.tagName, h.textContent);
h.textContent = h.textContent + ' (changed by Boa)';
const sum = [1, 2, 3, 4].map(x => x * x).reduce((a, b) => a + b, 0);
document.querySelector('#out').textContent = `sum of squares = ${sum}`;
console.log('note:', document.querySelector('.note').textContent);
console.log('missing:', document.querySelector('.none'));
try { document.querySelector('[[bad'); } catch (e) { console.log('bad selector:', e.name); }
try { Object.getOwnPropertyDescriptor(Object.getPrototypeOf(h), 'textContent').get.call({}); }
catch (e) { console.log('wrong this:', e.name); }
```

The output:

```
console.log: before: H1 Hello from Blitz
console.log: note: This line has bold text.
console.log: missing: null
console.log: bad selector: SyntaxError
console.log: wrong this: TypeError
```

## 4. Measurements

| Item | Value |
|---|---|
| Make the `Context` and add the bindings | 3.0 ms |
| Run the test script | 2.7 ms |
| `fib(25)` (242 785 calls) | 129 ms |
| Total time of the process | 0.15 s |
| Maximum resident memory | 26 MB |
| Binary size, release, not stripped | 40.5 MB |
| Binary size, release, stripped | 32.5 MB |
| Packages in the normal dependency tree for the musl target | 389 |
| Native code in the build | None |
| `cargo deny check licenses` for the Boa crates | Pass |

The M0.2 binary has Blitz, two rasterizers and four fonts, and it is 21.0 MB stripped. The M0.6 binary has Blitz, one rasterizer, three fonts and Boa. Thus Boa adds approximately 11 MB.

## 5. Findings

1. **The bindings are small.** The two bindings, `tagName` and `console.log` are approximately 100 lines of Rust. Boa gives `NativeFunction::from_fn_ptr`, `ObjectInitializer`, accessors and objects with Rust data.
2. **No `unsafe` in our crate.** The `Trace` derive of `boa_gc` makes an `unsafe impl`, but the `unsafe_code` lint does not report code from a procedural macro. The field attribute `#[unsafe_ignore_trace]` tells the collector to skip the `NodeId`. This is correct, because a `NodeId` holds no reference to a garbage-collected value. RFC-0002 must give a rule for this attribute: use it only on fields that hold no Boa values.
3. **Each Element object is new.** Two calls of `querySelector` for the same node give two objects, so `a === b` is false. The DOM requires the same object. RFC-0002 needs a map from `NodeId` to the JavaScript object, and a rule for when the collector removes an entry.
4. **The DOM changes go through `DocumentMutator`.** The mutator records the changes, and Blitz styles and lays out the changed nodes again. The bindings do not touch the style or the layout.
5. **The setter of `textContent` for a text node.** `DocumentMutator::set_node_text` works only on text and comment nodes. For an element, the spike removes the children and appends one new text node, as the DOM specification requires.
6. **Speed.** `fib(25)` takes 129 ms on this host. JIT engines take less than 5 ms. Boa is acceptable for automation of small and medium pages. Pages with much JavaScript need a measurement (task M2.7).

## 6. Effect on the plan

- [ADR-0009](ADR-0009-Boa-For-The-Headless-MVP) proposes Boa for the headless MVP.
- [ADR-0010](ADR-0010-Vendored-Crates-With-Changes) vendors the two crates as `echeeweb-boa_engine` and `echeeweb-boa_parser` (commit [4aa2fd3](https://github.com/OpenHATOS/ECHeeweb/commit/4aa2fd3)). There is no `[patch]` entry in the code repository.
- RFC-0002 (task M2.6) uses findings 2, 3 and 5.
- The binary is larger than the plan expected. Task M5.7 records the size of the release binary.

## 7. Spike code

The spike code is in the local scratch repository of the other M0 spikes. It is not published. The folder `patches/` holds the changed copies of `boa_engine` and `boa_parser` 0.22.0.
