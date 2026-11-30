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

## The view list could be dragged or restored as a sliver (fixed)

`RDNestedSourceView` and `RDNestedOutlineView` set no minimum width on the
view list container, so `RBSplitSubview` used its default of 1 point. A
drag could leave the list a few points wide without collapsing it. Both
`lemuria.outlineView.width.<window>` and `RBSplitView V <window>` saved
that width, and restore applied it unchecked. `expandViewList` expanded a
collapsed list to at least 25 points. The only drag handle is in the list's
bottom bar, and the divider is a transparent 1-point image, so a collapsed
or narrow list could not be reopened without a bound toggle action.

The container now has a minimum of `RDNestedViewListMinimumWidth`. Saved
widths below it restore at `RDNestedViewListDefaultWidth`, layout is
adjusted after `restoreState:`, expanding uses at least the minimum, and
widths are not saved while collapsed or below the minimum. Atlantis
covers this in `SpawnListSidebarTests` and adds a Window menu item that
toggles the list.

## Source view dealloc released its ivars twice (fixed)

`RDNestedSourceView` inherits all of its instance variables from
`RDNestedOutlineView`, but its `dealloc` released each of them and then
called `[super dealloc]`, which released them again. Deallocating a source
view over-released the save key, view collection, tab view, outline and
scroll views, both split containers, and the bottom bar. Whether that
crashed depended on reuse of the freed memory; the Atlantis sidebar tests
crashed in `objc_release` under `-[RDNestedOutlineView dealloc]`. The
subclass `dealloc` is removed.

## Tab view reports its view list state inverted

`RDNestedTabView isViewListCollapsed` returns `YES` when the tab type is
`NSTopTabsBezelBorder`, which is the state `expandViewList` sets. A toggle
therefore expands a visible list and collapses a hidden one, so it never
changes anything. `RDNestedViewManager syncDisplayClass` uses this class
for the `tabbed` style, while `init` uses `RDNestedTabBarView` for the same
style. This finding is based on source inspection.

For a future fix, invert the check and confirm which class each code path
should use for `tabbed`.

## Split view panes painted over each other on macOS 14 and later (fixed)

On macOS 26, `RDNestedSourceView` and `RDNestedOutlineView` rendered as
the split view's light gray background only, with no view list. This
included a freshly created view at the default width with no saved
state, and the code before the view list minimum-width fix. While saved
state shrank the list to a sliver, the problem was not visible.

`RBSplitSubview drawRect:` fills its dirty rect with the split view's
background. Since the macOS 14 SDK, `NSView clipsToBounds` defaults to
`NO`, so that rect can extend past the subview. The content pane is drawn
after the view list, and its fill covered the list completely. Atlantis
confirmed this in hosted tests: rendering the list container alone was
correct, rendering the whole view was gray, and setting `clipsToBounds`
on the panes restored the list.

`RBSplitSubview` now sets `clipsToBounds` to `YES` in both initializers,
which also covers `RBSplitView`. Atlantis covers this in
`SpawnListSidebarTests.testSidebarDrawsAboveContentPane`, which fails
without the change.
