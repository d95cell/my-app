<!--
@component
## 概要
- Webサイトやアプリケーション全体を通じて常に表示される主要なナビゲーションメニューです

## 機能
- 渡した配列をメニューとして表示できる

## Props
- menus: メニューとして表示する値の配列
- direction: メニューを表示する方向

## Usage
```svelte
  <GlobalNavigation {menus} />
```
-->

<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';
  import type { ClassValue } from 'svelte/elements';
  import { type Snippet } from 'svelte';

  export const globalNavigationVariants = cva('relative flex items-center w-full gap-1', {
    variants: {
      /** メニューをどちらに寄せるか */
      direction: {
        left: ['justify-start'],
        right: ['justify-end'],
      },
    },
    defaultVariants: {
      direction: 'left',
    },
  });

  export const globalNavigationItemVariants = cva(
    'relative block py-2.5 group cursor-pointer focus-visible:outline-none',
    {
      variants: {
        /** 操作できるかどうか */
        current: {
          true: [
            'text-primary before:absolute before:inset-x-0 before:bottom-0 before:block before:content-[""] before:w-[calc(100%-1rem)] before:h-0.5 before:bg-primary before:rounded-t-[1px] before:mx-auto',
          ],
          false: [],
        },
        /** 操作できるかどうか */
        disabled: {
          true: ['opacity-50 pointer-events-none'],
          false: [],
        },
      },
    }
  );

  export const menuContainerVariants = cva(
    'absolute top-full left-0 grid w-full gap-3 p-6 bg-base-container-default border border-base-stroke-default rounded-md shadow-lg text-sm origin-top'
  );

  export interface GlobalNavigationProps extends GlobalNavigationVariants {
    /** メニューとして表示したい要素の配列 */
    menus: GlobalNavigationItem[];
    /** 現在の階層かどうか */
    currentIndex?: any;
    class?: ClassValue;
    children?: Snippet<[GlobalNavigationItem, number]>;
  }

  export interface GlobalNavigationItem {
    /** メニューのid */
    id?: any;
    /** メニューのラベル */
    label: string;
    /** 遷移先の指定 */
    link?: GlobalNavigationLink;
    /** 操作できるかどうか */
    disabled?: boolean;
    /** コンテンツがあるか */
    hasSubMenu?: boolean;
  }

  export interface GlobalNavigationLink {
    /** 遷移するリンク先 */
    href: string;
    /** 別タブで開くかどうか */
    blank?: boolean;
  }

  export type GlobalNavigationVariants = VariantProps<typeof globalNavigationVariants>;
</script>

<script lang="ts">
  import { scale } from 'svelte/transition';
  import { ChevronUp } from '@lucide/svelte';

  let { menus, currentIndex, direction = 'left', class: className, children }: GlobalNavigationProps = $props();

  let subMenuElement = $state<HTMLElement>();
  let openMenuTriggerElement = $state<HTMLElement>();
  let openMenuItem = $state.raw<GlobalNavigationItem>();

  let globalNavigationVariantsClass = $derived(
    globalNavigationVariants({
      direction: direction,
    })
  );

  /**
   * サブメニュー領域外をクリックした際にメニューを閉じるハンドラ。
   * @param {MouseEvent} e - ドキュメント全体で発生したクリックイベント
   */
  function handleClickOutside(e: MouseEvent) {
    if (!(e.target instanceof Node)) return;
    if (subMenuElement && subMenuElement.contains(e.target)) {
      return;
    }
    if (openMenuTriggerElement && openMenuTriggerElement.contains(e.target)) {
      return;
    }
    closeMenu();
  }

  /** サブメニューを閉じる */
  function closeMenu() {
    openMenuItem = undefined;
    openMenuTriggerElement = undefined;
    subMenuElement = undefined;
  }

  /** Escapeキーでサブメニューを閉じる */
  function handleKeyDown(e: KeyboardEvent) {
    if (e.key === 'Escape') {
      openMenuItem = undefined;
    }
  }

  /** サブメニューを開く */
  function onClickMenu(item: GlobalNavigationItem, e: MouseEvent) {
    if (item.hasSubMenu) {
      if (openMenuItem === item) {
        closeMenu();
        return;
      }

      if (e.currentTarget instanceof HTMLElement) {
        openMenuTriggerElement = e.currentTarget;
      } else {
        openMenuTriggerElement = undefined;
      }

      openMenuItem = item;
      return;
    }

    closeMenu();
  }
</script>

<svelte:document onkeydown={handleKeyDown} onclick={handleClickOutside} />

<nav class={[className]}>
  <ul class={globalNavigationVariantsClass}>
    {#each menus as item, index}
      <li class="relative">
        {#if item.hasSubMenu}
          <button
            class={globalNavigationItemVariants({
              current: index === currentIndex,
              disabled: item.disabled,
            })}
            onclick={(e) => onClickMenu(item, e)}
            disabled={item.disabled}
          >
            {@render menuContent()}
          </button>
        {:else}
          <a
            href={item.link?.href}
            target={item.link?.blank ? '_blank' : '_self'}
            class={globalNavigationItemVariants({
              current: index === currentIndex,
              disabled: item.disabled,
            })}
          >
            {@render menuContent()}
          </a>
        {/if}
        {#snippet menuContent()}
          <div
            class={[
              'flex items-center gap-1 px-3 py-2 rounded-md text-sm outline-primary transition-[background-color] group-focus-visible:outline-[0.125rem] group-focus-visible:outline-offset-[0.125rem]',
              openMenuItem === item
                ? 'bg-primary/10 group-hover:bg-primary/20'
                : 'group-hover:bg-base-container-accent/90 active:bg-base-container-accent/90',
            ]}
          >
            {item.label}
            {#if item.hasSubMenu}
              <ChevronUp
                class={['transition-transform', openMenuItem === item ? 'rotate-0' : '-rotate-180']}
                size="1rem"
              />
            {/if}
          </div>
        {/snippet}
      </li>
      {#if openMenuItem === item && item.hasSubMenu}
        <div
          class={menuContainerVariants()}
          bind:this={subMenuElement}
          transition:scale={{ start: 0.98, opacity: 0, duration: 100 }}
        >
          {@render children?.(item, index)}
        </div>
      {/if}
    {/each}
  </ul>
</nav>
