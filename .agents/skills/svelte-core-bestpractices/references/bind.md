## Function bindings

You can also use `bind:property={get, set}`, where `get` and `set` are functions, allowing you to perform validation and transformation:

```svelte
<script>
	let value = $state('');
</script>

<input bind:value={value, (v) => value = v.toLowerCase()} />
```

In the case of readonly bindings like dimension bindings, the `get` value should be `null`:

```svelte
<script>
	let width = $state(0);
</script>

<div bind:clientWidth={null, (w) => width = w}>...</div>
```

> [!NOTE] Function bindings are available in Svelte 5.9.0 and newer.
