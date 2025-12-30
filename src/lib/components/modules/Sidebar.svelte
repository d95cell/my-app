<!--
@component
## 概要
- ヘッダーにドロップダウン付きの情報を表示し、カテゴリごとに整理されたメニューリストを描画するサイドバーコンポーネントです。
- 各メニューは1階層のサブメニュー（options）を持つことができ、押下時に任意のコールバックを発火させられます。

## 機能
- ヘッダーに画像・タイトル・サブタイトルを表示
- ヘッダーメニューのドロップダウン表示
- メニューカテゴリごとの区切り表示（Separator付き）
- メニューの階層化
- 選択状態のハイライト
- startContentによるアイコン表示
- 入力フィールドによる検索（※ロジックは未実装）


## Props
- class: 追加のクラスを指定できます
- headerMenu: ヘッダーに表示する画像・タイトル・メニュー情報を渡します
- items: メニューの設定（カテゴリや項目）を渡します
- startContent: 各メニュー項目の先頭に表示する要素を指定できます（例: アイコン）

## Usage
```svelte
<Sidebar headerMenu={headerMenu} items={menuItems}>
  {#snippet startContent()}
    <Icon />
  {/snippet}
</Sidebar>
```
-->

<script module lang="ts">
  import type { ClassValue } from 'svelte/elements';
  import type { Snippet } from 'svelte';

  /** メニュー内でセパレーターを挿入する位置のインデックス */
  const SEPARATOR_POSITION_INDEX = 2;

  export interface HeaderMenuProps {
    /** headerMenuに表示させる画像 */
    image: string;
    /** headerMenuに表示させるタイトル */
    title: string;
    /** headerMenuに表示させるサブタイトル */
    subTitle: string;
    /** DropdownMenuで表示する値 */
    menus: HeaderMenusProps[];
  }

  export interface HeaderMenusProps {
    /** メニューセクションのラベル */
    item?: string;
    /** ショートカットテキスト */
    shortCutText?: string;
  }

  export interface MenuItems {
    id: string;
    /** カテゴリー */
    category: string;
    /** サブメニューの設定 */
    entries?: MenuEntry[];
  }

  export interface MenuEntry {
    id: string;
    /** サブメニューの設定 */
    options?: MenuOptionProps[];
    text?: string;
  }

  export interface MenuOptionProps {
    id: string;
    /** メニュー内オプションのラベル */
    label: string;
    /** 押下時に発火させるコールバック関数 */
    onClick?: (items: MenuOptionProps) => void;
  }

  export interface SidebarProps {
    /** クラス */
    class?: ClassValue;
    /** ヘッダーの情報 */
    headerMenu: HeaderMenuProps;
    /** サイドバーの情報 */
    items: MenuItems[];
    /** itemの先頭にiconを表示させる */
    startContent?: Snippet;
  }
</script>

<script lang="ts">
  import Input from '$lib/components/ui/atoms/Input.svelte';
  import { ChevronsUpDown, ChevronRight, Circle, UserRound } from '@lucide/svelte';
  import { scale, slide } from 'svelte/transition';
  import Separator from '$lib/components/ui/atoms/Separator.svelte';

  let { class: className, headerMenu, items, startContent }: SidebarProps = $props();

  let isMenuOpenMap = $state<Record<string, boolean>>({});

  let current = $state('');

  let isOpen = $state(false);

  let buttonElement = $state<HTMLElement>();
  let dropDownElement = $state<HTMLDivElement>();

  let menuPosition = $state({
    top: 0,
    left: 0,
  });

  $effect(() => {
    calcMenuPosition();
  });

  /**
   * ヘッダードロップダウンメニューの外側をクリックした際に閉じる処理。
   * @param e クリックイベント
   */
  function handleClose(e: MouseEvent) {
    if (buttonElement && buttonElement.contains(e.target as Node)) return;
    if (dropDownElement && dropDownElement.contains(e.target as Node)) return;
    isOpen = false;
  }

  /**
   * ヘッダーメニューのドロップダウンを閉じる
   */
  function handleHeaderClose() {
    isOpen = false;
  }

  /**
   * ヘッダードロップダウンの表示位置を、ボタンの位置に応じて更新
   */
  function calcMenuPosition() {
    if (!buttonElement) return;

    const button_rect = buttonElement.getBoundingClientRect();

    menuPosition = {
      top: button_rect.top,
      left: button_rect.right,
    };
  }

  /**
   * メニュー押下時の処理
   */
  function handleClick(item: MenuEntry) {
    current = item.id;
  }

  /**
   * サブメニュー押下時の処理
   */
  function handleOptionClick(callback: ((option: MenuOptionProps) => void) | undefined, option: MenuOptionProps) {
    current = option.id;
    callback?.(option);
  }

  /**
   * 開閉フラグの切り替え処理
   */
  function toggleOpen(id: string) {
    isMenuOpenMap = {
      ...isMenuOpenMap,
      [id]: !isMenuOpenMap[id],
    };
  }
</script>

<svelte:window onclick={handleClose} onresize={calcMenuPosition} onscroll={calcMenuPosition} />
<div class={[className, 'flex flex-col bg-base-surface-subarea-default pb-2 min-h-screen h-full']}>
  <!-- Header -->
  <div class="p-2" bind:this={buttonElement}>
    <button
      class="flex items-center justify-between gap-2 p-2 rounded-md cursor-pointer hover:bg-base-container-subarea-accent/90"
      onclick={() => (isOpen = !isOpen)}
    >
      <img class="size-8 rounded-md" src={headerMenu.image} alt={`${headerMenu.title}のアイコン`} />
      <div class="w-40 text-left">
        <div class="font-semibold text-base-foreground-default text-sm/[100%] mb-1">{headerMenu.title}</div>
        <div class="font-normal text-base-foreground-subarea-default text-xs/[100%]">{headerMenu.subTitle}</div>
      </div>
      <ChevronsUpDown class="text-base-foreground-subarea-default" size="1rem" />
    </button>
    {#if isOpen}
      <div
        style="top: {menuPosition.top}px; left: {menuPosition.left}px"
        class="fixed rounded-md shadow-md origin-top-left mt-0.5"
        transition:scale={{ duration: 180, start: 0.8 }}
        bind:this={dropDownElement}
      >
        <div class="w-64 px-2 py-1 bg-base-container-default border border-base-stroke-default rounded-md">
          <div class="flex items-center gap-2 py-2">
            {#if headerMenu.image}
              <img class="size-8 rounded-md" src={headerMenu.image} alt={`${headerMenu.title}のアイコン`} />
            {:else}
              <UserRound class="rounded-md" size="2rem" />
            {/if}
            <div class="text-left">
              <div class="font-bold text-base-foreground-default text-sm">{headerMenu.title}</div>
              <div class="text-base-foreground-subarea-default text-xs">{headerMenu.subTitle}</div>
            </div>
          </div>

          <Separator class="my-1" />

          <div class="flex flex-col">
            {#each headerMenu.menus as menu, i}
              <button
                class="flex items-center justify-between w-full px-2 py-1.5 rounded-md text-left text-base-foreground-subarea-default text-sm cursor-pointer hover:bg-base-container-subarea-accent/90"
                onclick={handleHeaderClose}
              >
                <div class="flex items-center gap-2 text-base-foreground-default text-sm/[150%]">
                  <Circle size="1rem" />
                  {menu.item}
                </div>
                {#if menu.shortCutText}
                  <span class="text-base-foreground-subarea-default text-xs">{menu.shortCutText}</span>
                {/if}
              </button>

              {#if i === SEPARATOR_POSITION_INDEX}
                <Separator class="my-1" />
              {/if}
            {/each}
          </div>
        </div>
      </div>
    {/if}

    <div class="py-2">
      <Input inputClass="!min-h-auto !h-7.25" placeholder="検索" />
    </div>
  </div>
  <!-- Menu -->
  <div class="flex flex-col overflow-y-scroll">
    {#each items as item, index}
      {#if index !== 0}
        <Separator class="my-2" />
      {/if}
      <div class="px-2">
        {#if item.category}
          <div class="h-8 p-2 text-base-foreground-subarea-default text-xs/[100%]">
            {item.category}
          </div>
        {/if}

        {#each item.entries || [] as entry}
          <button
            class={[
              'flex items-center justify-between w-full p-2 text-left cursor-pointer rounded-md text-base-foreground-subarea-default text-sm/[100%] hover:bg-base-container-subarea-accent/90',
              current === entry.id && 'bg-primary/10 rounded-md hover:bg-primary/20',
            ]}
            onclick={!entry.options ? () => handleClick(entry) : () => toggleOpen(entry.id)}
          >
            {#if startContent}
              <div class="contents pointer-events-auto">{@render startContent()}</div>
            {/if}

            {entry.text}

            {#if entry.options}
              <ChevronRight
                class={[
                  'transition duration-250 my-auto text-base-foreground-subarea-default',
                  isMenuOpenMap[entry.id] && 'rotate-90',
                ]}
                size="1rem"
              />
            {/if}
          </button>

          {#if entry.options && isMenuOpenMap[entry.id]}
            <div class="flex w-full py-0.5 pl-4 overflow-hidden translate-3d" transition:slide={{ duration: 250 }}>
              <div class="w-0.25 min-h-full bg-base-stroke-default mr-2"></div>
              <div class="flex flex-col w-full">
                {#each entry.options as option}
                  <button
                    class={[
                      'flex items-center justify-between w-full h-8 px-2 py-1.5 rounded-md text-left cursor-pointer transition-colors text-base-foreground-subarea-default text-sm/[100%] hover:bg-base-container-subarea-accent/90',
                      current === option.id && 'bg-primary/10 rounded-md hover:bg-primary/20',
                    ]}
                    onclick={() => handleOptionClick(option.onClick, option)}
                  >
                    {option.label}
                  </button>
                {/each}
              </div>
            </div>
          {/if}
        {/each}
      </div>
    {/each}
  </div>
</div>
