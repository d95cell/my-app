<!--
@component
## 概要
- selectタグのように、選択肢の中から値を1つ選べる汎用的なセレクトボックスコンポーネントです

## 機能
- selectタグのように、選択肢の中から1つを選択できます
- プレースホルダーの表示、選択解除ボタン、フォーカスやキーボード操作への対応
- 画面の表示領域に応じて、ドロップダウンの表示方向（上/下）を自動調整
- エラー状態や操作状態を制御するためのPropsが追加されています（詳細はPropsセクションを参照）

## Props
- id: コントロールとリストボックスの関連付けに使用するID
- value: 現在選択中の値（双方向バインディング可）
- options: 選択肢のリスト（SelectOptionItem型の配列）
- placeholder: 未選択時に表示するテキスト
- isError: true の場合エラー時のスタイルを適用します
- disabled: 指定するとグレーアウトされ、クリック不可になります

## Usage
```svelte
<Select options={options} placeholder="選択してください" bind:value={value} />
```
-->

<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';
  import type { ClassValue } from 'svelte/elements';

  const MAX_VISIBLE_OPTIONS = 5;

  export const selectVariants = cva(
    'flex items-center justify-between w-full px-2.75 py-1.75 border border-base-stroke-default rounded-md text-sm transition hover:bg-base-container-accent focus-visible:outline-[0.125rem] focus-visible:outline-offset-[0.125rem] focus-visible:outline-primary focus:transition-none',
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
    }
  );

  export const selectBoxVariants = cva(
    'absolute top-11.5 z-50 w-full p-1 bg-base-container-default border border-base-stroke-default rounded-md shadow-[0px_4px_6px_-1px_rgba(0,_0,_0,_0.10),_0px_2px_4px_-1px_rgba(0,_0,_0,_0.06)] overflow-hidden origin-top focus-visible:outline-[0.125rem] focus-visible:outline-offset-[0.125rem] focus-visible:outline-primary'
  );

  export type SelectVariants = VariantProps<typeof selectVariants>;

  export interface SelectOptionItem {
    /** 選択肢のラベル */
    label: string;
    /** 選択肢の値 */
    value: string;
  }
  export interface SelectProps extends SelectVariants {
    /** リストボックスとコントロールの関連付けに使用されるDOM ID */
    id?: string;
    /** 現在選択されている値 */
    value?: string;
    /** 未選択時に表示するテキスト */
    placeholder?: string;
    /** クラス */
    class?: ClassValue;
    /** オプションのリスト */
    options: SelectOptionItem[];
    /** 選択されたときのコールバック関数 */
    onChange?: (value: string) => void;
  }
</script>

<script lang="ts">
  import { Check, ChevronDown, ChevronUp, X } from '@lucide/svelte';
  import { scale } from 'svelte/transition';
  import { tick } from 'svelte';

  let {
    id,
    value = $bindable(''),
    placeholder = '',
    class: className,
    isError = false,
    disabled = false,
    options = [],
    onChange,
  }: SelectProps = $props();

  let selectBox: HTMLDivElement;
  let selectBoxListContainer = $state<HTMLDivElement>();
  let selectBoxListElement = $state<HTMLDivElement>();

  let isOpen = $state(false);
  // スクロール位置が一番上にあるかどうか(リストを開いた時は一番上になるので初期値 true)
  let isScrolledToTop = $state(true);
  // スクロール位置が一番下にあるかどうか
  let isScrolledToBottom = $state(false);
  let showScrollButtons = $derived.by(() => {
    return options.length > MAX_VISIBLE_OPTIONS;
  });
  let scrollInterval: ReturnType<typeof setInterval> | null = null;

  let valueLabel = $derived.by(() => {
    const selectedOption = options.find((option) => option.value === value);
    return selectedOption ? selectedOption.label : '';
  });

  let selectVariantClass = $derived(
    selectVariants({
      isError,
      disabled,
    })
  );

  function handleSelect(e: Event) {
    e.preventDefault();
    isOpen = !isOpen;
    if (isOpen) {
      tick().then(() => {
        // 選択済みだった場合はそれをフォーカスしておく
        if (selectBoxListElement && value) {
          const selected = Array.from(selectBoxListElement.children).find(
            (el) => el.getAttribute('data-value') === value
          ) as HTMLElement;
          selected?.focus();
        }
      });
    }
  }

  function handleKeydown(e: KeyboardEvent) {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      handleSelect(e);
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
    if (selectBox && selectBox.contains(e.target as Node)) return;
    if (selectBoxListContainer && selectBoxListContainer.contains(e.target as Node)) return;
    isOpen = false;
  }

  function onClear(e: Event) {
    e.preventDefault();
    e.stopPropagation();
    value = '';
  }

  function startScroll(direction: 'up' | 'down') {
    if (scrollInterval || !selectBoxListElement) return;
    scrollInterval = setInterval(() => {
      selectBoxListElement?.scrollBy({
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

  function onScrollSelectBox() {
    if (!selectBoxListElement) return;
    isScrolledToTop = selectBoxListElement.scrollTop === 0;
    isScrolledToBottom =
      Math.abs(selectBoxListElement.scrollHeight - selectBoxListElement.scrollTop - selectBoxListElement.clientHeight) <
      1;

    // 要素が消えてしまうと setinterval を clear できないので考慮
    if (isScrolledToBottom || isScrolledToTop) {
      stopScroll();
    }
  }

  function listItemSelectClose() {
    isOpen = false;
  }

  function listItemSelectKeyDownClose(e: KeyboardEvent) {
    if (e.key === 'Enter') {
      isOpen = false;
    }
  }

  function onSelectValue(v: string) {
    value = v;
    isOpen = false;

    onChange?.(v);

    selectBox?.focus();
  }

  function onKeydown(e: KeyboardEvent, optionValue: string) {
    const target = e.currentTarget as HTMLElement;

    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      onSelectValue(optionValue);
    } else if (e.key === 'ArrowDown') {
      e.preventDefault();
      const next = target.nextElementSibling as HTMLElement;
      next?.focus();
    } else if (e.key === 'ArrowUp') {
      e.preventDefault();
      const prev = target.previousElementSibling as HTMLElement;
      prev?.focus();
    }
  }

  function onMouseenterFocus(e: MouseEvent) {
    const target = e.currentTarget as HTMLElement;

    target?.focus();
  }

  function onMouseleaveBlur(e: MouseEvent) {
    const target = e.currentTarget as HTMLElement;

    target?.blur();
  }
</script>

<svelte:window onclick={listboxClose} />

<div class={['relative', className]}>
  <div
    class={selectVariantClass}
    onclick={(e) => handleSelect(e)}
    role="combobox"
    tabindex="0"
    onkeydown={(e) => handleKeydown(e)}
    aria-controls={id}
    aria-expanded={isOpen}
    bind:this={selectBox}
  >
    {#if valueLabel}
      <div class="text-base-foreground-default">{valueLabel}</div>
    {:else}
      <div class="text-base-foreground-muted">{placeholder}</div>
    {/if}

    {#if value}
      <button class="px-0.5 py-1.5 cursor-pointer" onclick={(e) => onClear(e)} tabindex="-1">
        <X class="size-4 text-base-foreground-subtle hover:text-base-foreground-accent" />
      </button>
    {:else}
      <div class="px-0.5 py-1.5">
        <ChevronDown class="size-4 text-base-foreground-muted" />
      </div>
    {/if}
  </div>

  {#if isOpen}
    <div
      class={[selectBoxVariants(), showScrollButtons && 'py-5']}
      role="listbox"
      bind:this={selectBoxListContainer}
      transition:scale={{ start: 0.98, opacity: 0, duration: 100 }}
    >
      {#if showScrollButtons}
        <!-- 上スクロール -->
        {#if !isScrolledToTop}
          <button
            class="absolute top-0 left-0 z-50 flex items-center justify-center w-full h-6 py-1 bg-base-container-default rounded-sm text-sm"
            type="button"
            onmouseenter={() => startScroll('up')}
            onmouseleave={stopScroll}
          >
            <ChevronUp class="object-contain text-base-foreground-muted" size="1rem" />
          </button>
        {/if}

        <!-- 下スクロール -->
        {#if !isScrolledToBottom}
          <button
            class="absolute bottom-0 left-0 z-50 flex items-center justify-center w-full h-6 py-1 bg-base-container-default text-sm"
            type="button"
            onmouseenter={() => startScroll('down')}
            onmouseleave={stopScroll}
          >
            <ChevronDown class="object-contain text-base-foreground-muted" size="1rem" />
          </button>
        {/if}
      {/if}
      <div
        class="max-h-40 overflow-y-scroll hidden-scrollbar"
        onclick={listItemSelectClose}
        onkeydown={listItemSelectKeyDownClose}
        onscroll={onScrollSelectBox}
        role="presentation"
        bind:this={selectBoxListElement}
      >
        {#each options as option}
          <div
            class="relative flex items-center px-4 py-1.5 rounded-xs text-sm focus:bg-base-container-accent focus:outline-none"
            onclick={() => onSelectValue(option.value)}
            onkeydown={(e) => onKeydown(e, option.value)}
            onmouseenter={(e) => onMouseenterFocus(e)}
            onmouseleave={(e) => onMouseleaveBlur(e)}
            tabindex="0"
            role="option"
            aria-selected={option.value === value}
            data-value={option.value}
          >
            {#if option.value === value}
              <div class="absolute top-2 left-4">
                <Check class="grow-0 shrink-0 size-4 text-base-foreground-default mr-2" />
              </div>
            {/if}
            <div class="pl-6 text-base-foreground-default">{option.label}</div>
          </div>
        {/each}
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
