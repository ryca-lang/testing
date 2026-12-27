# testing

Checks that your Ryca code does what you expect, and tells you when it
stops.

```
ryca add testing
```

Put your checks in a file whose name ends in `_test.ry`:

```
use { test, expect } from "testing"
use { total } from "./shop.ry"

let cart = [{ price: 10, count: 2 }, { price: 5, count: 1 }]

test("adds up the cart", () => expect(total(cart)).equals(25))

test("refuses a discount over 100", () => {
    expect(() => total(cart, 150)).fails("discount")
})
```

Then run them all:

```
ryca test
```

`ryca test shop_test.ry` runs one file, and so does `ryca run
shop_test.ry`. Each ends as failed when a check did, so it works in GitHub
Actions and the like.

It needs Ryca 0.6 or newer.

## The checks

| Check | Passes when |
|---|---|
| `expect(a).equals(b)` | they are the same, looking inside lists and objects |
| `expect(a).notEquals(b)` | they are not |
| `expect(list).contains(b)` | the list has `b` in it. Also a part of a text, or a key of an object |
| `expect(n).isNear(m)` | they are within 0.000001 of each other, or `isNear(m, 0.5)` within 0.5 |
| `expect(() => ...).fails()` | running it is an error. `fails("taken")` needs that to be in the message |

A test stops at its first check that does not pass, and the next test runs
as usual. A test can `await`.

## Working on this package

`ryca test` runs its own tests.
