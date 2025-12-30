<!--
@component
## 概要
- textareaタグと同様に複数行のテキストを入力する際に使用されるコンポーネントです

## 機能
- 複数行のプレーンテキスト編集が可能です
- 見た目を変更するためのいくつかのスタイル用Propsが追加されています(詳細はPropsセクションを参照)

## Props
- isError: true の場合エラー時のスタイルを適用します
- readonly: 指定すると読み取り専用の状態です
- disabled: 指定するとグレーアウトされ、クリック不可になります

## Usage
```svelte
<Textarea placeholder="プレースホルダー" bind:value />
```
-->

<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';
  import type { ClassValue, HTMLTextareaAttributes } from 'svelte/elements';

  export const textareaVariants = cva(
    'w-full min-h-20 px-3 py-2 bg-base-container-default border border-base-stroke-default rounded-md text-base-foreground-default text-sm outline-primary transition-colors hover:bg-base-container-accent/90 placeholder:text-base-foreground-muted focus-visible:outline-[0.125rem] focus-visible:outline-offset-[0.125rem] focus-visible:outline-primary',
    {
      variants: {
        /** エラーかどうか */
        isError: {
          true: ['border-destructive'],
          false: [],
        },
        /** 操作できるかどうか */
        disabled: {
          true: ['opacity-50 cursor-not-allowed'],
          false: ['cursor-text'],
        },
        /** 読み取り専用かどうか */
        readonly: {
          true: ['opacity-50'],
          false: [],
        },
      },
      defaultVariants: {
        isError: false,
        disabled: false,
        readonly: false,
      },
    }
  );

  export type TextareaVariants = VariantProps<typeof textareaVariants>;

  export interface TextareaProps extends TextareaVariants, HTMLTextareaAttributes {
    /** クラス */
    class?: ClassValue;
  }
</script>

<script lang="ts">
  let {
    isError = false,
    disabled = false,
    readonly = false,
    class: className,
    value = $bindable(''),
    ...textareaAttributes
  }: TextareaProps = $props();

  let textareaVariantClass = $derived(
    textareaVariants({
      disabled,
      readonly,
      isError,
      class: className,
    })
  );
</script>

<textarea class={textareaVariantClass} {disabled} {readonly} {...textareaAttributes} bind:value></textarea>
