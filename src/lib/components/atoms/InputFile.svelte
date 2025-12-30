<!--
@component
## 概要
- ファイルを選択するコンポーネントです

## 機能
- ユーザーが一つまたは複数のファイルを端末のストレージから選択することできます
- 複数の場合は multiple 属性が必要です
- 見た目を変更するためのいくつかのスタイル用Propsが追加されています(詳細はPropsセクションを参照)

## Props
- isError: true の場合エラー時のスタイルを適用します
- disabled: 指定するとグレーアウトされ、クリック不可になります

## Usage
```svelte
// 単一
<InputFile bind:files />
// 複数
<InputFile multiple bind:files />
```
-->

<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';
  import type { ClassValue, HTMLInputAttributes } from 'svelte/elements';

  export const inputFileVariants = cva(
    'w-full min-h-10 px-[0.6875rem] py-2 border border-base-stroke-default rounded-md font-normal text-base-foreground-default text-base-foreground-muted text-sm outline-primary transition-colors file:px-2 hover:bg-base-container-accent/90 active:border-base-stroke-default file:font-medium file:text-base-foreground-default placeholder:text-base-foreground-muted focus-visible:outline-[0.125rem] focus-visible:outline-offset-[0.125rem] focus-visible:outline-primary file:mr-0',
    {
      variants: {
        /** 操作できるかどうか */
        disabled: {
          true: ['opacity-50 cursor-not-allowed file:cursor-not-allowed'],
          false: ['cursor-pointer file:cursor-pointer'],
        },
        /** エラーかどうか */
        isError: {
          true: ['border-destructive'],
          false: [],
        },
      },
      defaultVariants: {
        disabled: false,
        isError: false,
      },
    }
  );

  export type InputFileVariants = VariantProps<typeof inputFileVariants>;

  export interface InputFileProps extends InputFileVariants, HTMLInputAttributes {
    /** クラス */
    class?: ClassValue;
    /** 選択したファイル */
    files?: FileList;
  }
</script>

<script lang="ts">
  let { isError = false, class: className, files = $bindable(), ...inputAttributes }: InputFileProps = $props();

  let inputFileVariantClass = $derived(
    inputFileVariants({
      disabled: inputAttributes.disabled,
      class: className,
      isError,
    })
  );
</script>

<input class={inputFileVariantClass} type="file" {...inputAttributes} bind:files />
