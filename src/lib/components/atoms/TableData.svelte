<!--
@component
## 概要
- tdタグのようにテーブルのセルを表す汎用的なコンポーネントです

## 機能
- tdタグのように機能し、内容をスロットで柔軟に挿入できます
- セルのサイズを指定したり複数列にまたがるセルを指定するためのPropsが追加されています（詳細はPropsセクションを参照）

## Props
- size: セルのサイズを指定できます
- colspan: セルがまたがる列数を指定します

## Usage
```svelte
<Table>
  <tbody>
    <tr>
      <TableData size="s">テーブルデータ</TableData>
    </tr>
  </tbody>
</Table>
```
-->

<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';
  import type { Snippet } from 'svelte';
  import type { ClassValue } from 'svelte/elements';

  export const tableDateVariants = cva(
    'border-b border-b-base-stroke-default text-base-foreground-default text-sm transition first:font-semibold',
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

  export type TableVariants = VariantProps<typeof tableDateVariants>;

  export interface TableDataProps extends TableVariants {
    /** セルがまたがる列数 */
    colspan?: number;
    /** クラス */
    class?: ClassValue;
    children?: Snippet<[]>;
  }
</script>

<script lang="ts">
  let { size, colspan, children, class: className }: TableDataProps = $props();

  let tdVariantClass = $derived(
    tableDateVariants({
      size,
      class: className,
    }),
  );
</script>

<td class={tdVariantClass} {colspan}>
  {@render children?.()}
</td>
