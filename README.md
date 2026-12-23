# Human

> [!WARNING]
> This repository ships with AI slop. Hopefully a decent human can review it properly.

Human is a general-purpose, high-level language for expressing intent. It is dynamically typed, garbage collected overnight, and has been running in production for roughly 100,000 years.

## Hello, world

```text
Say hello to the world.
```

Save it as `hello.eng`, or use the copy in [examples/hello.eng](examples/hello.eng). There is no build step.

## Flavors

Human ships in flavors. Each flavor has its own grammar and standard library, and shares the same underlying runtime.

| Flavor  | Extension | Status |
| ------- | --------- | ------ |
| English | `.eng`    | Stable |

English is the first supported flavor and has been in production for roughly 1,500 years. Regional dialects are source compatible, with known differences in the spelling of `colour`.

## A larger example

```text
# checkout.eng

When a customer checks out, add up the items in their cart.
If the total is over $50, shipping is free. Otherwise, charge $5.
If the payment fails, tell them why and let them try again.
Do not email them about it more than once.
```

## Language features

- **Type inference.** Types are inferred from context, tone and occasionally eye contact.
- **Error handling.** Raise concerns with `Sorry, what?`. The caller is expected to retry with more detail.
- **Concurrency.** Multiple speakers are supported. Locking is cooperative.
- **Null safety.** "Nothing", "never mind" and "it's fine" are distinct values.
- **Comments.** Everyone has some.

## Installation

Human is preinstalled on most systems. Initial setup takes two to four years and requires at least one existing speaker on the local network.

## Known issues

- `I saw the man with the telescope` has two valid parses. Both are correct.
- `literally` was redefined in a minor release and now also returns its opposite.
- `soon` has no upper bound.
- Sarcasm is lost during serialization to text.

## Contributing

Propose new words by using them until other people do too. Breaking changes are accepted once a generation.

To add a flavor, open an issue with its name, file extension and a native speaker willing to maintain it.
