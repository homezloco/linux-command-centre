<script lang="ts">
	import { ChevronLeft, ChevronRight, Menu } from 'lucide-svelte'
	import { isSidebarCollapsed, toggleSidebarCollapsed } from '../stores/nav'

	interface Props {
		/** Show sidebar toggle button in header */
		showSidebarToggle?: boolean
	}
	let { showSidebarToggle = true }: Props = $props()

	// Internal state for sidebar width animation
	let sidebarWidth = $state(280)
	let sidebarCollapsedWidth = $state(64)

	function toggleSidebar(): void {
		toggleSidebarCollapsed()
	}

	$: {
		sidebarWidth = $isSidebarCollapsed ? sidebarCollapsedWidth : 280
	}
</script>

<div class="flex h-screen bg-background overflow-hidden">
	<!-- Sidebar -->
	<aside
		class="flex flex-col bg-card border-r border-border transition-all duration-200 ease-out overflow-hidden"
		style="width: {sidebarWidth}px; min-width: {sidebarWidth}px;"
		aria-label="Navigation sidebar"
	>
		<!-- Sidebar Header / Logo Area -->
		<div class="flex h-14 items-center justify-between px-3 border-b border-border shrink-0">
			{#if !$isSidebarCollapsed}
				<span class="font-semibold text-foreground truncate">Command Centre</span>
			{/if}
		</div>

		<!-- Sidebar Navigation Slot -->
		<nav class="flex-1 overflow-y-auto p-2" role="navigation" aria-label="Main navigation">
			<slot name="sidebar" />
		</nav>

		<!-- Sidebar Footer -->
		<div class="p-2 border-t border-border shrink-0">
			<slot name="sidebar-footer" />
		</div>
	</aside>

	<!-- Main Content Area -->
	<div class="flex flex-1 flex-col overflow-hidden min-w-0">
		<!-- Header Chrome -->
		<header class="flex h-14 items-center gap-2 px-4 border-b border-border bg-background/95 backdrop-blur supports-[backdrop-filter]:bg-background/60 shrink-0 z-10">
			{#if showSidebarToggle}
				<button
					type="button"
					onclick={toggleSidebar}
					class="flex h-8 w-8 items-center justify-center rounded-md text-muted-foreground hover:text-foreground hover:bg-accent transition-colors"
					aria-label={$isSidebarCollapsed ? 'Expand sidebar' : 'Collapse sidebar'}
					aria-expanded={!$isSidebarCollapsed}
				>
					{#if $isSidebarCollapsed}
						<ChevronRight size={18} />
					{:else}
						<ChevronLeft size={18} />
					{/if}
				</button>
			{/if}

			<!-- Header Leading Slot (e.g., page title, breadcrumbs) -->
			<slot name="header-leading" />

			<div class="flex-1" />

			<!-- Header Actions Slot (e.g., command palette, user menu) -->
			<slot name="header-actions" />
		</header>

		<!-- Main Content -->
		<main class="flex-1 overflow-auto p-4" role="main">
			<slot />
		</main>
	</div>
</div>