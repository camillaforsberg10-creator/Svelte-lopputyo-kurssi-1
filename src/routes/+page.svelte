 <script>
	import Button from "$lib/Button.svelte";
	import Choose from "$lib/Choose.svelte";

	
	let selected = $state('')
	/**
   * @type {never[]}
   */
	let ingredients = $state([]);
	/**
   * @type {never[]}
   */
	let shoppinglist = $state([]);

</script>

<main>
	<h1>RecipeNator</h1>
<Choose bind:selected />

	{#if selected}
		<Button
			bind:selected
			bind:ingredients
			bind:shoppinglist
		>
			Generoi resepti
		</Button>
	{/if}
	
	
</main> 
