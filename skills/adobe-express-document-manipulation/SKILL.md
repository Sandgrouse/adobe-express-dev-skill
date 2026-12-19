---
name: adobe-express-document-manipulation
description: Create and modify document content in Adobe Express add-ons using Document SDK with Large Document Support-safe patterns (visitPages, keepContentActiveDuringAsync, ActivePageNode). Use when planning document operations, inserting shapes/text/media, sequencing sandbox commands, or troubleshooting document edits and stale node references.
---

# Adobe Express Document Manipulation Skill

This skill guides you in planning and executing document operations in the document sandbox, from simple text insertion to complex multi-element layouts.

## When to Use This Skill

- Planning what content to insert (shapes, text, images, audio, video)
- Sequencing multiple document operations safely
- Understanding Document SDK APIs and type signatures
- Designing insertion workflows triggered from UI actions
- Troubleshooting document operation failures

## Quick Start

### Common Document Operations

All operations run in document sandbox using Document SDK:

**Text insertion**:
- Query: "How do I create text with custom font size and color?"
- Relevant: `text.createText()`, `editor.context.insertionParent`

**Shape insertion**:
- Query: "Create a filled rectangle at specific position"
- Relevant: `editor.createRectangle()`, dimension and fill APIs

**Image insertion** (from iframe runtime):
- Query: "Insert image blob into current page"
- Relevant: `addOnUISdk.app.document.addImage(blob)`

**Audio/Video insertion** (from iframe runtime):
- Query: "How do I add audio or video to the document?"
- Relevant: `addAudio()` (title mandatory), `addVideo()` (title optional)

### Sequence Operations Safely

1. **Identify insertion parent**: Are you adding to current page or current selection?
2. **Plan async operations**: Fetch resources before document edits
3. **Handle errors**: Wrap in try-catch, provide user feedback
4. **Test ordering**: Some operations depend on prior state

### Query Official MCP for Details

When implementing, ask MCP:
- "What's the current signature for `editor.createRectangle()`?"
- "What properties does `RectangleNode` expose?"
- "What's the type of `editor.context.insertionParent`?"

## Document Operation Patterns

### Insert Text

1. Get insertion context: `editor.context.insertionParent`
2. Create text node with `text.createText()`
3. Set properties (fontSize, fill, transform, etc.)
4. Append to parent with `children.append()`

### Insert Shape

1. Create shape with `editor.createRectangle()` (or other shape)
2. Set dimensions and position
3. Set fill and stroke properties
4. Append to parent

### Insert Media

1. (From iframe) Fetch blob from URL or user input
2. Call `addOnUISdk.app.document.addImage/Audio/Video(blob, options)`
3. For audio: title is mandatory
4. For video: title is optional

### Preserving Transforms During Media Replacement
Calling `node.replaceMedia()` on a `MediaContainerNode` resets the container's rotation angle and bounding translation in Adobe Express. Always snapshot and restore:

```js
// 1. Snapshot transforms before replacement
const savedRotation = node.rotationInParent ?? 0;
const savedTranslation = { x: node.translation.x, y: node.translation.y };
const centerPt = node.centerPointLocal ?? {
    x: (node.width || node.boundsLocal?.width || 100) / 2,
    y: (node.height || node.boundsLocal?.height || 100) / 2
};

// 2. Perform media replacement
node.replaceMedia(bitmapImage);

// 3. Re-apply translation and rotation
node.translation = savedTranslation;
if (savedRotation !== 0 && typeof node.setRotationInParent === 'function') {
    node.setRotationInParent(savedRotation, centerPt);
}
```

### Spatial Math for Rotating Objects Around Center
In Adobe Express Document SDK, `node.translation` defines the top-left corner $(T_x, T_y)$, while `node.setRotationInParent(angle, centerPt)` rotates about local center coordinates $(lcx, lcy)$. To prevent element drift / walking when rotating in custom UI overlays:

```js
// Document spatial center from top-left:
function getDocCenter(tx, ty, lcx, lcy, rotDeg) {
    const rad = (rotDeg * Math.PI) / 180;
    return {
        x: tx + lcx * Math.cos(rad) - lcy * Math.sin(rad),
        y: ty + lcx * Math.sin(rad) + lcy * Math.cos(rad)
    };
}

// Top-left translation required for target angle from invariant document center:
function getDocTopLeft(cx, cy, lcx, lcy, rotDeg) {
    const rad = (rotDeg * Math.PI) / 180;
    return {
        x: cx - (lcx * Math.cos(rad) - lcy * Math.sin(rad)),
        y: cy - (lcx * Math.sin(rad) + lcy * Math.cos(rad))
    };
}
```

### Decoupling Spatial Interaction from Media Hydration
Live drag/rotation operations fire high-frequency updates (e.g., 60 FPS). Never trigger asynchronous image fetching or `replaceMedia` in the live drag loop:
1. Maintain a content cache signature (e.g. active image URL or row key).
2. Only re-fetch and replace media when the underlying asset source changes.
3. Mutate positions and rotations via direct synchronous/near-instant sandbox calls (`node.translation`, `node.setRotationInParent`).

## Large Document Support (Active vs. Inactive Pages)

Adobe Express loads page content on demand rather than keeping every page in memory at once. Author all Document Sandbox code (`editor.*`, `pages.*`) against the Phase 2 active-page model so it works safely on large documents without throwing `"Stale node reference"` errors.

### ActivePageNode vs. PageNode
- **`PageNode`** holds metadata that is always readable, even when a page is inactive: `id`, `name`, `width`, `height`, and `addOnData`.
- **`ActivePageNode`** holds page content and subtree traversal: `artboards`, `allDescendants`, `allTextContent`, and `cloneInPlace()`. You receive an `ActivePageNode` from `editor.context.currentPage`, `pages.addPage()`, `artboard.parent`, or the callback parameter of `visitPages()`.

### Multi-Page Traversal with `visitPages()`
Never iterate `editor.documentRoot.pages` directly to read or modify page content; getters on inactive pages silently return empty. Use `visitPages()` instead:

```js
const pages = editor.documentRoot.pages;

await pages.visitPages([...pages], async (activePage) => {
    for (const textNode of activePage.allTextContent) {
        // activePage is guaranteed active until this callback (or its returned promise) settles
        console.log(textNode.fullContent.text);
    }
});
```

Key behaviors to plan around:
- You do **not** need `editor.queueAsyncEdit()` inside a `visitPages()` callback.
- Express displays a modal progress bar on long passes that blocks page switching and lets the user cancel (rejecting the returned promise).
- Pages may be visited in a different order than the array you pass.
- Automatic rollback on cancel is **not** performed; clean up partial edits yourself if needed.
- Never store or leak node references outside the callback.

### Async Operations on a Single Node with `keepContentActiveDuringAsync()`
When you hold a node or page across any `await` (including network work via a UI iframe proxy call, since crossing the iframe boundary is an async gap where users can switch pages), pin it with `keepContentActiveDuringAsync()`:

```js
const textNode = editor.context.selection[0];
const original = textNode.fullContent.text;

await editor.keepContentActiveDuringAsync(
    textNode,
    async () => panelUIProxy.translateText(original), // async work here (no document edits)
    (translated) => {
        // Synchronous follow-up: guaranteed active while this runs
        textNode.fullContent.text = translated;
    }
);
```

Perform all document edits **synchronously** inside the third callback (`afterAsyncCallback`).

### Persisted References & Removed APIs (Phase 2)
- **Never persist node references** in module-level or closure variables across separate exposed-API calls; if the user switches pages between clicks, reading or writing that node throws `"Stale node reference"`.
- **Removed / deprecated APIs:** Do not generate `editor.queueAsyncEdit()`, or `PageNode.artboards`, `PageNode.allDescendants`, `PageNode.allTextContent`, and `PageNode.cloneInPlace()` on inactive `PageNode` instances.
- **Do not use `viewport.bringIntoView()`** to activate an inactive page; it only scrolls the viewport and throws on inactive nodes.

### Iframe UI SDK & Testing
- **Iframe UI SDK (`addOnUISdk.app.document.*`):** Calls like `createRenditions()`, `getPagesMetadata()`, `addImage()`, and `printQualityCheck()` activate pages automatically and need no migration. Multi-page calls can be noticeably slower on large documents with no built-in progress bar, so show your own spinner, toast, or inline progress feedback.
- **Testing:** Validate workflows in Adobe's dedicated Large Document Support developer testing URL (`https://new.express.adobe.com/lArg3-d0c-supp0rt-4-add0ns`). Stress-test by adding pages, switching pages mid-operation, and running multi-page passes on long documents. This URL is for developer testing only — do not share it with end users.

## Common Pitfalls

- **Stale node references across `await` or UI proxy calls**: Reading or mutating a captured node after an `await` without `keepContentActiveDuringAsync()` or `visitPages()` throws `"Stale node reference"`.
- **Persisting node references between exposed-API calls**: Storing nodes in module-level state breaks as soon as the user navigates to another page between clicks.
- **Silent empty reads from direct `pages` iteration**: Looping over `editor.documentRoot.pages` and reading `allTextContent`, `allDescendants`, or `artboards` silently returns empty for inactive pages; wrap with `visitPages()`.
- **Using removed Phase 2 APIs**: `editor.queueAsyncEdit()` and content getters on plain `PageNode` instances are removed; use `keepContentActiveDuringAsync()` and `ActivePageNode` instead.
- **Misusing `viewport.bringIntoView()`**: It scrolls active nodes into view and does not activate inactive pages.
- **`replaceMedia()` resetting transforms**: Fails to restore `rotationInParent` or `translation` after media replacement.
- **Center vs Top-Left drift on rotation**: Mutating top-left translation directly on rotated elements causes them to move unpredictably.
- **Shared template transform leaks**: Reusing template nodes across dataset records without per-record transform isolation (`settings: { position, rotation, size }`).
- **No insertion parent**: Check `editor.context.insertionParent` exists
- **DOM access in sandbox**: All DOM operations fail in sandbox; use iframe runtime instead
- **Missing title on audio**: Audio requires title parameter; video does not
- **Async before append**: Fetch data before editing to avoid race conditions

## Skill Handoffs

Pass to other skills when:

- **Auditing or migrating existing add-on sandbox code for Large Document Support** → `large-document-support-add-on-check` (run its deterministic scanner + stale-reference analysis before release or migration)
- **UI button that triggers insertion** → adobe-express-spectrum-ui-ux
- **Fetching media from OAuth provider** → adobe-express-oauth-authentication
- **Paid feature gating** → adobe-express-monetization
- **Manifest and runtime questions** → adobe-express-core

## References

- [Document SDK Reference](https://developer.adobe.com/express/add-ons/docs/references/document-sandbox/)
- [Large Document Support Concepts](https://developer.adobe.com/express/add-ons/docs/guides/learn/platform-concepts/large-document-support)
- [Support Large Documents How-To](https://developer.adobe.com/express/add-ons/docs/guides/learn/how-to/large-document-support)
- [Code Samples](https://github.com/AdobeDocs/express-add-on-samples)
