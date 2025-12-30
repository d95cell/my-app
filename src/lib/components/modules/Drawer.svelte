<!--
@component
## 概要
- 画面の上下左右いずれかの端からスライドインすることで、補足情報や操作パネルを表示するコンポーネントです

## 機能
- 開閉可能なdrawerとして使用できます
- 任意のコンテンツを配置できます

## Usage
```svelte
<Drawer direction="left" bind:open={isOpen}>
  {@render children?.()}
</Drawer>
```
-->

<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';
  import type { Snippet } from 'svelte';
  import type { ClassValue } from 'svelte/elements';

  const FLY_DISTANCE = 300;

  export const drawerVariants = cva('fixed z-50 bg-base-surface-default border-base-stroke-default overflow-hidden', {
    variants: {
      /** drawerの方向 */
      direction: {
        left: 'top-0 left-0 w-[40vw] h-[100vh] border-r rounded-r-lg max-md:w-[70vw]',
        right: 'top-0 right-0 w-[40vw] h-[100vh] border-l rounded-l-lg max-md:w-[70vw]',
        top: 'top-0 left-0 w-[100vw] h-[40vh] border-b rounded-bl-lg rounded-br-lg max-md:h-[50vh]',
        bottom: 'bottom-0 left-0 w-[100vw] h-[40vh] border-t rounded-tl-lg rounded-tr-lg max-md:h-[50vh]',
      },
    },
    defaultVariants: {
      direction: 'right',
    },
  });

  export type DrawerVariants = VariantProps<typeof drawerVariants>;

  export type DirectionType = 'left' | 'right' | 'top' | 'bottom';

  export interface DrawerProps extends DrawerVariants {
    /** クラス */
    class?: ClassValue;
    /** 開閉のフラグ */
    open: boolean;
    /** drawerの要素外をクリックしたときに閉じるかどうか */
    dismissible?: boolean;
    /** drawerの方向 */
    direction?: DirectionType;
    children: Snippet<[]>;
  }
</script>

<script lang="ts">
  import { fly, fade } from 'svelte/transition';

  let {
    class: className,
    children,
    direction = 'left',
    open = $bindable(false),
    dismissible = true,
  }: DrawerProps = $props();

  let backgroundElement = $state<HTMLElement>();

  let drawerVariantsClass = $derived(drawerVariants({ direction, class: className }));

  $effect(() => {
    if (open) {
      document.body.classList.add('overflow-hidden');
      document.addEventListener('click', handleClickOutside);
      document.addEventListener('keydown', handleKeyDown);
    }

    return () => {
      document.body.classList.remove('overflow-hidden');
      document.removeEventListener('click', handleClickOutside);
      document.removeEventListener('keydown', handleKeyDown);
    };
  });

  // flyアニメーションのパラメータを取得
  function getFlyParams(direction) {
    if (!direction) return { x: 0, y: 0, duration: 0 };
    return {
      x: direction === 'left' ? -FLY_DISTANCE : direction === 'right' ? FLY_DISTANCE : 0,
      y: direction === 'top' ? -FLY_DISTANCE : direction === 'bottom' ? FLY_DISTANCE : 0,
      duration: 300,
    };
  }

  // drawer外をクリックしたときにdrawerを閉じる
  function handleClickOutside(e: MouseEvent) {
    e.preventDefault();
    e.stopPropagation();
    if (!backgroundElement) return;
    if (!(e.target instanceof HTMLElement)) return;

    if (backgroundElement.contains(e.target) && dismissible) {
      open = false;
    }
  }

  // escキーでdrawerを閉じる
  function handleKeyDown(e: KeyboardEvent) {
    if (e.key === 'Escape' && dismissible) {
      open = false;
    }
  }
</script>

{#if open}
  <div
    class="fixed inset-0 z-40 bg-base-container-default/50"
    bind:this={backgroundElement}
    transition:fade={{ duration: 150 }}
  ></div>
  <div class={drawerVariantsClass} transition:fly={getFlyParams(direction)}>
    {@render children()}
  </div>
{/if}
