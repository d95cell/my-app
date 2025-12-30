<script module lang="ts">
  import { type ClassValue } from 'svelte/elements';
  export interface DebugConsoleProps {
    data: any;
    class?: ClassValue;
    title?: string;
  }
</script>

<script lang="ts">
  let { data, class: className, title = 'Debug Console' }: DebugConsoleProps = $props();
</script>

<div class={[className, 'relative p-4 pt-12 bg-[#18181B] rounded-lg text-sm text-white overflow-auto sm:max-w-full']}>
  <div class="absolute inset-x-0 top-0 px-4 py-2 bg-base-foreground-on-fill-bright/10 rounded-t-lg font-mono text-xs">
    {title}
  </div>
  <div class="overflow-auto">
    <pre class="font-mono text-xs">{JSON.stringify(data, null, 2)}</pre>
  </div>
</div>
