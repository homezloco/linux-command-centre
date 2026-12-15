<script lang="ts">
  import { onMount } from 'svelte'
  import { ChevronLeft, ChevronRight, LayoutGrid, Home, Pin, ChevronDown, ChevronRight as ChevronRightIcon, Search, X, Maximize2, Minimize, Close } from 'lucide-svelte'
  import { invoke } from '@tauri-apps/api/core'
  import { active, collapsed, pins, recents, isSidebarCollapsed, initNav, setActive, toggleCollapsed, toggleSidebarCollapsed, togglePin, navCache, badgeFor, badgeStyle } from './stores/nav'
  import { startBadgePolling, stopBadgePolling, badges } from './stores/badges'
  import { installErrorCapture } from './utils/errors'
  import CommandPalette from './components/CommandPalette.svelte'
  import { toasts } from './stores/toasts'

  // ── Types ─────────────────────────────────────────────────────────────────────
  export type PanelGroup = {
    label: string
    id: string
    icon: any
    children: { id: string; label: string; icon: any }[]
  }

  export interface AppShellProps {
    groups: PanelGroup[]
    paletteItems: { id: string; label: string; keywords: string[]; icon: any }[]
    children: any // Snippet/slot for active panel content
    headerActions?: any // Optional header action buttons
  }

  // ── Props ─────────────────────────────────────────────────────────────────────
  let { groups, paletteItems, children, headerActions }: AppShellProps = $props()

  // ── State ─────────────────────────────────────────────────────────────────────
  let showPalette = $state(false)
  let showSidebar = $state(false) // mobile sidebar overlay
  let appVersion = $state('0.1.0')
  let appOs = $state('Linux')

  // ── Window Controls Overlay (WCO) sync ────────────────────────────────────────
  type Wco = {
    visible?: boolean
    getTitlebarAreaRect?: () => DOMRect
    addEventListener: (type: 'geometrychange', listener: () => void) => void
    removeEventListener: (type: 'geometrychange', listener: () => void) => void
  }

  function syncWco(): void {
    const overlay = (navigator as Navigator & { windowControlsOverlay?: Wco }).windowControlsOverlay
    if (!overlay?.getTitlebarAreaRect) return
    if (overlay.visible === false) return
    const r = overlay.getTitlebarAreaRect()
    if (r.width === 0 && r.height === 0) return
    const right = Math.max(0, window.innerWidth - r.x - r.width)
    const left = Math.max(0, r.x)
    document.documentElement.style.setProperty('--wco-right', `${right}px`)
    document.documentElement.style.setProperty('--wco-left', `${left}px`)
  }

  // ── Init ──────────────────────────────────────────────────────────────────────
  onMount(() => {
    installErrorCapture()
    syncWco()
    const overlay = (navigator as Navigator & { windowControlsOverlay?: Wco }).windowControlsOverlay
    overlay?.addEventListener('geometrychange', syncWco)

    // Initialize nav with all known panel IDs
    const allIds = new Set<string>()
    groups.forEach((g) => {
      allIds.add(g.id)
      g.children.forEach((c) => allIds.add(c.id))
    })
    initNav(allIds)

    void (async () => {
      try {
        const info = await invoke<{ version: string; osName: string }>('app:info')
        appVersion = info.version
        appOs = info.osName.replace(/\s+\d[\d.]*$/, '')
      } catch { /* defaults */ }
    })()

    startBadgePolling()

    return () => {
      overlay?.removeEventListener('geometrychange', syncWco)
      stopBadgePolling()
    }
  })

  // ── Helpers ───────────────────────────────────────────────────────────────────
  function togglePalette(): void {
    showPalette = !showPalette
  }

  function closePalette(): void {
    showPalette = false
  }

  function handlePaletteSelect(id: string): void {
    setActive(id)
    showPalette = false
  }

  function handleSidebarToggle(): void {
    toggleSidebarCollapsed()
  }

  function handleGroupToggle(label: string): void {
    toggleCollapsed(label)
  }

  function handlePinClick(id: string, e: Event): void {
    e.preventDefault()
    e.stopPropagation()
    if (!togglePin(id)) toasts.warning('Unpin one first')
  }

  // Build flat array of all panel IDs for palette
  const allPanelIds = groups.flatMap((g) => [g.id, ...g.children.map((c) => c.id)])

  // For sidebar rendering: flatten groups with their children
  const sidebarItems = $derived(
    groups.flatMap((g) => [
      { type: 'group' as const, group: g },
      ...g.children.map((c) => ({ type: 'panel' as const, panel: c, parentGroup: g.label }))
    ])
  )
</script>

<!-- Keyboard shortcuts -->
<svelte:window onkeydown={(e) => {
  if ((e.metaKey || e.ctrlKey) && e.key === 'k') {
    e.preventDefault()
    togglePalette()
  }
  if (e.key === 'Escape') {
    showPalette = false
    showSidebar = false
  }
}} />

<!-- Command Palette -->
<CommandPalette
  items={paletteItems}
  onselect={handlePaletteSelect}
  onclose={closePalette}
  bind:open={showPalette}
/>

<!-- Mobile sidebar overlay -->
{#if showSidebar}
  <div
    class="fixed inset-0 z-40 bg-black/50 lg:hidden"
    on:click={() => (showSidebar = false)}
    aria-hidden="true"
  />
{/if}

<div class="flex h-screen overflow-hidden bg-background">
  <!-- Sidebar -->
  <aside
    class={`
      fixed lg:relative z-50 flex flex-col transition-all duration-200 ease-out
      bg-sidebar border-r border-border
      ${$isSidebarCollapsed ? 'w-16 lg:w-16' : 'w-64 lg:w-64'}
      ${showSidebar ? 'translate-x-0' : '-translate-x-full lg:translate-x-0'}
    `}
    aria-label="Main navigation"
  >
    <!-- Logo / App Title -->
    <div
      class={`
        flex items-center gap-3 px-3 py-4 border-b border-border
        transition-all duration-200
        {$isSidebarCollapsed ? 'justify-center' : ''}
      `}
    >
      <LayoutGrid class="h-6 w-6 text-primary" aria-hidden="true" />
      <span class={`
        font-semibold text-lg text-foreground truncate transition-opacity duration-150
        {$isSidebarCollapsed ? 'opacity-0 invisible w-0' : 'opacity-100 visible'}
      `}>
        Linux Command Centre
      </span>
    </div>

    <!-- Navigation -->
    <nav class="flex-1 overflow-y-auto px-2 py-3 space-y-4" aria-label="Panel groups">
      {#each groups as group}
        <section class="space-y-1" aria-labelledby={`group-${group.id}`}>
          <!-- Group header -->
          <button
            type="button"
            class={`
              w-full flex items-center gap-2 px-2 py-1.5 rounded-md transition-colors
              {$collapsed.includes(group.label) ? 'text-muted-foreground' : 'text-foreground'}
              hover:bg-accent focus:outline-none focus:ring-2 focus:ring-ring
              {$isSidebarCollapsed ? 'justify-center px-0' : 'justify-start'}
            `}
            on:click={() => handleGroupToggle(group.label)}
            aria-expanded={!$collapsed.includes(group.label)}
            aria-controls={`group-${group.id}-content`}
            id={`group-${group.id}`}
          >
            <group.icon class="h-5 w-5 flex-shrink-0" aria-hidden="true" />
            <span class={`
              font-medium text-sm truncate transition-opacity duration-150
              {$isSidebarCollapsed ? 'opacity-0 invisible w-0' : 'opacity-100 visible'}
            `}>
              {group.label}
            </span>
            {!$isSidebarCollapsed && (
              <span class="ml-auto transition-transform duration-200 {$collapsed.includes(group.label) ? 'rotate-180' : ''}">
                <ChevronDown class="h-4 w-4" aria-hidden="true" />
              </span>
            )}
          </button>

          <!-- Group content -->
          <div
            id={`group-${group.id}-content`}
            class={`
              overflow-hidden transition-all duration-200 ease-out
              {$collapsed.includes(group.label) ? 'max-h-0 opacity-0' : 'max-h-96 opacity-100'}
            `}
            role="group"
            aria-label={group.label}
          >
            {#each group.children as panel}
              <button
                type="button"
                class={`
                  w-full flex items-center gap-2 px-2 py-1.5 rounded-md text-sm transition-colors
                  {$active === panel.id ? 'bg-accent text-accent-foreground' : 'text-muted-foreground hover:bg-accent hover:text-foreground'}
                  focus:outline-none focus:ring-2 focus:ring-ring
                  {$isSidebarCollapsed ? 'justify-center px-0' : 'justify-start'}
                  relative
                `}
                on:click={() => setActive(panel.id)}
                aria-current={$active === panel.id ? 'page' : undefined}
                title={$isSidebarCollapsed ? panel.label : ''}
              >
                <panel.icon class="h-5 w-5 flex-shrink-0" aria-hidden="true" />
                <span class={`
                  truncate font-medium transition-opacity duration-150
                  {$isSidebarCollapsed ? 'opacity-0 invisible w-0' : 'opacity-100 visible'}
                `}>
                  {panel.label}
                </span>

                <!-- Pin button -->
                {!$isSidebarCollapsed && (
                  <button
                    type="button"
                    class="ml-auto p-1 rounded-md hover:bg-accent transition-colors {$pins.includes(panel.id) ? 'text-primary' : 'text-muted-foreground'}"
                    on:click={(e) => handlePinClick(panel.id, e)}
                    aria-label={$pins.includes(panel.id) ? `Unpin ${panel.label}` : `Pin ${panel.label}`}
                    aria-pressed={$pins.includes(panel.id)}
                  >
                    <Pin class="h-4 w-4" aria-hidden="true" />
                  </button>
                )}

                <!-- Badge -->
                {#if badgeFor(panel.id)}
                  <span
                    class={`
                      ml-auto px-1.5 py-0.5 text-xs font-medium rounded-full
                      {$isSidebarCollapsed ? 'ml-0' : ''}
                      {badgeStyle(panel.id)}
                    `}
                    aria-label={badgeFor(panel.id) === '!' ? 'High disk usage' : badgeFor(panel.id) === '●' ? 'VPN active' : `Updates: ${badgeFor(panel.id)}`}
                  >
                    {badgeFor(panel.id)}
                  </span>
                {/if}
              </button>
            {/each}
          </div>
        </section>
      {/each}
    </nav>

    <!-- Pinned panels -->
    {#if $pins.length > 0}
      <div class="px-2 py-3 border-t border-border">
        <h3
          class={`
            px-2 py-1 text-xs font-semibold text-muted-foreground uppercase tracking-wider
            {$isSidebarCollapsed ? 'opacity-0 invisible h-0 py-0' : ''}
          `}
          aria-hidden={$isSidebarCollapsed}
        >
          Pinned
        </h3>
        <div class="space-y-1" role="list" aria-label="Pinned panels">
          {#each $pins as pinId}
            {#each groups as group}
              {#each group.children as panel}
                {#if panel.id === pinId}
                  <button
                    type="button"
                    class={`
                      w-full flex items-center gap-2 px-2 py-1.5 rounded-md text-sm transition-colors
                      {$active === panel.id ? 'bg-accent text-accent-foreground' : 'text-muted-foreground hover:bg-accent hover:text-foreground'}
                      focus:outline-none focus:ring-2 focus:ring-ring
                      {$isSidebarCollapsed ? 'justify-center px-0' : 'justify-start'}
                      relative
                    `}
                    on:click={() => setActive(panel.id)}
                    aria-current={$active === panel.id ? 'page' : undefined}
                    title={$isSidebarCollapsed ? panel.label : ''}
                    role="listitem"
                  >
                    <panel.icon class="h-5 w-5 flex-shrink-0" aria-hidden="true" />
                    <span class={`
                      truncate font-medium transition-opacity duration-150
                      {$isSidebarCollapsed ? 'opacity-0 invisible w-0' : 'opacity-100 visible'}
                    `}>
                      {panel.label}
                    </span>
                    <button
                      type="button"
                      class={`
                        ml-auto p-1 rounded-md hover:bg-accent transition-colors text-primary
                        {$isSidebarCollapsed ? 'opacity-0 invisible' : ''}
                      `}
                      on:click={(e) => handlePinClick(panel.id, e)}
                      aria-label={`Unpin ${panel.label}`}
                      aria-pressed="true"
                    >
                      <Pin class="h-4 w-4 fill-current" aria-hidden="true" />
                    </button>
                    {#if badgeFor(panel.id)}
                      <span
                        class={`
                          ml-auto px-1.5 py-0.5 text-xs font-medium rounded-full
                          {$isSidebarCollapsed ? 'ml-0' : ''}
                          {badgeStyle(panel.id)}
                        `}
                        aria-label={badgeFor(panel.id) === '!' ? 'High disk usage' : badgeFor(panel.id) === '●' ? 'VPN active' : `Updates: ${badgeFor(panel.id)}`}
                      >
                        {badgeFor(panel.id)}
                      </span>
                    {/if}
                  </button>
                {/if}
              {/each}
            {/each}
          {/each}
        </div>
      </div>
    {/if}

    <!-- Recent panels -->
    {#if $recents.length > 0}
      <div class="px-2 pb-3">
        <h3
          class={`
            px-2 py-1 text-xs font-semibold text-muted-foreground uppercase tracking-wider
            {$isSidebarCollapsed ? 'opacity-0 invisible h-0 py-0' : ''}
          `}
          aria-hidden={$isSidebarCollapsed}
        >
          Recent
        </h3>
        <div class="space-y-1" role="list" aria-label="Recent panels">
          {#each $recents as recentId}
            {#each groups as group}
              {#each group.children as panel}
                {#if panel.id === recentId}
                  <button
                    type="button"
                    class={`
                      w-full flex items-center gap-2 px-2 py-1.5 rounded-md text-sm transition-colors
                      {$active === panel.id ? 'bg-accent text-accent-foreground' : 'text-muted-foreground hover:bg-accent hover:text-foreground'}
                      focus:outline-none focus:ring-2 focus:ring-ring
                      {$isSidebarCollapsed ? 'justify-center px-0' : 'justify-start'}
                    `}
                    on:click={() => setActive(panel.id)}
                    aria-current={$active === panel.id ? 'page' : undefined}
                    title={$isSidebarCollapsed ? panel.label : ''}
                    role="listitem"
                  >
                    <panel.icon class="h-5 w-5 flex-shrink-0" aria-hidden="true" />
                    <span class={`
                      truncate font-medium transition-opacity duration-150
                      {$isSidebarCollapsed ? 'opacity-0 invisible w-0' : 'opacity-100 visible'}
                    `}>
                      {panel.label}
                    </span>
                    {#if badgeFor(panel.id)}
                      <span
                        class={`
                          ml-auto px-1.5 py-0.5 text-xs font-medium rounded-full
                          {$isSidebarCollapsed ? 'ml-0' : ''}
                          {badgeStyle(panel.id)}
                        `}
                        aria-label={badgeFor(panel.id) === '!' ? 'High disk usage' : badgeFor(panel.id) === '●' ? 'VPN active' : `Updates: ${badgeFor(panel.id)}`}
                      >
                        {badgeFor(panel.id)}
                      </span>
                    {/if}
                  </button>
                {/if}
              {/each}
            {/each}
          {/each}
        </div>
      </div>
    {/if}

    <!-- Footer: version info -->
    <div
      class={`
        border-t border-border p-3 text-xs text-muted-foreground
        {$isSidebarCollapsed ? 'opacity-0 invisible h-0 p-0' : ''}
      `}
      aria-hidden={$isSidebarCollapsed}
    >
      <div class="flex items-center gap-2">
        <span class="font-mono">{appVersion}</span>
        <span>·</span>
        <span>{appOs}</span>
      </div>
    </div>
  </aside>

  <!-- Main content area -->
  <main
    class="flex-1 flex flex-col overflow-hidden lg:ml-0"
    style="margin-left: var(--sidebar-width, 0px);"
  >
    <!-- Header -->
    <header
      class="flex items-center justify-between h-14 px-4 border-b border-border bg-background/95 backdrop-blur supports-[backdrop-filter]:bg-background/60 sticky top-0 z-30"
      style="padding-right: var(--wco-right, 0px); padding-left: var(--wco-left, 0px);"
    >
      <!-- Left: sidebar toggle + active panel title -->
      <div class="flex items-center gap-3">
        <button
          type="button"
          class="lg:hidden p-2 rounded-md hover:bg-accent transition-colors"
          on:click={() => (showSidebar = true)}
          aria-label="Open navigation"
          aria-expanded={showSidebar}
        >
          <LayoutGrid class="h-5 w-5" aria-hidden="true" />
        </button>

        <button
          type="button"
          class="hidden lg:flex p-2 rounded-md hover:bg-accent transition-colors"
          on:click={handleSidebarToggle}
          aria-label={$isSidebarCollapsed ? 'Expand sidebar' : 'Collapse sidebar'}
          aria-expanded={!$isSidebarCollapsed}
        >
          {$isSidebarCollapsed ? (
            <ChevronRightIcon class="h-5 w-5" aria-hidden="true" />
          ) : (
            <ChevronLeft class="h-5 w-5" aria-hidden="true" />
          )}
        </button>

        <h1
          class={`
            font-semibold text-lg text-foreground truncate
            {$isSidebarCollapsed ? 'hidden lg:block' : 'block'}
          `}
        >
          {(() => {
            for (const g of groups) {
              for (const c of g.children) if (c.id === $active) return c.label
              if (g.id === $active) return g.label
            }
            return 'Linux Command Centre'
          })()}
        </h1>
      </div>

      <!-- Center: Command Palette trigger -->
      <button
        type="button"
        class="flex-1 max-w-md mx-4 hidden sm:flex"
        on:click={togglePalette}
        aria-label="Open command palette (⌘K)"
        aria-haspopup="dialog"
      >
        <div class="flex items-center gap-2 w-full px-3 py-2 bg-muted rounded-md border border-border hover:bg-accent transition-colors">
          <Search class="h-4 w-4 text-muted-foreground" aria-hidden="true" />
          <span class="text-sm text-muted-foreground font-medium">Search panels…</span>
          <kbd class="ml-auto px-2 py-0.5 text-xs bg-background border border-border rounded font-mono text-muted-foreground">⌘K</kbd>
        </div>
      </button>

      <!-- Right: Header actions + window controls -->
      <div class="flex items-center gap-2">
        {@render headerActions?.()}
        <div class="flex items-center gap-1 hidden lg:flex" style="margin-right: var(--wco-right, 0px);">
          <!-- Window control buttons for non-WCO platforms -->
          <button
            type="button"
            class="p-1.5 rounded-md hover:bg-accent transition-colors"
            on:click={() => invoke('window:minimize')}
            aria-label="Minimize"
          >
            <Minimize class="h-4 w-4" aria-hidden="true" />
          </button>
          <button
            type="button"
            class="p-1.5 rounded-md hover:bg-accent transition-colors"
            on:click={() => invoke('window:toggle_maximize')}
            aria-label="Maximize"
          >
            <Maximize2 class="h-4 w-4" aria-hidden="true" />
          </button>
          <button
            type="button"
            class="p-1.5 rounded-md hover:bg-red-500/10 hover:text-red-500 transition-colors"
            on:click={() => invoke('window:close')}
            aria-label="Close"
          >
            <Close class="h-4 w-4" aria-hidden="true" />
          </button>
        </div>
      </div>
    </header>

    <!-- Panel content -->
    <div class="flex-1 overflow-auto p-4 lg:p-6" role="main" aria-label="Panel content">
      {@render children?.()}
    </div>
  </main>
</div>

<style>
  /* Ensure CSS custom properties for WCO are defined */
  :root {
    --wco-right: 0px;
    --wco-left: 0px;
  }
</style>