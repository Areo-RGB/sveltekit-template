Attachments are functions that run in an effect when an element is mounted to the DOM or when state read inside the function updates. Optionally, they can return a function that is called before the attachment re-runs, or after the element is later removed from the DOM.

> [!NOTE] Attachments are available in Svelte 5.29 and newer.

```svelte
<script lang="ts">
	function tooltip(node: HTMLElement, content: string) {
		// setup
		return () => {
			// cleanup
		};
	}
</script>

<div {@attach tooltip('hello')}>Hover me</div>
```

An element can have any number of attachments.

## Attachment factories

A useful pattern is for a function to _return_ an attachment:

```svelte
<script lang="ts">
	function tooltip(content: string) {
		return (node: HTMLElement) => {
			// setup
			return () => {
				// cleanup
			};
		};
	}
</script>

<div {@attach tooltip(content)}>Hover me</div>
```

Since the `tooltip(content)` expression runs inside an effect, the attachment will be destroyed and recreated whenever `content` changes.

## Inline attachments

Attachments can also be created inline:

```svelte
<div {@attach (node) => { /* ... */ }}>...</div>
```

## Passing attachments to components

When used on a component, `{@attach ...}` will create a prop whose key is a `Symbol`. If the component then spreads props onto an element, the element will receive those attachments.

## Converting actions to attachments

If you're using a library that only provides actions, you can convert them to attachments with `fromAction`.
