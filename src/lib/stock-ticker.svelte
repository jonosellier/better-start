<script lang="ts">
	import { themeStore } from './stores/theme';

	export let ticker: string;

	$: tickerUrl = `https://www.tradingview.com/symbols/${ticker.replace(':', '-')}/`;
</script>

{#if ticker}
	<a
		href={tickerUrl}
		target="_blank"
		class="transition shadow max-w-sm bg-white hover:shadow-lg text-zinc-900 dark:bg-zinc-800 dark:text-white border border-zinc-300 dark:border-zinc-400/20 rounded-full p-1"
	>
		<tv-ticker-tag symbol={ticker} hide-background size="medium" theme={$themeStore}
		></tv-ticker-tag>
	</a>
{/if}
