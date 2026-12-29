+++
title = "Blood Components"

[taxonomies]
tags = ["blood", "wasm"]
+++
The [Blood programming language](https://blood-lang.org) was published a week ago. Its first release already supported compiling to **WASM** so I immediately wanted to make it work with [Golem](https://golem.cloud). A lot of the language's features map nicely to Golem's features, and I am quite excited to have this new, fast language among the set of supported languages for writing applications with durable actors running on Golem. The first version of the [Blood Golem SDK](https://golemcloud.github.io/blood-golem/) was working about half a day later - it covers almost everything that our officially supported languages can do.

## The hacks

The truth is that the **foundation** of this first version of blood-golem is quite hacky, as its [documentation page also explains](https://golemcloud.github.io/blood-golem/reference/temporary-parts.html).

The current official blood compiler can emit **core WASM modules** and every call to a WASM import is blocking. 

On the other hand, Golem is built on the latest version of the [WASM Component Model](https://component-model.bytecodealliance.org). Golem apps are WASM **components** - self-describing their imports and exports in a high level typed interface definition that includes **async** functions, futures and streams in their signatures.

This initial blood-golem version worked around this difference with a forked `wit-bindgen` version that generated direct low-level core wasm bindings for all the wasi-p3 interfaces of Golem, used `wasm-tools` to convert blood's emitted WASM module into a WASM component, and then used binaryen's `asyncify` to rewrite the blocking code in a way that async somewhat works.

The result **works** - but it is definitely not how I wish this amazing new language would support the world of WASM components!

## Real support

So I forked `blood` and made some changes to make this nicer, with the hope that eventually this can be upstreamed, or at least inspire the official version of the compiler. 

The forked Blood compiler implements support for WASI (the WebAssembly System Interface) and the Component Model on three distinct levels:

### Better support for core WASM modules and WASI-P1

This is an extension of blood's existing capabilities. The output is still a WASM module but everything that can be implemented on the WASI-P1 interface in the standard library is implemented, and it is easier to add custom WASM imports in the code.

The following standard library services are provided by WASI:

- `Stdio`
- `Env`
- `args`
- `Fs`
- `Clock`
- `Random`
- `Poll`

The `@wasm_import` and `@wasm_export` directives can bind functions to core WASM exports and imports:

```blood
// Custom core Wasm host import + export
namespace host_math;

// Importing a `log_i32` function provided by the host
@target(os: "wasm")
priv shareable extern service HostLog {
    @wasm_import("env", "log_i32")
    fn log(value: i32);
}

// Exporting an add_and_log function to be called by the host
@wasm_export("add_and_log")
pub fn add_and_log(a: i32, b: i32) -> i32 {
    let sum = a + b
    
    // Calling the import (conditionally)
    if std.os.wasm_env() is .WasiP1 {
        provide { HostLog } { HostLog.log(sum) }
    }
    sum
}
```

We can compile a standalone WebAssembly file depending on the `wasi-p1` CLI interfaces with:

```sh
blood build app.main --target wasm32-wasip1 -o app-p1.wasm
```

Or we can create a custom wasm module that has no `main` entrypoint and only exports its `@wasm_export`s:

```sh
blood build host_math.add_and_log --target wasm32-wasip1 --emit cdylib -o math.wasm
```

### Component Model and WASI-P2 support

When selecting the `wasm32-wasip2` compilation target, the final result is no longer a WASM module but a WASM **component**, and imports and exports are defined on the higher level of WIT interfaces. WIT interfaces map to services and every WIT type maps to the proper high-level Blood type. The standard library is implemented on top of the latest (0.2.6) WASI-P2 interfaces, including sockets and HTTP.

This means in addition to the previously mentioned standard library services, the following services are also implemented via `wasi-p2` imports:
-  TCP/UDP `Net`
-  `Dns`
-  `http.Client`

For example, the following code uses the `wasi-http` and other `wasi-p2` interfaces when compiled to a WASM component:

```blood
namespace fetch_demo;

pub fn main() -> u8 needs { std.sys.Stdio } {
    provide { http.Client.WasiP2 } {
        try {
            let req = http.ClientRequest.get("https://example.com/")
            let resp = http.Client.execute(req)?
            let _ = try std.sys.Stdio.write_out("status=${resp.status} bytes=${resp.body.len()}\n")
            0u8
        } catch {
            e => {
                std.sys.Stdio.eprintln("http error: $e")
                1u8
            }
        }
    }
}
```

The following command builds a WASM **component** implementing the `wasi:cli/command@0.2.6` world:

```sh
blood build fetch_demo.main --target wasm32-wasip2 -o fetch.wasm
```

The Blood compiler now has two different ways to work with WIT interfaces, and they work together seamlessly.

#### Code-first components

By simply annotating services and layers, they become exported/imported Component Model interfaces. The compiler automatically defines their WIT contracts, and emits a WASM component that is consumable by any other tool or language supporting WebAssembly components.

Services annotated with `@component_import("ns:pkg/iface@ver")` or `@component_export("ns:pkg/iface@ver")` become imported and exported interfaces in the component model. A `@component_export` on a **layer** implementing an exported **service** exports that implementation through the component boundary.

A `linear struct` annotated with `@component_resource("ns:pkg/iface@ver")` becomes an imported WIT **resource** and similarly, an annotated `struct` becomes an exported WIT resource. 

Some extra annotations such as `@wit(name: "...")`, `@wit(constructor)`, `@wit(flags)` and `@wit(async)` (in `wasi-p3` only) make it possible to map every WIT feature to blood constructs.

Data types, including complex ones like structs and enums, map naturally to their WIT counterpart. If a method has a `fails { E }` in its type signature, the WIT signature will contain a `result<..., E>` result type.

The following example defines an **exported counter resource** in blood, without any hand-written WIT:

```blood
namespace counter_provider;

@component_resource("demo:res/counters@0.1.0")
pub struct Counter {
    pub value: u32
    pub label: str
}

pub struct CounterError {
    pub message: str
}

@component_export("demo:res/counters@0.1.0", resource: Counter)
pub service CounterApi {
    @wit(constructor)
    fn new(init: u32, label: str) -> Counter
    
    fn try_new(init: u32, label: str) -> Counter fails { CounterError }
    
    fn inc(mut c: Counter, by: u32) -> u32
    
    fn absorb(mut c: Counter, move other: Counter) -> u32
    
    @wit(name: "format-counter")
    fn describe(c: Counter) -> str
}

@component_export
pub layer MyCounter: CounterApi {
    fn new(init: u32, label: str) -> Counter {
        Counter { value: init, label: label.clone() }
    }
    
    fn try_new(init: u32, label: str) -> Counter fails { CounterError } {
        if label == "" { fail CounterError { message: "empty label" } }
        Counter { value: init, label: label.clone() }
    }
    
    fn inc(mut c: Counter, by: u32) -> u32 {
        c.value = c.value + by
        c.value
    }
    
    fn absorb(mut c: Counter, move other: Counter) -> u32 {
        c.value = c.value + other.value
        c.value
    }
    
    fn describe(c: Counter) -> str {
        "${c.label}=${c.value}"
    }
}
```

The WIT specs can be emitted by the compiler if needed (although tools like `wasm-tools` can also extract it from the generated component itself):

```sh
blood build counter_provider --target wasm32-wasip2 --emit component --emit-wit counters.wit -o counter-provider.wasm
```

#### External WIT specifications

Sometimes we already have a WIT specification, or a WASM component that you want to interface with. In this case the compiler can be pointed to these specifications, and it generates the proper high-level typed binding code automatically from them.

In the `package.blood` file, we can declaratively point to a WIT root (or WASM component) and the compiler will generate the same service/layer bindings that it would do with the code-first component import and export annotations. The resolved WIT world coming from the `package.blood` lists and the one defined in code get merged into a single resolved WIT world of the blood component.

For example, we may have a WIT file defining an exported `echo` function:

```wit
// app/wit/world.wit
package demo:app@0.1.0;

interface api {
    echo: func(msg: string) -> string;
}

world svc {
    export api;
}
```

and a `package.blood` referring to this:

```blood
// app/package.blood
Package {
    name: "hybrid_svc",
    version: "0.1.0",
    wit: [Wit { path: "wit", world: "svc", ns: "svc.wit" }],
}
```

Then we can implement this `echo` function directly by writing a **layer**, and add additional code-first defined exports as well:

```blood
// app/main.blood
namespace hybrid_svc;

// 1. Implement the external WIT-First export
@component_export
pub layer MyApi: svc.wit.Api {
    fn echo(msg: str) -> str { "echo:${msg}" }
}

// 2. Add an extra Code-First export not in world.wit
@component_export("demo:admin/health@0.1.0")
pub service Health {
    @wit(name: "check-now")
    fn check_status() -> i64
}

// 3. Use std.sys.Clock naturally — auto-wired AND auto-merged into the component world!
@component_export
pub layer MyHealth: Health needs { std.sys.Clock } {
    fn check_status() -> i64 {
        std.sys.Clock.wall().ns
    }
}
```

The resulting component will export both `demo:app/api@0.1.0` and `demo:admin/health@0.1.0`, as well as import some WASI interfaces used by the standard library of blood.

### WASI-P3 support with async, futures and streams

The latest version of the WASI interfaces and the Component Model itself support declaring functions as `async`, and define two new types that can be used in the type signatures: `future<>` and `stream<>`. Both the standard interfaces of WASI, and our Golem interfaces take advantage of these features now.

So selecting the `wasm32-wasip3` target in blood enables support for these features on the Component Model level, and uses the new, 0.3 version of the WASI interfaces for implementing the standard library (including the new, streaming `wasi-http` interface that is bound to the standard http client of blood).

Instead of introducing colored async/await to blood, we rely on Blood's upstream suspension analysis to detect code that suspends on async WASI P3 calls to get them compiled to a stackless continuation state machine, using the WASI P3 async primitives. 

Functions marked with `@wit(async)` are exported as async WIT functions.

For example the following snippet implements an async `consume` function, that takes a `stream<u8>` and a `future<string>` parameters on the exported component-model interface:

```blood
// cons/main.blood
namespace stream_consumer;

@component_export("demo:pipe/worker@0.1.0")
pub service Worker {
    @wit(async)
    fn consume(move data: std.wasm.p3.ByteStreamReader, move note: std.wasm.p3.FutureReader<str>) -> str
}

@component_export
pub layer LiveWorker: Worker {
    fn consume(move data: std.wasm.p3.ByteStreamReader, move note: std.wasm.p3.FutureReader<str>) -> str {
        let bytes = data.read_all()
        let body = (try std.text.from_utf8_slice(bytes[..])).ok() ?? ""
        let tag = std.wasm.p3.string_future_read(move note) ?? "missing"
        "${tag}:${body}"
    }
}
```

## What's next?

The fork is in [https://github.com/vigoo/blood](https://github.com/vigoo/blood) and the changes are in a [pull request](https://github.com/vigoo/blood/pull/1). If this becomes part of the official Blood compiler, the whole ecosystem using server-side WASM for sandboxing, durable execution and more could use blood as a first-class language. Golem would definitely have it as a built-in option.



