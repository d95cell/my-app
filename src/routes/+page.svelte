<script lang="ts">
	import Button from '$lib/components/atoms/Button.svelte';
	import Input from '$lib/components/atoms/Input.svelte';
	import Label from '$lib/components/atoms/Label.svelte';
	import SegmentedControl from '$lib/components/atoms/SegmentedControl.svelte';
	import Separator from '$lib/components/atoms/Separator.svelte';
	import Dialog from '$lib/components/modals/Dialog.svelte';
	import Toast from '$lib/components/items/Toast.svelte';
	import Tabs from '$lib/components/atoms/Tabs.svelte';

	type Task = { text: string; isDone: boolean };

	type ToastPayload = {
		label: string;
		description: string;
	};

	let toasts: { show: boolean; label: string; description: string; key: Symbol }[] = $state([]);

	$effect(() => {
		const temp = toasts.filter((t) => t.show);
		if (temp.length !== toasts.length) {
			toasts = temp;
		}
	});

	let isOpen = $state(false);

	function openDialog(e: MouseEvent) {
		e.preventDefault();
		e.stopPropagation();
		isOpen = !isOpen;
	}

	let task = $state('');
	let taskItems = $state<Task[]>([]);
	$inspect('🚀', 'taskItems', taskItems);

	let tabs = [
		{ id: 1, label: 'TODO' },
		{ id: 2, label: 'DONE' }
	];

	let selectedList: string | number = $state(1);

	function handleClick(result: boolean) {
		if (result) {
			isOpen = !isOpen;
			allRemoveTask();
		} else {
			isOpen = !isOpen;
		}
	}

	function addToast({ label, description }: ToastPayload) {
		toasts.push({
			show: true,
			label,
			description,
			key: Symbol()
		});
	}

	// 保存
	function saveTasksToStorage() {
		if (taskItems.length === 0) {
			localStorage.removeItem('tasks');
		} else {
			localStorage.setItem('tasks', JSON.stringify(taskItems));
		}
	}

	$effect(() => {
		const saved = localStorage.getItem('tasks');
		if (saved) {
			taskItems = JSON.parse(saved);
		}
	});

	// データの追加
	function addTask() {
		if (task.trim() === '') return;
		taskItems.push({
			text: task,
			isDone: false
		});
		task = '';
		saveTasksToStorage();
	}

	// データの削除
	function removeTask(index: number) {
		taskItems.splice(index, 1);
		saveTasksToStorage();
	}

	// 全部のデータの削除
	function allRemoveTask() {
		taskItems.splice(0, taskItems.length);
		isOpen = false;
		saveTasksToStorage();
	}

	function resetZoom() {
		const meta = document.querySelector('meta[name=viewport]');
		if (!meta) return;

		// 現在の content を取得
		const original = meta.getAttribute('content') ?? '';

		// scale をリセットして即時ズームを戻す
		meta.setAttribute('content', original + ', maximum-scale=1');

		// 少し待って元に戻す（ユーザーの拡大を再び許可）
		setTimeout(() => {
			meta.setAttribute('content', original);
		}, 300);
	}
</script>

<main class="mx-auto flex h-screen max-w-120 flex-col px-2 py-4">
	<h1 class="mb-2 text-center text-3xl font-bold">TODO LIST</h1>

	<Separator class="my-4" />

	<Label class="w-full">
		<div class="mb-2 text-base font-bold">TODOを入力してください</div>
		<div class="flex gap-2">
			<Input
				type="text"
				placeholder="筋トレ"
				bind:value={task}
				onkeydown={(e) => (e.key === 'Enter' && !e.isComposing ? addTask() : null)}
				onblur={resetZoom}
			/>
			<Button class="shrink-0" type="button" onclick={addTask}>ADD</Button>
		</div>
	</Label>

	<Separator class="my-4" />

	<Tabs
		class="mb-4 justify-center"
		{tabs}
		currentTabId={selectedList}
		onChange={(tab) => (selectedList = tab.id)}
	/>

	<div class="flex flex-1 flex-col overflow-hidden">
		{#if selectedList === 1}
			<div class="mb-2 text-center text-2xl font-bold">TODO LIST</div>
			<div class="flex-1 overflow-y-auto p-2 text-center">
				{#each taskItems as taskItem, index}
					{#if !taskItem.isDone}
						<div class="mb-2 flex flex-col">
							<div class="flex w-full items-center justify-between gap-2">
								<div class="text-lg">{taskItem.text}</div>
								<div>
									<Button variant="danger" size="small" onclick={() => removeTask(index)}
										>DELETE</Button
									>
									<Button
										variant="success"
										size="small"
										onclick={() => {
											taskItem.isDone = true;
											saveTasksToStorage();
											addToast({
												label: 'お疲れ様です',
												description: `${taskItem.text}が完了しました`
											});
										}}>DONE</Button
									>
								</div>
							</div>
						</div>
					{/if}
				{/each}
			</div>
		{:else if selectedList === 2}
			<div class="mb-2 text-center text-2xl font-bold">DONE LIST</div>
			<div class="flex-1 overflow-y-auto p-2 text-center">
				{#each taskItems as taskItem, index}
					{#if taskItem.isDone}
						<div class="mb-2 flex flex-col">
							<div class="flex w-full items-center justify-between gap-2">
								<div class="text-lg">{taskItem.text}</div>
								<Button variant="danger" size="small" onclick={() => removeTask(index)}
									>DELETE</Button
								>
							</div>
						</div>
					{/if}
				{/each}
			</div>
		{/if}
	</div>

	<Separator class="my-4" />

	<Button onclick={openDialog} variant="danger">ALL DELETE</Button>

	<Dialog
		class="m-auto w-[80vw] max-w-lg"
		bind:open={isOpen}
		onClick={(result) => handleClick(result)}
		positiveText="はい"
		negativeText="いいえ"
	>
		<div class="flex flex-col gap-2">
			<p class="text-sm max-md:text-center">本当に全て削除していいですか？</p>
		</div>
	</Dialog>
	{#each toasts as toast, i (toast.key)}
		<div
			class="fixed top-8 right-4 z-50 origin-top transition-all {toasts.length - i > 3
				? 'hidden'
				: ''}"
			style="transform: scale({Math.max(0.3, 1 - (toasts.length - i) / 10)}) translateY({-(
				(toasts.length - i) *
				10
			)}px);"
		>
			<Toast
				bind:open={toast.show}
				duration={3000}
				transitionParams={{ duration: 350, x: 20 }}
				hideCloseButton
			>
				<div class="text-left">
					<div class="mb-2 text-lg font-semibold text-base-foreground-default">{toast.label}</div>
					<div class="text-base-foreground-muted">{toast.description}</div>
				</div>
			</Toast>
		</div>
	{/each}
</main>
