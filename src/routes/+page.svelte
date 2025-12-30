<script lang="ts">
	import Button from '$lib/components/atoms/Button.svelte';
	import Checkbox from '$lib/components/atoms/Checkbox.svelte';
	import Input from '$lib/components/atoms/Input.svelte';
	import Label from '$lib/components/atoms/Label.svelte';
	import SegmentedControl from '$lib/components/atoms/SegmentedControl.svelte';
	import Separator from '$lib/components/atoms/Separator.svelte';
	import Tabs from '$lib/components/atoms/Tabs.svelte';

	type Task = { text: string; isDone: boolean };
	let task = $state('');
	let taskItems = $state<Task[]>([]);
	$inspect('🚀', 'taskItems', taskItems);
	let isDone = $state(false);
	// 編集
	let editingIndex = $state<number | null>(null);
	let editingText = $state('');

	let segmentedControls = [
		{ id: 1, label: '未完了のタスク' },
		{ id: 2, label: '完了したタスク' }
	];

	let selectedList = $state(1);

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

	// 編集
	function startEdit(index: number) {
		editingIndex = index;
		editingText = taskItems[index].text;
	}

	// 編集の保存
	function saveEdit() {
		if (editingIndex !== null) {
			taskItems[editingIndex].text = editingText;
			editingIndex = null;
			editingText = '';
			saveTasksToStorage();
		}
	}

	// 編集キャンセル関数
	function cancelEdit() {
		editingIndex = null;
		editingText = '';
	}
</script>

<main>
	<h1 class="my-2 text-center text-lg">TodoList</h1>
	<Label class="w-full px-2">
		<div class="not-first: mb-2">TOを入力してください</div>
		<div class="flex size-full gap-2">
			<Input
				class="flex-1"
				type="text"
				placeholder="筋トレ"
				bind:value={task}
				onkeydown={(e) => (e.key === 'Enter' && !e.isComposing ? addTask() : null)}
			></Input>
			<Button type="button" onclick={addTask}>追加</Button>
		</div>
	</Label>
	<div class="my-4 px-2">
		<Separator />
	</div>
	<SegmentedControl
		class="mb-2 flex justify-center"
		{segmentedControls}
		bind:value={selectedList}
	/>

	<!-- 表示切り替え -->
	{#if selectedList === 1}
		<div class="p-4">
			<div class="mb-2 text-2xl font-bold">やること</div>
			<div class="h-70 overflow-y-auto">
				{#each taskItems as taskItem, index}
					{#if !taskItem.isDone}
						<div class="mb-2 flex flex-col">
							<Label>
								<div class="flex items-center gap-2">
									<Checkbox bind:checked={taskItem.isDone} />
									<div class="text-lg">{taskItem.text}</div>
								</div>
							</Label>
						</div>
					{/if}
				{/each}
			</div>
		</div>
	{:else if selectedList === 2}
		<div class="p-4">
			<div class="mb-2 text-2xl font-bold">終わったこと</div>
			<div class="h-70 overflow-y-auto">
				{#each taskItems as taskItem, index}
					{#if taskItem.isDone}
						<div class="mb-2 flex flex-col">
							<Label>
								<div class="flex items-center gap-2">
									<Checkbox bind:checked={taskItem.isDone} />
									<div class="text-lg">{taskItem.text}</div>
								</div>
							</Label>
						</div>
					{/if}
				{/each}
			</div>
		</div>
	{/if}
	<div class="flex justify-center gap-4 p-4 text-center">
		<Button variant="danger">全部削除する</Button>
		<Button onclick={saveEdit}>編集を保存する</Button>
	</div>
</main>
