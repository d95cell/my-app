<!--
@component
## 概要
- サイドバーの中にヘッダーメニュー・フッターメニュー・ドロップダウンメニューを持つ UI コンポーネントです。
- 各セクションに画像、タイトル、サブタイトルを設定でき、ドロップダウンメニューはショートカットキーやセパレーターなど柔軟に構成可能です。

## 機能
- ヘッダー・フッターにメニューを表示し、クリックでドロップダウンを展開
- サブメニュー（階層構造）に対応
- 現在選択中のメニューの表示・切り替え
- ショートカットキー表示、項目ごとのセパレーター表示
- メニュー表示位置の自動調整（ウィンドウサイズに追従）

## Props
- class: 追加のクラス名を付与できます
- headerMenu: ヘッダー部分に表示するメニュー情報
- footerMenu: フッター部分に表示するメニュー情報
- menus: サイドバーに表示されるドロップダウン形式のメニュー群
- startContent: メニュー項目左側に任意の要素を描画できます

## Usage
```svelte
<SidebarDropdown menus={menus} {headerMenu} {footerMenu}>
  {#snippet startContent()}
    <Icon />
  {/snippet}
</SidebarDropdown>
```
-->

<script module lang="ts">
  import type { ClassValue } from 'svelte/elements';
  import type { Snippet } from 'svelte';

  /** メニュー内でセパレーターを挿入する位置のインデックス */
  export const SEPARATOR_POSITION_INDEX = 2;

  export interface DropdownItem {
    label: string;
    shortCutText?: string;
    subMenus?: DropdownSection[];
  }

  export interface DropdownSection {
    label?: string;
    items: DropdownItem[];
  }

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

  export interface FooterMenuProps {
    /** footerMenuに表示させる画像 */
    image: string;
    /** footerMenuに表示させるタイトル */
    title: string;
    /** footerMenuに表示させるサブタイトル */
    subTitle: string;
    /** DropdownMenuで表示する値 */
    menus: FooterMenusProps[];
  }

  export interface FooterMenusProps {
    /** メニューセクションのラベル */
    item?: string;
    /** ショートカットテキスト */
    shortCutText?: string;
  }

  export interface SidebarMenu {
    label: string;
    items: DropdownSection[];
  }

  export interface SidebarDropdownProps {
    /** クラス */
    class?: ClassValue;
    /** ヘッダーの情報 */
    headerMenu: HeaderMenuProps;
    /** フッターの情報 */
    footerMenu: FooterMenuProps;
    /** メニューの情報 */
    menus: SidebarMenu[];
    /** itemの先頭にiconを表示させる */
    startContent?: Snippet;
  }
</script>

<script lang="ts">
  import { ChevronsUpDown, Ellipsis, Circle, UserRound } from '@lucide/svelte';
  import DropDownMenu from '$lib/components/ui/modules/DropDownMenu.svelte';
  import { scale } from 'svelte/transition';
  import Separator from '$lib/components/ui/atoms/Separator.svelte';

  let { class: className, headerMenu, footerMenu, menus, startContent }: SidebarDropdownProps = $props();

  let isHeaderOpen = $state(false);
  let isFooterOpen = $state(false);

  let headerButtonElement = $state<HTMLElement>();
  let footerButtonElement = $state<HTMLElement>();
  let headerDropDownElement = $state<HTMLDivElement>();
  let footerDropDownElement = $state<HTMLDivElement>();
  let dropDownMenuElements = $state<HTMLButtonElement[]>([]);

  let isMenuOpenMap = $state<Record<number, boolean>>({});

  let headerMenuPosition = $state({ top: 0, left: 0 });
  let footerMenuPosition = $state({ top: 0, left: 0 });

  let menuPosition = $state({ top: 0, left: 0 });

  let menuButtonRefs: HTMLElement[] = [];

  $effect(() => {
    calcHeaderMenuPosition();
    calcFooterMenuPosition();
  });

  /**
   * 画面全体のクリックを監視し、クリック位置に応じて
   * ヘッダー / フッター / サイドメニューの開閉状態を制御
   * @param e クリックイベント
   */
  function handleClose(e: MouseEvent) {
    const target = e.target;
    if (!(target instanceof Node)) return;

    if (!headerButtonElement?.contains(target) && !headerDropDownElement?.contains(target)) {
      isHeaderOpen = false;
    }

    if (!footerButtonElement?.contains(target) && !footerDropDownElement?.contains(target)) {
      isFooterOpen = false;
    }

    const clicked_inside_anyMenu = dropDownMenuElements.some((el) => el?.contains(target));
    const clicked_inside_anyButton = menuButtonRefs.some((el) => el?.contains(target));

    if (!clicked_inside_anyMenu && !clicked_inside_anyButton) {
      isMenuOpenMap = {};
    }
  }

  /**
   * ヘッダードロップダウンを閉じる
   */
  function handleHeaderClose() {
    isHeaderOpen = false;
  }

  /**
   * フッタードロップダウンを閉じる
   */
  function handleFooterClose() {
    isFooterOpen = false;
  }

  /**
   * ヘッダーメニューの表示位置を、現在のボタンの位置から算出して更新
   */
  function calcHeaderMenuPosition() {
    if (!headerButtonElement) return;
    const rect = headerButtonElement.getBoundingClientRect();
    headerMenuPosition = { top: rect.top, left: rect.right };
  }

  /**
   * フッターメニューの表示位置を、現在のボタンの位置から算出して更新
   */
  function calcFooterMenuPosition() {
    if (!footerButtonElement) return;
    const rect = footerButtonElement.getBoundingClientRect();
    footerMenuPosition = { top: rect.top, left: rect.right };
  }

  /**
   * 指定したインデックスのメニューの開閉状態をトグル
   * @param index メニューのインデックス
   */
  function toggleMenu(index: number) {
    const is_currently_open = isMenuOpenMap[index] === true;

    isMenuOpenMap = is_currently_open ? { [index]: false } : { [index]: true };
  }
</script>

<svelte:window
  onclick={handleClose}
  onresize={() => {
    calcHeaderMenuPosition();
    calcFooterMenuPosition();
  }}
  onscroll={() => {
    calcHeaderMenuPosition();
    calcFooterMenuPosition();
  }}
/>

<div class={[className, 'flex flex-col justify-between h-full bg-base-surface-subarea-default min-h-screen']}>
  <div>
    <!-- Header -->
    <div class="p-2" bind:this={headerButtonElement}>
      <button
        class="flex items-center justify-between gap-2 p-2 rounded-md cursor-pointer hover:bg-base-container-subarea-accent/90"
        onclick={() => (isHeaderOpen = !isHeaderOpen)}
      >
        {#if headerMenu.image}
          <img class="size-8 rounded-md" src={headerMenu.image} alt={`${headerMenu.title}のアイコン`} />
        {:else}
          <UserRound class="rounded-md" size="2rem" />
        {/if}
        <div class="w-40 text-left">
          <div class="font-semibold text-base-foreground-default text-sm/[100%] mb-1">{headerMenu.title}</div>
          <div class="font-normal text-base-foreground-subarea-default text-xs/[100%]">{headerMenu.subTitle}</div>
        </div>
        <ChevronsUpDown class="text-base-foreground-subarea-default" size="1rem" />
      </button>
      {#if isHeaderOpen}
        <div
          class="fixed rounded-md shadow-md origin-top-left mt-0.5"
          style="top: {headerMenuPosition.top}px; left: {headerMenuPosition.left}px;"
          transition:scale={{ duration: 180, start: 0.8 }}
          bind:this={headerDropDownElement}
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
                  class="flex items-center justify-between w-full px-2 py-1.5 rounded-md text-left text-base-foreground-subarea-default text-sm hover:bg-base-container-subarea-accent/90"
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
    </div>
    <!-- Dropdown -->
    <div class="p-2">
      <div class="flex flex-col overflow-y-scroll">
        {#each menus as menu, index}
          <button
            class="flex items-center justify-between w-full p-2 rounded-md text-left text-base-foreground-subarea-default text-sm/[100%] transition-colors cursor-pointer hover:bg-base-container-subarea-accent/90"
            bind:this={menuButtonRefs[index]}
            onclick={() => {
              toggleMenu(index);
              const rect = menuButtonRefs[index]?.getBoundingClientRect();
              if (rect) {
                menuPosition = { top: rect.top, left: rect.right };
              }
            }}
          >
            {#if startContent}
              <div class="contents pointer-events-auto">{@render startContent()}</div>
            {/if}
            {menu.label}
            <Ellipsis class="text-base-foreground-subarea-default" size="1rem" />
          </button>

          {#if isMenuOpenMap[index]}
            <button
              class="fixed text-left origin-top-left mt-0.5"
              style="top: {menuPosition.top}px; left: {menuPosition.left}px"
              transition:scale={{ duration: 180, start: 0.8 }}
              bind:this={dropDownMenuElements[index]}
              onclick={() => {
                isMenuOpenMap = {};
              }}
            >
              <DropDownMenu class="!w-60" menus={menu.items}></DropDownMenu>
            </button>
          {/if}
        {/each}
      </div>
    </div>
  </div>
  <!-- Footer -->
  <div class="p-2" bind:this={footerButtonElement}>
    <button
      class="flex items-center justify-between gap-2 p-2 rounded-md cursor-pointer hover:bg-base-container-subarea-accent/90"
      onclick={() => (isFooterOpen = !isFooterOpen)}
    >
      {#if footerMenu.image}
        <img class="size-8 rounded-md" src={footerMenu.image} alt={`${footerMenu.title}のアイコン`} />
      {:else}
        <UserRound class="rounded-md" size="2rem" />
      {/if}
      <div class="w-40 text-left">
        <div class="font-semibold text-base-foreground-default text-sm/[100%] mb-1">{footerMenu.title}</div>
        <div class="font-normal text-base-foreground-subarea-default text-xs/[100%]">{footerMenu.subTitle}</div>
      </div>
      <ChevronsUpDown class="text-base-foreground-subarea-default" size="1rem" />
    </button>
    {#if isFooterOpen}
      <div
        style="bottom: 0px; left: {footerMenuPosition.left}px"
        class="fixed rounded-md shadow-md origin-bottom-left"
        transition:scale={{ duration: 180, start: 0.8 }}
        bind:this={footerDropDownElement}
      >
        <div class="w-64 px-2 py-1 bg-base-container-default border border-base-stroke-default rounded-md">
          <div class="flex items-center gap-2 py-2">
            {#if footerMenu.image}
              <img class="size-8 rounded-md" src={footerMenu.image} alt={`${footerMenu.title}のアイコン`} />
            {:else}
              <UserRound class="rounded-md" size="2rem" />
            {/if}
            <div class="text-left">
              <div class="font-bold text-base-foreground-default text-sm">{footerMenu.title}</div>
              <div class="text-base-foreground-subarea-default text-xs">{footerMenu.subTitle}</div>
            </div>
          </div>

          <Separator class="my-1" />

          <div class="flex flex-col">
            {#each footerMenu.menus as menu, i}
              <button
                class="flex items-center justify-between w-full px-2 py-1.5 rounded-md text-left text-base-foreground-subarea-default text-sm hover:bg-base-container-subarea-accent/90"
                onclick={handleFooterClose}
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
  </div>
</div>
