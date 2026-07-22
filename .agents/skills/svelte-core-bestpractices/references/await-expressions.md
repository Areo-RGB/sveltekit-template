In Svelte 5.36+, you can use `await` expressions directly in markup (requires `experimental.async` in `svelte.config.js`):

```svelte
<script>
	let { a, b } = $props();
	async function add(a: number, b: number): Promise<number> {
		return a + b;
	}
</script>

<p>{a} + {b} = {await add(a, b)}</p>
```

## Concurrency

Svelte will do as much asynchronous work as it can in parallel. For example if you have two `await` expressions in your markup, both functions will run at the same time, as they are independent expressions.
