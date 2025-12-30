<!--
@component
## 概要
- Select コンポーネント内で使用される選択肢リスト部分の UI コンポーネントです
- 選択肢をグループで整理して表示することができます
- 単一選択または複数選択に対応しています

## 機能
- props で渡された options を表示し、選択操作が可能
- 単一・複数選択切り替えのためのPropsが追加されています(詳細はPropsを参照)

## Props
- useMulti: 複数選択を有効にするかどうか
- options: 表示する選択肢のリスト
- value: 現在選択されている値
- onSelect: オプションが選択されたときのコールバック関数

## Usage
```svelte
<Select id="preview_combobox" bind:value={selectValue} placeholder="選択してください">
  <SelectGroupOptions {options} value={selectValue} {onSelect} />
</Select>
```
-->

<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';

  export const selectGroupOptionsVariants = cva(
    'relative flex items-center pl-10 py-1.5 focus:outline-none focus:bg-base-container-accent',
  );
  
  export type SelectGroupOptionsVariants = VariantProps<typeof selectGroupOptionsVariants>;
  export type SelectedValue<T extends boolean> = T extends true ? string[] : string;

  export interface SelectGroupOptionsProps<T extends boolean = false> extends SelectGroupOptionsVariants {
    /** 複数選択を有効にするかどうか */
    useMulti?: T;
    /** 表示する選択肢のリスト */
    options?: { label: string; items: string[] }[];
    /** 現在選択されている値 */
    value?: SelectedValue<T>;
    onSelect?: (option: any) => void;
  }
</script>

<script lang="ts">
  import { Check } from '@lucide/svelte';
  import Label from './Label.svelte';

  let {
    useMulti = false,
    options = [{ label: '', items: [] }],
    value = useMulti ? [] : '',
    onSelect = () => {},
  }: SelectGroupOptionsProps<boolean> = $props();

  function onKeydown(e: KeyboardEvent, option: string) {
    const target = e.currentTarget as HTMLElement;

    if (e.key === 'Enter') {
      onSelect(option);
      target.blur();
    } else if (e.key === 'ArrowDown') {
      e.preventDefault();
      let next = target.nextElementSibling as HTMLElement;
      while (next && next.tabIndex !== 0) {
        next = next.nextElementSibling as HTMLElement;
      }
      next?.focus();
    } else if (e.key === 'ArrowUp') {
      e.preventDefault();
      let prev = target.previousElementSibling as HTMLElement;
      while (prev && prev.tabIndex !== 0) {
        prev = prev.previousElementSibling as HTMLElement;
      }
      prev?.focus();
    }
  }

  function isSelected(option: string): boolean {
    if (useMulti) {
      return value.includes(option);
    } else {
      return value === option;
    }
  }

  function focusOnMount(node: HTMLElement, is_first: boolean) {
    if (useMulti) {
      if (!is_first) return;
      node.focus();
    } else {
      if (options.some((option) => option.items.some((item) => item === value))) return;
      if (is_first) node.focus();
    }
  }

  function handleSelect(e: MouseEvent, option: string) {
    const target = e.currentTarget as HTMLElement;

    onSelect(option);
    target.blur();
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

{#each options as option, container_index}
  <Label class="py-1.5 pl-4 text-base-foreground-default font-bold">{option.label}</Label>
  {#each option.items as item, index}
    <div
      class={selectGroupOptionsVariants()}
      onclick={(e) => handleSelect(e, item)}
      tabindex="0"
      role="option"
      onkeydown={(e) => onKeydown(e, item)}
      onmouseenter={(e) => onMouseenterFocus(e)}
      onmouseleave={(e) => onMouseleaveBlur(e)}
      use:focusOnMount={container_index === 0 && index === 0}
      aria-selected={isSelected(item)}
    >
      {#if isSelected(item)}
        <div class="absolute top-2 left-4">
          <Check class="size-4 text-base-foreground-default shrink-0 grow-0"></Check>
        </div>
      {/if}

      <div class="text-base-foreground-default text-[0.875rem]">{item}</div>
    </div>
  {/each}
{/each}
