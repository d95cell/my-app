<!--
@component
## 概要
- inputタグ radio のように、クリックなどのユーザー操作に対応する汎用的なボタンコンポーネントです

## 機能
- groupバインディングによる選択状態を共有します
- 見た目を変更するためのいくつかのスタイル用Propsが追加されています(詳細はPropsセクションを参照)

## Props
- isError: true の場合エラー時のスタイルを適用します
- disabled: 指定するとグレーアウトされ、クリック不可になります

## Usage
```svelte
<Radio name="radio_name" value="radio_value" />
```
-->

<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';
  import type { ClassValue, HTMLInputAttributes } from 'svelte/elements';

  export const radioBorderVariants = cva(
    'size-4 border border-base-stroke-default rounded-full outline-primary transition-shadow peer-focus-visible:hover:outline-[0.125rem] peer-focus-visible:outline-[0.125rem] peer-focus-visible:outline-offset-[0.125rem] peer-focus-visible:hover:outline-primary peer-focus-visible:outline-primary peer-focus-visible:hover:ring-[0.125rem] hover:ring-[0.25rem] peer-focus-visible:hover:ring-primary/20 hover:ring-primary/20',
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
    }
  );

  export const radioCircleVariants = cva(
    'absolute inset-[0.1875rem] size-2.5 rounded-full scale-0 peer-checked:pointer-events-none peer-checked:scale-100',
    {
      variants: {
        /** 操作できるかどうか */
        disabled: {
          true: ['opacity-50 pointer-events-none'],
          false: ['cursor-pointer'],
        },
        /** エラーかどうか */
        isError: {
          true: ['bg-destructive'],
          false: ['bg-primary'],
        },
      },
    }
  );

  export type RadioVariants = VariantProps<typeof radioCircleVariants>;

  export interface RadioProps extends RadioVariants, HTMLInputAttributes {
    /** グループ */
    group?: any;
    /** 値 */
    value?: any;
    /** クラス */
    class?: ClassValue;
  }
</script>

<script lang="ts">
  let {
    group = $bindable(''),
    isError = false,
    disabled = false,
    class: className,
    ...inputAttributes
  }: RadioProps = $props();

  let radioBorderVariantClass = $derived(
    radioBorderVariants({
      disabled,
      isError,
    })
  );

  let radioCircleVariantClass = $derived(
    radioCircleVariants({
      disabled,
      isError,
    })
  );
</script>

<label class={[className, 'relative block size-fit']}>
  <input class="peer sr-only" type="radio" bind:group {disabled} {...inputAttributes} />
  <div class={radioBorderVariantClass}></div>
  <div class={radioCircleVariantClass}></div>
</label>
