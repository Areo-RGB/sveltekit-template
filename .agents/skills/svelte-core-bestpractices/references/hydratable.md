In Svelte, when you want to render asynchronous content data on the server, you can simply `await` it. However, it comes with a pitfall: when hydrating that content on the client, Svelte has to redo the asynchronous work, which blocks hydration.

`hydratable` is a low-level API built to solve this problem. It will be used behind the scenes by whatever data-fetching library you use.

To fix the example above:

```svelte
<script>
	import { hydratable } from 'svelte';
	let user = hydratable('user', fetchUser);
</script>

<h1>Hello {user.name}!</h1>
```

This API can also be used to provide access to random or time-based values that are stable between server rendering and hydration:

```ts
import { hydratable } from 'svelte';
const rand = hydratable('random', () => Math.random());
```

## Serialization

All data returned from a `hydratable` function must be serializable. Svelte uses `devalue`, which can serialize `Map`, `Set`, `URL`, and `BigInt`. You can also use promises:

```svelte
{await promises.one}
{await promises.two}
```
