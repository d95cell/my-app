<!--
@component
## 概要
- selectタグのようなUIで、選択肢の中から値を複数選べる汎用的なマルチセレクトボックスコンポーネントです
- SelectOptionsコンポーネント と組み合わせて使用します

## 機能
- selectタグのようなUIで、選択肢の中から複数を選択できます
- プレースホルダーの表示、選択解除ボタン、フォーカスやキーボード操作への対応
- 画面の表示領域に応じて、ドロップダウンの表示方向（上/下）を自動調整
- エラー状態や操作状態を制御するためのPropsが追加されています（詳細はPropsセクションを参照）

## Props
- id: コントロールとリストボックスの関連付けに使用するID
- value: 現在選択中の値（双方向バインディング可）
- placeholder: 未選択時に表示するテキスト
- isError: true の場合エラー時のスタイルを適用します
- disabled: 指定するとグレーアウトされ、クリック不可になります

## Usage
```svelte
<MultiSelect id="preview_combobox" bind:value={selectValue} placeholder="選択してください">
  <SelectOptions useMulti {options} value={selectValue} {onSelect} />
</MultiSelect>
```
-->

<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';
  import type { Snippet } from 'svelte';

  export const multiSelectVariants = cva(
    'flex justify-between items-center w-full px-[0.6875rem] py-[0.4375rem] border border-base-stroke-default rounded-md text-sm transition focus:transition-none hover:bg-base-container-accent focus-visible:outline-primary focus-visible:outline-[0.125rem] focus-visible:outline-offset-[0.125rem]',
    {
      variants: {
        /** 操作できるかどうか */
        disabled: {
          true: ['opacity-50 pointer-events-none'],
          false: ['cursor-pointer'],
        },
        /** エラーかどうか */
        isError: {
          true: ['border-destructive'],
          false: [],
        },
      },
      defaultVariants: {
        disabled: false,
      },
    },
  );

  export const selectBoxVariants = cva(
    'absolute w-full p-1 rounded-md border border-base-stroke-default bg-base-container-default shadow-[0px_4px_6px_-1px_rgba(0,_0,_0,_0.10),_0px_2px_4px_-1px_rgba(0,_0,_0,_0.06)] focus-visible:outline-primary focus-visible:outline-[0.125rem] focus-visible:outline-offset-[0.125rem] z-999',
  );

  export type MultiSelectVariants = VariantProps<typeof multiSelectVariants>;

  export interface MultiSelectProps extends MultiSelectVariants {
    /** リストボックスとコントロールの関連付けに使用されるDOM ID */
    id: string;
    /** 現在選択されている値 */
    value: string[];
    /** 未選択時に表示するテキスト */
    placeholder?: string;
    /** クラス */
    class?: string;
    children: Snippet<[]>;
  }
</script>

<script lang="ts">
  import { ChevronDown, ChevronUp, X } from '@lucide/svelte';

  let {
    value = $bindable([]),
    id,
    placeholder = '',
    class: className = '',
    isError = false,
    disabled = false,
    children,
  }: MultiSelectProps = $props();

  let selectBox: HTMLDivElement;
  let scrollInterval: ReturnType<typeof setInterval> | null = null;

  let selectBoxListContainer = $state<HTMLDivElement>();
  let selectBoxList = $state<HTMLDivElement>();
  let isOpen = $state(false);
  let showScrollButtons = $state(false);
  let openUpward = $state(false);

  let multiSelectVariantClass = $derived(multiSelectVariants({
    isError,
    disabled
  }));

  function handleSelect() {
    isOpen = !isOpen;

    if (isOpen) {
      requestAnimationFrame(() => {
        if (selectBoxList && selectBoxListContainer) {
          const rect = selectBox.getBoundingClientRect();
          const list_rect = selectBoxListContainer.getBoundingClientRect();

          const space_below = window.innerHeight - rect.bottom;
          const space_above = rect.top;

          openUpward = space_below < list_rect.height && space_above > list_rect.height;
          showScrollButtons = selectBoxList.scrollHeight > selectBoxList.clientHeight;
        }
      });
    }
  }

  function handleKeydown(e: KeyboardEvent) {
    if (e.key === 'Enter' || e.key === ' ') {
      handleSelect();
    } else if (e.key === 'ArrowDown') {
      e.preventDefault();
      if (!isOpen) {
        isOpen = true;
      } else {
        const first_item = selectBoxListContainer?.querySelector('[tabindex="0"]') as HTMLElement;
        first_item?.focus();
      }
    }
  }

  function listboxClose(e: Event) {
    if (selectBox && selectBox.contains(e.target as Node)) {
      return;
    }
    if (selectBoxListContainer && selectBoxListContainer.contains(e.target as Node)) {
      return;
    }
    isOpen = false;
  }

  function onDelete(e: Event, index: number) {
    e.preventDefault();
    e.stopPropagation();
    value.splice(index, 1);
  }

  function onDeleteAll(e: Event) {
    e.preventDefault();
    e.stopPropagation();
    value.splice(0);
  }

  function startScroll(direction: 'up' | 'down') {
    if (!selectBoxList) return;
    scrollInterval = setInterval(() => {
      selectBoxList?.scrollBy({
        top: direction === 'up' ? -20 : 20,
        behavior: 'smooth',
      });
    }, 50);
  }

  function stopScroll() {
    if (scrollInterval) {
      clearInterval(scrollInterval);
      scrollInterval = null;
    }
  }
</script>

<svelte:window onclick={listboxClose} />

<div class="relative {className}">
  <div
    class={multiSelectVariantClass}
    bind:this={selectBox}
    onclick={handleSelect}
    role="combobox"
    tabindex="0"
    onkeydown={handleKeydown}
    aria-controls={id}
    aria-expanded={isOpen}
  >
    {#if value.length > 0}
      <div class="flex flex-wrap items-center gap-2">
        {#each value as value, i}
          <div
            class="bg-base-container-muted flex h-6 items-center gap-2 rounded-full px-3 py-[0.125rem]"
          >
            <div class="text-base-foreground-default">{value}</div>
            <button class="px-0.5 py-1.5" onclick={(e) => onDelete(e, i)} tabindex="-1">
              <X class="text-base-foreground-subtle hover:text-base-foreground-accent size-4 cursor-pointer"></X>
            </button>
          </div>
        {/each}
        <div class="text-base-foreground-muted">アイテムを追加する</div>
      </div>
    {:else}
      <div class="text-base-foreground-muted">
        {placeholder}
      </div>
    {/if}

    {#if value.length === 0}
      <div class="px-0.5 py-1.5">
        <ChevronDown class="text-base-foreground-muted size-4"></ChevronDown>
      </div>
    {:else}
      <button class="cursor-pointer px-0.5 py-1.5" onclick={(e) => onDeleteAll(e)} tabindex="-1">
        <X class="text-base-foreground-subtle hover:text-base-foreground-accent size-4"></X>
      </button>
    {/if}
  </div>

  {#if isOpen}
    <div
      {id}
      class={[selectBoxVariants(), openUpward ? 'bottom-11' : 'top-11', { 'py-[1.85rem]': showScrollButtons }]}
      role="listbox"
      bind:this={selectBoxListContainer}
    >
      {#if showScrollButtons}
        <!-- 上スクロール -->
        <button
          type="button"
          onmousedown={() => startScroll('up')}
          onmouseup={stopScroll}
          onmouseleave={stopScroll}
          class="bg-base-container-default absolute top-0 left-0 mb-0.5 flex h-6 w-full items-center justify-center rounded-sm py-1 text-sm"
        >
          <ChevronUp class="text-base-foreground-muted size-4 object-contain"></ChevronUp>
        </button>
        <!-- 下スクロール -->
        <button
          type="button"
          onmousedown={() => startScroll('down')}
          onmouseup={stopScroll}
          onmouseleave={stopScroll}
          class="bg-base-container-default absolute bottom-0 left-0 mt-0.5 flex h-6 w-full items-center justify-center rounded-sm py-1 text-sm"
        >
          <ChevronDown class="text-base-foreground-muted size-4 object-contain"></ChevronDown>
        </button>
      {/if}
      <div bind:this={selectBoxList} class="hidden-scrollbar max-h-80 overflow-y-scroll" role="presentation">
        {@render children?.()}
      </div>
    </div>
  {/if}
</div>

<style>
  .hidden-scrollbar {
    -ms-overflow-style: none;
    /* IE, Edge 対応 */
    scrollbar-width: none;
    /* Firefox 対応 */
  }

  .hidden-scrollbar::-webkit-scrollbar {
    /* Chrome, Safari 対応 */
    display: none;
  }
</style>
