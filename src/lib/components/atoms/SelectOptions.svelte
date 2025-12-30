<!--
@component
## 概要
- Select コンポーネント内で使用される選択肢リスト部分の UI コンポーネントです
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
  <SelectOptions {options} value={selectValue} {onSelect} />
</Select>
```
-->

<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';

  export const selectOptionsVariants = cva(
    'relative flex items-center py-1.5 px-4 rounded-xs text-[0.875rem] focus:outline-none focus:bg-base-container-accent',
  );
  export type SelectOptionsVariants = VariantProps<typeof selectOptionsVariants>;
  export type SelectedValue<T extends boolean> = T extends true ? string[] : string;

  export interface SelectOptionsProps<T extends boolean = false> extends SelectOptionsVariants {
    /** 複数選択を有効にするかどうか */
    useMulti?: T;
    /** 表示する選択肢のリスト */
    options?: string[];
    /** 現在選択されている値 */
    value?: SelectedValue<T>;
    onSelect?: (option: any) => void;
  }
</script>

<script lang="ts">
  import { Check } from '@lucide/svelte';

  let {
    useMulti = false,
    options = [],
    value = useMulti ? [] : '',
    onSelect = () => {},
  }: SelectOptionsProps<boolean> = $props();

  function onKeydown(e: KeyboardEvent, option: string) {
    const target = e.currentTarget as HTMLElement;

    if (e.key === 'Enter') {
      onSelect(option);
      target.blur();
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
      if (options.some((option) => value === option)) return;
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

{#each options as option, i}
  <div
    class={selectOptionsVariants()}
    onclick={(e) => handleSelect(e, option)}
    tabindex="0"
    role="option"
    onkeydown={(e) => onKeydown(e, option)}
    onmouseenter={(e) => onMouseenterFocus(e)}
    onmouseleave={(e) => onMouseleaveBlur(e)}
    use:focusOnMount={i === 0}
    aria-selected={isSelected(option)}
  >
    {#if isSelected(option)}
      <div class="absolute top-2 left-4">
        <Check class="size-4 text-base-foreground-default mr-2 shrink-0 grow-0"></Check>
      </div>
    {/if}
    <div class="pl-6 text-base-foreground-default">{option}</div>
  </div>
{/each}
