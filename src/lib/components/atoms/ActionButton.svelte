<!-- TODO: @component、variantsはリリース時に記載する -->
<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';
  import type { Snippet } from 'svelte';
  import type { HTMLButtonAttributes } from 'svelte/elements';

  export const actionButtonVariants = cva(
    'block items-center gap-2 rounded-md text-sm leading-tight text-base-foreground-subtle transition-colors cursor-pointer outline-primary hover:bg-[#27272A]/90 focus-visible:outline-primary focus-visible:outline-[0.125rem] focus-visible:outline-offset-[0.125rem]',
    {
      variants: {
        /** ボタンのサイズ */
        size: {
          small: ['p-1 size-6'],
          medium: ['p-2 size-8'],
          large: ['p-4 size-10'],
        },
        /** 操作できるかどうか */
        disabled: {
          true: ['opacity-50 pointer-events-none'],
          false: [],
        },
      },
      defaultVariants: {
        size: 'medium',
      },
    },
  );

  export type ActionButtonVariants = VariantProps<typeof actionButtonVariants>;

  export interface ButtonProps extends ActionButtonVariants, HTMLButtonAttributes {
    /** クラス */
    class?: string;
    children?: Snippet<[]>;
  }
</script>

<script lang="ts">
  let { size, class: className = '', children, ...actionButtonAttributes }: ButtonProps = $props();

  let actionButtonVariantClass = $derived(actionButtonVariants({
    disabled: actionButtonAttributes.disabled,
    size: size,
    class: className,
  }));
</script>

<button class={actionButtonVariantClass} {...actionButtonAttributes}>
  {@render children?.()}
</button>
