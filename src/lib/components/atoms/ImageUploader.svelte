<!--
@component
## 概要
- 画像ファイルを選択・プレビューするコンポーネントです

## 機能
- ユーザーが画像ファイルを端末から選択できます
- 選択された画像のプレビューを表示します
- スロットを用いて未選択時と選択後の表示を切り替えできます

## Props
- isError: true の場合エラー時のスタイルを適用します
- disabled: 指定するとグレーアウトされ、クリック不可になります
- src: 選択済み画像のURLをバインドできます
- readonly: 画像の選択はできませんがプレビューは表示されます

## Usage
```svelte
<ImageUploader bind:src>
  {#if src}
    <img src={src} alt="preview" class="w-32 h-32 rounded-md object-cover" />
  {:else}
    <span>画像を選択</span>
  {/if}
</ImageUploader>
```
-->

<script module lang="ts">
  import { cva, type VariantProps } from 'class-variance-authority';
  import type { Snippet } from 'svelte';
  import type { ClassValue, HTMLInputAttributes } from 'svelte/elements';

  export const imageUploaderVariants = cva(
    'relative flex items-center justify-center min-h-4 text-base-foreground-muted text-sm group overflow-hidden outline-primary transition-colors cursor-pointer',
    {
      variants: {
        /** 操作できるかどうか */
        disabled: {
          true: ['opacity-50 pointer-events-none'],
          false: ['active:bg-base-container-accent hover:bg-base-container-accent/90'],
        },
        /** エラーかどうか */
        isError: {
          true: ['border-destructive'],
          false: [],
        },
        /** 画像が選択されているかどうか */
        filled: {
          true: ['!border-none text-base-foreground-default'],
          false: [],
        },
        /** 読み取り専用かどうか */
        readonly: {
          true: ['pointer-events-none'],
          false: [],
        },
        /** 編集可能かどうか */
        isEditable: {
          true: ['hover:bg-base-foreground-muted/50'],
          false: [],
        },
      },
      defaultVariants: {
        disabled: false,
        isError: false,
        filled: false,
        readonly: false,
        isEditable: false,
      },
    }
  );

  export type ImageUploaderVariants = VariantProps<typeof imageUploaderVariants>;

  export interface ImageUploaderProps extends ImageUploaderVariants, HTMLInputAttributes {
    /** クラス */
    class?: ClassValue;
    /** 選択された画像のURL */
    src: string | null;
    /** 選択したファイル */
    files?: FileList | null;
    /** エラー状態のスタイルを適用するか */
    isError?: boolean;
    /** 読み取り専用モード */
    readonly?: boolean;
    /** 画像が変更されたときのコールバック */
    onChange?: (src: string | null) => void;
    children?: Snippet<[]>;
  }
</script>

<script lang="ts">
  import { ImagePlus, Pen } from '@lucide/svelte';

  let {
    isError = false,
    readonly = false,
    class: className,
    src = $bindable(null),
    files = $bindable(null),
    onChange,
    children,
    ...inputAttributes
  }: ImageUploaderProps = $props();

  let hasSrc = $derived(!!src);
  let isNotEditable = readonly || inputAttributes.disabled;
  let isEditable = $derived(hasSrc && !isNotEditable);
  let fileInput: HTMLInputElement;

  let imageUploaderVariantClass = $derived(
    imageUploaderVariants({
      disabled: inputAttributes.disabled,
      isError,
      readonly,
      filled: !!src,
      class: className,
      isEditable,
    })
  );

  let isDragging = $state(false);

  function handleChange(e: Event) {
    const input = e.target;
    if (!(input instanceof HTMLInputElement)) return;
    handleFiles(input.files);
  }

  // ファイルリストから最初のファイルを取得し、URLを生成してsrcに設定
  function handleFiles(fileList: FileList | null) {
    const file = fileList?.[0];
    src = file ? URL.createObjectURL(file) : null;
    onChange?.(src);
  }

  // ドラッグ＆ドロップイベントのハンドラ
  function handleDrop(e: DragEvent) {
    e.preventDefault();
    isDragging = false;
    if (readonly || inputAttributes.disabled) return;
    handleFiles(e.dataTransfer?.files ?? null);
  }

  // ドラッグオーバーイベントのハンドラ
  function handleDragOver(e: DragEvent) {
    e.preventDefault();
    if (!readonly && !inputAttributes.disabled) isDragging = true;
  }

  // ドラッグリーブイベントのハンドラ
  function handleDragLeave(e: DragEvent) {
    e.preventDefault();
    isDragging = false;
  }
</script>

<button
  class={[imageUploaderVariantClass, !children && 'rounded-full']}
  type="button"
  onclick={() => fileInput?.click()}
  ondrop={handleDrop}
  ondragover={handleDragOver}
  ondragleave={handleDragLeave}
  disabled={inputAttributes.disabled}
>
  <input
    class="sr-only cursor-pointer"
    tabindex="-1"
    aria-hidden="true"
    type="file"
    accept="image/*"
    bind:this={fileInput}
    bind:files
    onchange={handleChange}
    {...inputAttributes}
  />
  <div class="relative grid place-content-center">
    {#if isEditable}
      <div
        class="absolute inset-0 flex items-center justify-center size-full bg-warning-on-fill/50 opacity-0 transition-opacity duration-200 group-hover:opacity-100"
      >
        <Pen class="text-base-foreground-on-fill-bright" />
      </div>
    {/if}
    {#if children}
      {@render children?.()}
    {:else if src}
      <img class="size-20 rounded-full object-cover" {src} alt="preview" />
    {:else}
      <div
        class={[
          'flex items-center justify-center size-20 border border-dashed rounded-full',
          isError ? 'border-destructive' : 'border-base-stroke-default',
        ]}
      >
        <ImagePlus class="object-contain text-base-foreground-subtle" size="1.5rem" />
      </div>
    {/if}
  </div>
</button>
