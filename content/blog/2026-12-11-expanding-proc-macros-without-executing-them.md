+++
title = "Expanding proc macros without executing them"
date = 2026-12-11
+++

> I might be rationalizing/misremembering things, but IIRC it’s exactly around adding proc macros that the thing began to feel unreasonably bulky. Expanding proc macros is slow as we are running real code, we can’t really do normal IDE cheats.

[(c) matklad](https://matklad.github.io/2026/08/21/rust-glancer.html)

...but what if I told you that we _can_ cheat? And that it _is_ possible to expand procedural macros without executing them?

You just have to be a bit mad. So...

Look at this bad boy (_don't try to understand it tho_):

```rust
macro_rules! input {
    attr($($args:tt)*) ($s:named_struct) => {
        ${when none { let [_] = args.entries((key = $ty:ty)) } { $s }}
        ${let [key] = args.entries((key = $ty:ty))
          let runtime = match args.entry(path, (crate = $path:path)) {
            ($path:path) => { $path };
            _ => { ::ajika };
        } {
        ${s.outer_attrs} ${s.vis} struct ${s.name} { key: ${key.ty} }
        impl ${s.name} {
            pub fn at(key: ${key.ty}) -> Self { unimplemented!() }
            pub fn forget_all(&self, update: &mut $runtime::InputUpdate) {}
            ${for f in s.fields let [] = f.options(input, (arc)) {
                pub fn ${f.name}<S: $runtime::Services>(&self, db: &$runtime::Db<'_, S>) -> $runtime::Result<${f.ty}> { unimplemented!() }
                pub fn ${concat(set_, ${f.name})}(&self, update: &mut $runtime::InputUpdate, value: ${f.ty}) -> $runtime::Result<()> { unimplemented!() }
            }}
            ${for f in s.fields let [_] = f.options(input, (arc)) {
                pub fn ${f.name}<S: $runtime::Services>(&self, db: &$runtime::Db<'_, S>) -> $runtime::Result<::std::sync::Arc<${f.ty}>> { unimplemented!() }
                pub fn ${concat(set_, ${f.name})}(&self, update: &mut $runtime::InputUpdate, value: impl ::core::convert::Into<::std::sync::Arc<${f.ty}>>) -> $runtime::Result<()> { unimplemented!() }
            }}
        }
        }}
    } reads {
        ${for key in args.entries((key = $ty:ty)) { note(${key.head}, key); }}
        ${let runtime = match args.entry(path, (crate = $path:path)) {
            ($path:path) => { $path };
            _ => { ::ajika };
        } let options = match args {
            _ => {
                (${args}),
                ${for f in s.fields for helper in f.attrs(#[input($($opts:tt)*)]) {
                    (${helper.opts}),
                }}
            };
        } for group in options.entries((($($opts:tt)*))) {
            ${for policy in group.opts.entries((durability = $value:path))
              let read = match policy.value {
                  (Low) => { expr($runtime::Durability::${policy.value}); };
                  (Medium) => { expr($runtime::Durability::${policy.value}); };
                  (High) => { expr($runtime::Durability::${policy.value}); note(${policy.value}, high); };
                  _ => { expr(${policy.value}); };
              } {
                note(${policy.head}, durability, $runtime::Durability);
                $read
            }}
            ${for init in group.opts.entries((initialize = $callback:path)) {
                note(${init.head}, initialize);
                expr(${init.callback});
            }}
        }}
    };
}
```

Horrific, right? I know, I know.

I'd assume that your question is "WTF is going on?". And if so, fasten your seatbelt, because we're going to do some weird things here.

## What does that mean for LSP

Why would you even care about proc macro execution in LSP, by the way?

In fact, you don't have to. LSP can work really well even without proc macros, so if you never tried it, I'd suggest giving it a go. You might be surprised, there is a good chance it'll be enough for your purposes.

_However_, without procedural macro execution, you can only index a _part_ of the codebase. Some structures won't know that they actually implement a derived trait, so methods won't appear in completions. Some structures might not exist, so type inference won't know what type to use (and thus LSP won't know which type to show to you).

It's all about how complete your analysis is. But!

Inside of LSP, we typically care a lot about, say, signature of generated function. We don't necessarily care about what is going on _inside_ of this generated function. Because inside of the editor we don't really see this expanded syntax. Thus, we only need the facts that can affect analysis in the code that we _see_ in the editor.

And we can use that to cheat. And as I explained in [one of the previous posts](https://rust-glancer.github.io/blog/why-lsp-is-hard/), creative cheating is the second nature of the LSP server.

But before we can cheat, we need just a bit of theory.

## To the solution

Normally, procedural macros are pretty expensive. They are compiled as a library that is loaded by the compiler during compilation, then the token stream is passed to the procedural macro using special stable bridge (because rust does not have stable ABI), where proc macro does... anything it wants, really. And then it normally returns updated token stream back to compiler, which then continues to do its work.

It is a "bulky" process indeed. And in case you ever been unhappy about procedural macros - it's not because the compiler is bad, a lot of effort was put into making things as efficient as possible. But a) you can optimize something only so far, and b) a large portion of proc macro efficiency lies on the proc macro author; if they choose to use `syn` with `full` feature enabled to do something super trivial, it will add a dependency capable of parsing entirety of Rust, which is not a very cheap thing to compile. And then this proc macro might be pretty slow itself, on top of that.

But anyways. The compile times are separate topic, we're building an LSP here. [Rust Glancer](https://github.com/rust-glancer/rust-glancer), if you're interested.

And in the LSP procedural macros become an even bigger problem, because you run compilation every so often, but LSP must ideally be responsive on each keystroke. Executing procedural macros in the LSP server is not a problem, thanks to abovementioned bridge, and rust-analyzer can do the same thing that Rust compiler does. The cost, unfortunately, is.

What do?

I had a wild idea [for quite some time](https://www.reddit.com/r/rust/s/zHo7w95LtB) now: create a superset of declarative macro language that would let me express procedural macros. It's not a completely novel idea, the Rust itself is moving in this direction:

- [RFC 3697: Declarative attribute macros](https://rust-lang.github.io/rfcs/3697-declarative-attribute-macros.html)
- [RFC 3698: Declarative derive macros](https://rust-lang.github.io/rfcs/3698-declarative-derive-macros.html)


*and, well, when applied to LSP, not only I had this idea. Here's continuation of the [blog](https://matklad.github.io/2026/08/21/rust-glancer.html) quoted at the beginning of this post:*

> *One potential approach here is to pull the Sorbet trick, where you don’t run meta programming at all, and instead have a plugin interface to “explain” the effects of what that would have done.*

Basically, you can extend the syntax so that declarative macros can express derive/attribute macros as well. Using example from the RFC:

```rust
macro_rules! main {
    attr() ($func:item) => { make_async_main!($func) };
    attr(threads = $threads:literal) ($func:item) => { make_async_main!($threads, $func) };
}

trait Answer { fn answer(&self) -> u32; }

macro_rules! Answer {
    // Simplified for this example
    derive() (struct $n:ident $_:tt) => {
        impl Answer for $n {
            fn answer(&self) -> u32 { 42 }
        }
    };
}
```

The benefit of LSP is that in most cases you don't really need the body. And `42` inside of the body above is not _required_. It could've just been `unimplemented!()`. With that insight, you can write declarative macros that would generate the _shape_ of what procedural macro would produce, without having to actually execute its logic. Such declarative macro would be much simpler and would typically run faster, because it is much more stupid.

Nonetheless, this poses some challenges, because RFCs are not really detailed. So we need to come up with some extra syntax.

### Introspection

Most of proc macros actually look inside the thing they're wrapping, so we need something like `$d:struct_or_enum` which would give us access to `d.all_fields`, which would give us access to, well, whatever fields (or variants) are inside of the thing under the macro. And then stuff like `f.attrs(#[from])` to check if field has an attribute or `f.ty` to get the field type.

And, obviously, a way to iterate over it. And then we can express a derive macro that would implement `From` for enums that have `#[from]` on variants. For the following code:

```rust
#[derive(Debug, thiserror::Error)]
enum LoadError {
    #[error("read failed")]
    Io(#[from] std::io::Error),
    #[error("bad text")]
    Text(#[source] std::str::Utf8Error),
}
```

we can write the following macro:

```rust
derive() ($d:struct_or_enum) => {
    ${for f in d.all_fields
      let [_] = f.parent.fields // Make sure that it has just one field
      let [_] = f.attrs(#[from]) // Check if we have `#[from]` attribute
      { // ...and if so, expand to this thing.
          impl ${d.impl_generics} ::core::convert::From<${f.ty}>
              for ${d.name}${d.type_generics} ${d.where_clause} {
              fn from(_: ${f.ty}) -> Self { unimplemented!() }
          }
      }}
};
```

### Reads

But just expanding is only half of the deal, because inside of the IDE we want to provide useful information for the user.

To do that, we also need to track _reads_: what does macro read from the output and where does it map.

Sometimes it's not required, because when we expand macros, we can track where each token goes, and so we can still show user where a token from the macro invocation should lead. In practice, it's not always the case. For example, in `#[tracing::instrument(skip(request))]` the `request` is present in input, but it wouldn't be mapped to anything in the output. Without reads, we would lose track of it.

Look at this beauty:

```
attr(skip($($p:ident),* $(,)?) $(, $($rest:tt)*)?) ($f:item) => { $f }
    reads { $(parameter($p);)* };
```

It would do nothing to the thing under the attribute macro, but it would still record parameters (via `parameter` extension) so that LSP knows what info it needs to show to the user.

### More information

And given the fact that we already have our little "plugin", we can even attach information that is not present in the macro itself, so it cannot be obtained by executing proc macro itself. For example, hover for key fields in the procedural macro, like `key` or `durability` in `#[ajika::input(key = CrateRef, durability = High)]`.

For that, we can just add metadata to the "plugin" stating that this key must have this documentation.

## Loading and applying

Each procedural macro crate might have a bunch of procedural macros. Together, they can form a "bundle", which would say how to interpret procedural macro invocations coming from the crate. For each procedural macro, we might have a dedicated file, and a manifest file with metadata, like this:

```toml
format = 1
id = "ajika_macros"
release = "0.2.1"
edition = "2024"

[descriptions]
key = "The Rust type that identifies an input. Pass a value of this type to `at` to get its handle."
durability = "Classifies how often this input changes. Use `Low`, `Medium`, `High`, or a callback that selects a durability from the value."
high = "For inputs that change rarely, such as compiler configuration."
initialize = "Supplies a value when this field is read and no value is available for the key. The callback receives `&Key` and `&dyn InputInit`."

[applies]
package = "ajika_macros"
source = "crates-io"
version = ">=0.2.1"

[[macros]]
kind = "attribute"
export = "input"
rules = "input.rge"

[[macros]]
kind = "attribute"
export = "interned"
rules = "interned.rge"
```

And then whenever your (well, my, at least for now) LSP meets a procedural macro, it can look up a bundle that supports appropriate version of this crate, take the macro expander from it, and apply them using _slightly enhanced_ declarative macro expander that already exists there.

Simple as that!

## But boy it is ugly

Note that I did not structure this as a tutorial of the language. I understand that as a language it's rather horrific.
The language specification (kind of) [exists](https://github.com/rust-glancer/proc-macro-registry/blob/main/docs/language.md), but I have no illusion that people would write it by hand.

LLMs are really good at understanding obscure stuff, so if you ask an agent to write such a plugin, it will happily do so (but please [be responsible](https://rust-glancer.github.io/blog/hello-world/#llm-use)). The subsystem also supports two kinds of tests (expansion tests to check that code expands to expected outcome, and full-fledged LSP tests to check that after indexing LSP provides proper results after expansion), which makes it easy for LLMs to verify their own work. And if LLMs are good at something, it's creating simplified copies of something that already exists, so `¯\_(ツ)_/¯`

I'm not a language designer, so I'm fully self-aware that it might be pretty stupid and that it has horrible UX.

At the same time, I'm pragmatic, and I care about the end result for _users_. To me personally, proc macros were always one of the biggest issues with rust-analyzer because of both speed _and_ the fact that it invites untrusted code execution (which is ironic, given that I use LLMs, but let the old man yell at clouds out of habit). 

Having a solution to this problem, even if it's ugly under the hood, is enough to me to justify this approach.

_that said!_ If you have suggestions on how to improve the language or the system in general: I'm all ears. Would be happy to make things better.

## Elephant in the room

But Igor, I hear you say, not every procedural macro just expands. A lot of them do something shady, like reading filesystem or even network. Like `sqlx`, for example.

And this is true. But I thought about this as well.

The amount of crates that do that is not so big, especially popular ones, so for that we can implement special handlers built-in to the LSP. LSP itself can recognize supported `sqlx` version and do the magic for you (well, assuming that you ran `cargo sqlx prepare` and `sqlx` files exist already). Or `prest`. Or anything else. This approach already works in Rust Glancer, even though initially I plan to support a small set of plugins only, since it does bring a bunch of unneeded deps to the project. And this approach generalizes really well, so if this idea will gain traction, it is possible to extend this approach to real plugins that Rust Glancer will load to power your macro.

_However_ based on what I seen, even for such macros you usually can generate pretty good approximation of support with just the declarative language described above, that will be good enough. Not perfect, but good enough.

And if you need the full real proc macro support, we already have rust-analyzer :)

## A bigger elephant in the room

But Igor, I hear you say, even if it _does_ work somehow, there are thousands of procedural macros, who's going to write all of them? Do you expect people to go and contribute?

Well, as I said, you need to be a bit mad for this endeavour.

Once the language was implemented, including _especially_ the capabilities for testing the code, I analyzed the crates.io registry and choose 3350 crates that did have some adoption. From these, I choose 120 tier-1 crates that have _massive_ adoption, and the rest got tier-2 status. 

And then I ran a bunch of agents for a while and ended up with 8392 expander files (many crates define multiple macros, and some crates have support for several versions). All crates were processed by sol 6.2 xhigh agents, so the baseline quality should be decent, and tier-1 crates had another passes of cross-review to improve quality + got dedicated LSP test coverage to ensure that they work really well.

As I stated above, LLMs are really good at looking at things and making simplified copies of this. So, in a way, this was a perfect match. Clankers gonna clank!

Obviously I did not verify _every_ macro, but the ones I verified worked well. And yeah, I thought about maintenance, and it should be bearable too.

## What next

All of this is going to become available in the next release of [Rust Glancer](https://github.com/rust-glancer/rust-glancer), hopefully next week. As usual, the best way to support if you like the project is to [star the repo](https://github.com/rust-glancer/rust-glancer) (but only if you like it!) and/or [follow me on twitter](https://x.com/popzxc_is_me). Ugh, and go check out [Ajika](@/blog/2026-11-06-persistent-incrementality-in-rust.md) if you haven't already.

And as for this post... I just wanted to share that sometimes stupid, unfeasible, unrealistic ideas worth pursuing if you're stubborn enough. What matters is whether you have fun doing it. I sure did.

## P.S. These damn LLMs

Funnily: this is a prime examples of the fact that Rust Glancer is not vibe coded. Even the most advanced models had really big troubles with developing this feature. Think about it:
- There is no reference material to copy from
- The goal is to be incomplete by design, and the definition is fuzzy
- The criterion of "good feel" is the user experience, a concept unknown to LLMs.

As a result, the "ideas" LLMs had were, ugh, _not good_, and the implementation tended to optimize for wrong things. To LLM expanded tokens is a perfectly natural and understandable thing. Like, the macro invocation runs, it expands to tokens, all good and nice. What is missing here is the fact that the _user_ cannot see the expanded tokens, they still see the original code in the editor, and the functionality needs to be optimized for the _user_. So, even if the written tokens disappear after expansion, we _still_ need to support, say, meaningful hover for them.

Most of time working on this was consumed by actually coming up with designs, prioritizing what's important, and explaining-explaining-explaining that no, the fact that this procedural macro can work on unions is not very important, but the fact that hover disappeared on the field type _is_ important, yes, even though it is no longer present in the output.

But in the end, I'm really happy with the results.
