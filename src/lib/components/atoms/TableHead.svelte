<!--
@component
## 概要
- thタグのように、テーブルのヘッダーセルを表す汎用的なコンポーネントです

## 機能
- thタグとして動作し、テーブルのヘッダーセルとして使用できます

## Props
- size: セルのサイズを指定できます

## Usage
```svelte
<Table>
  <tbody>
    <tr>
      <TableHead size="s">テーブルデータ</TableHead>
    </tr>
  </tbody>
</Table>
```
-->
<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';
  import type { Snippet } from 'svelte';
  import type { ClassValue } from 'svelte/elements';

  export const tableHeadVariants = cva(
    'border-b border-b-base-stroke-default text-left text-base-foreground-muted text-sm font-medium transition',
    {
      variants: {
        /** セルのサイズ */
        size: {
          small: ['px-4 py-[0.84rem]'],
          medium: ['px-4 py-[1.6rem]'],
          large: ['px-4 py-[2.3rem]'],
        },
      },
      defaultVariants: {
        size: 'medium',
      },
    },
  );

  export type TableVariants = VariantProps<typeof tableHeadVariants>;

  export interface TableHeadProps extends TableVariants {
    /** クラス */
    class?: ClassValue;
    children?: Snippet<[]>;
    /** ボタンが押されたときのハンドラ */
    onClick?: () => void;
  }
</script>

<script lang="ts">
  let { size, children, class: className, onClick = () => {} }: TableHeadProps = $props();

  let thVariantClass = $derived(
    tableHeadVariants({
      size,
      class: className,
    }),
  );
</script>

<th class={thVariantClass} onclick={onClick}>
  {@render children?.()}
</th>
