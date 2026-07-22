```svelte
{#snippet name()}...{/snippet}
```

```svelte
{#snippet name(param1, param2, paramN)}...{/snippet}
```

Snippets, and render tags, are a way to create reusable chunks of markup inside your components.

## Snippet scope

Snippets can be declared anywhere inside your component. They can reference values declared outside themselves:

```svelte
<script>
	let message = $state('hello');
</script>

{#snippet hello(name)}
	<p>hello {name}! {message}!</p>
{/snippet}
{@render hello('alice')}
{@render hello('bob')}
```

Snippets can reference themselves and each other:

```svelte
{#snippet blastoff()}
	🚀
{/snippet}
{#snippet countdown(n)}
	{#if n > 0}
		{n}... {@render countdown(n - 1)}
	{:else}
		{@render blastoff()}
	{/if}
{/snippet}
{@render countdown(10)}
```

## Passing snippets to components

### Explicit props

```svelte
{#snippet header()}
	<tr><th>fruit</th><th>qty</th></tr>
{/snippet}
{#snippet row(d)}
	<tr><td>{d.name}</td><td>{d.qty}</td></tr>
{/snippet}

<Table {header} {row} data={fruits} />
```

### Implicit props

Snippets declared directly _inside_ a component implicitly become props _on_ the component.

### Implicit children snippet

Any content inside the component tags that is _not_ a snippet declaration implicitly becomes part of the `children` snippet.

## Typing snippets

```svelte
<script lang="ts">
	import type { Snippet } from 'svelte';

	let { data, row }: {
		data: T[],
		row: Snippet<[T]>
	} = $props();
</script>
```

## Exporting snippets

Snippets declared at the top level of a `.svelte` file can be exported from a `<script module>`:

```svelte
<script module>
	{#snippet add(a, b)}
		{a} + {b} = {a + b}
	{/snippet}
</script>
```

Requires Svelte 5.5.0 or newer.
