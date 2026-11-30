# Discovered Lemuria bugs

## Chained list item moves narrow the source index

`RDChainedListView` implements `moveItem:toPosition:` in
`Chained List System/RDChainedListView.m`. It stores the result of
`indexOfObject:` in an `int`, then uses it as an unsigned index in
`exchangeObjectAtIndex:withObjectAtIndex:`. A source of `INT_MAX + 1`
and a destination of `INT_MAX` can send an out-of-range source to the
array even though the destination fits the public API. The same failure
was reproduced with synthetic indexes in Atlantis's analogous event
model code. The Lemuria finding is based on source inspection.

For a future fix, audit the position types through move and relayout,
including callers and the public selector's argument type. Verify
ordinary moves and synthetic indexes around `INT_MAX`, and confirm
that the exchange and relayout use the expected positions.

## Chained list position lookup truncates indexes and the missing sentinel

`RDChainedListView` declares `positionOfItem:` as returning `unsigned`,
but returns the `NSUInteger` from `NSArray indexOfObject:` directly.
On 64-bit builds an absent item therefore returns `UINT_MAX`, while
callers comparing with Foundation's `NSNotFound` miss the sentinel.
A real position above `UINT_MAX` can also alias a lower position. The
original Atlantis Event Editor removal handlers compared this return
value with `NSNotFound` before using it as an array index. The editor now
checks `UINT_MAX` and validates the index against the model array.
The Atlantis collected-conditions editor applies the same guard.

For a future fix, audit callers and the public return type together.
Cover an absent item, normal positions, and synthetic wide positions.

`relayoutFromItem:` has a related path. It stores the lookup in an
`int`, compares that value with `NSNotFound`, and calls
`relayoutFromPosition:` with `-1` for an absent item. That callee sets
`_rdInLayout` before validating the position, so the early return leaves
the flag set. Include the relayout lookup and the flag's state on rejected
positions in the follow-up.

## Tab collections truncate the missing sentinel for placeholders (fixed)

`RDNestedTabBarView` and `RDNestedTabView` implement
`collection:hasUpdatedAddingView:`. Both stored the result of
`indexOfObject:` on `realViewsFlattened` in an `int`. A placeholder
added by `RDNestedViewCache populatePath:` has no view, so it is never
in the flattened list and the lookup returns `NSNotFound`. Truncated to
`int`, that became `-1`, passed the `!= NSNotFound` guard, and
`insertTabViewItem:atIndex:` threw an `NSRangeException`.

Atlantis reached this path when world output created a capture spawn
whose parent path was not yet in the collection. The exception was
raised inside the stream callback that handles world output, which
lined up with hangs and autorelease-pool crashes in the app.

Both lookups now use `NSUInteger`. Atlantis covers the path with the
hosted test
`RDAtlantisSpawnTests.testWorldOutputCreatesCaptureSpawnUnderPlaceholderPath`,
which fails with the original `int` lookups.
