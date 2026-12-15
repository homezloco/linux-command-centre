<script lang="ts">
  import { ChevronLeft, ChevronRight } from 'lucide-svelte'

  export let sidebarCollapsed = $state(false)
  export let sidebarWidth = $state(280)
  export let sidebarCollapsedWidth = $state(64)

  function toggleSidebar(): void {
    sidebarCollapsed = !sidebarCollapsed
  }

  $: effectiveSidebarWidth = sidebarCollapsed ? sidebarCollapsedWidth : sidebarWidth
</script>

<div class="app-shell flex h-screen w-full overflow-hidden bg-background">
  <!-- Sidebar -->
  <aside
    class="flex-shrink-0 flex flex-col border-r border-border bg-card transition-all duration-200 ease-out"
    style:width="{effectiveSidebarWidth}px"
    style:min-width="{effectiveSidebarWidth}px"
  >
    <slot name="sidebar" {sidebarCollapsed} {toggleSidebar} />
  </aside>

  <!-- Main content area -->
  <main class="flex-1 flex flex-col overflow-hidden bg-background">
    <header class="app-header drag-region shrink-0 border-b border-border flex items-center gap-3 pl-5 h-12">
      <button
        type="button"
        class="no-drag shrink-0 p-1.5 rounded hover:bg-accent hover:text-accent-foreground transition-colors"
        aria-label={sidebarCollapsed ? 'Expand sidebar' : 'Collapse sidebar'}
        onclick={toggleSidebar}
      >
        {#if sidebarCollapsed}
          <ChevronRight size={16} class="text-muted-foreground" />
        {:else}
          <ChevronLeft size={16} class="text-muted-foreground" />
        {/if}
      </button>

      <div class="no-drag flex items-center gap-2.5 flex-1 min-w-0">
        <slot name="header-leading" />
      </div>

      <div class="no-drag shrink-0 flex items-center gap-2">
        <slot name="header-actions" />
      </div>
    </header>

    <div class="flex-1 min-h-0 overflow-hidden">
      <slot name="default" />
    </div>
  </main>
</div>

<style>
  .app-shell {
    display: flex;
    height: 100vh;
    width: 100vw;
    overflow: hidden;
  }

  /* Ensure smooth sidebar transitions */
  aside {
    transition: width 200ms ease-out, min-width 200ms ease-out;
  }

  /* Header drag region for window controls overlay */
  .drag-region {
    -webkit-app-region: drag;
  }

  .no-drag {
    -webkit-app-region: no-drag;
  }
</style>