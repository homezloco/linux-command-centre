<script lang="ts">
  import { onMount } from 'svelte'
  import { invoke, tempColor } from '$lib/utils'
  import { Page, Card, Skeleton, Button } from '$ui'
  import { badges, badgesReady, refreshBadges } from '$stores/badges'
  import { setActive } from '$stores/nav'
  import Alert from '$lib/Alert.svelte'
  import {
    RefreshCw, CheckCircle2, AlertTriangle, XCircle, Info,
    GitBranch, Package, Cpu, Plus, ExternalLink, X,
    MemoryStick, Thermometer, Network, ArrowDown, ArrowUp,
  } from 'lucide-svelte'

  let { visible = true }: { visible?: boolean } = $props()

  type DeviceInfo = {
    vendor: string; model: string; version: string; bios: string
    kernel: string; isHuawei: boolean; isMsi: boolean; isLaptop: boolean
  }
  type HwCheck = {
    id: string; label: string
    state: 'ok' | 'warn' | 'fail' | 'info'; detail: string; action?: string
  }
  type IssueItem = {
    id: string; label: string
    type: 'github' | 'kernel' | 'package' | 'local'
    state: 'ok' | 'open' | 'closed' | 'warn' | 'fail' | 'error' | 'unknown'
    detail: string; url?: string; updatedAt?: string; comments?: number
  }
  type IssuesResult = {
    items: IssueItem[]; lastChecked: number
    userIssues: { ref: string; label: string }[]
  }
  type SystemStatus = {
    cpu: { usage: number }
    memory: { total: number; used: number }
  }
  type ThermalSnapshot = {
    temps: { label: string; celsius: number }[]
    throttling?: { throttled: boolean; summary: string } | null
  }
  type NetInterface = {
    name: string; state: string; ipv4: string | null; isDefault: boolean
  }
  type NetworkStatus = { interfaces: NetInterface[] }
  type SpeedMap = Record<string, { rxBps: number; txBps: number }>

  const HISTORY_MAX = 60
  const SPARK_W = 120
  const SPARK_H = 32
  const vitalHover = 'h-full transition-colors hover:bg-[hsl(var(--hover-overlay)/var(--hover-overlay-alpha))]'
  const vitalLink = 'block min-w-0 rounded-xl focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring'

  // Convert badges object to array of display strings
  const badgeItems = $derived.by(() => {
    const items: string[] = []
    const b = $badges
    if (b.pendingUpdates > 0) items.push(`${b.pendingUpdates} update${b.pendingUpdates > 1 ? 's' : ''}`)
    if (b.securityUpdates > 0) items.push(`${b.securityUpdates} security update${b.securityUpdates > 1 ? 's' : ''}`)
    if (b.highDisk) items.push('High disk usage')
    if (b.vpnActive) items.push('VPN active')
    return items
  })

  let info = $state<DeviceInfo | null>(null)
  let checks = $state<HwCheck[]>([])
  let issues = $state<IssuesResult | null>(null)
  let loading = $state(true)
  let vitalsLoading = $state(true)
  let refreshing = $state(false)
  let error = $state('')
  let issuesLoading = $state(false)
  let issuesError = $state('')
  let actionRunning = $state<string | null>(null)
  let actionNotice = $state('')

  let sys = $state<SystemStatus | null>(null)
  let thermal = $state<ThermalSnapshot | null>(null)
  let netStatus = $state<NetworkStatus | null>(null)
  let speeds = $state<SpeedMap>({})
  let cpuHistory = $state<number[]>([])

  let showAddForm = $state(false)
  let addUrl = $state('')
  let addLabel = $state('')
  let addError = $state('')
  let adding = $state(false)

  const hottest = $derived.by(() => {
    const temps = thermal?.temps ?? []
    if (!temps.length) return null
    return temps.reduce((a, b) => (a.celsius >= b.celsius ? a : b))
  })
  const defaultIface = $derived(
    netStatus?.interfaces.find((i) => i.isDefault)
      ?? netStatus?.interfaces.find((i) => i.state === 'up' && i.name !== 'lo')
      ?? netStatus?.interfaces[0]
      ?? null,
  )
  const ifaceSpeed = $derived(defaultIface ? speeds[defaultIface.name] : undefined)
  const memPct = $derived(
    sys && sys.memory.total > 0 ? Math.round(sys.memory.used / sys.memory.total * 100) : null,
  )

  async function loadDevice() {
    error = ''
    try {
      const [i, c] = await Promise.all([
        invoke<DeviceInfo>('device:info'),
        invoke<HwCheck[]>('device:hardwareStatus'),
      ])
      info = i
      checks = c
    } catch (e) { error = String(e) }
  }

  async function loadIssues(force = false) {
    issuesLoading = true
    issuesError = ''
    try {
      issues = await invoke<IssuesResult>('device:knownIssues', force)
    } catch (e) { issuesError = String(e) }
    finally { issuesLoading = false }
  }

  function pushCpu(usage: number) {
    cpuHistory = [...cpuHistory, usage].slice(-HISTORY_MAX)
  }

  async function pollSystem() {
    try {
      const s = await invoke<SystemStatus>('system:status')
      sys = s
      pushCpu(s.cpu.usage)
    } catch { /* keep last */ }
  }

  async function pollThermal() {
    try { thermal = await invoke<ThermalSnapshot>('thermal:snapshot') }
    catch { /* keep last */ }
  }

  async function pollSpeed() {
    try { speeds = await invoke<SpeedMap>('network:speed') }
    catch { /* non-critical */ }
  }

  async function loadNetStatus() {
    try { netStatus = await invoke<NetworkStatus>('network:status') }
    catch { /* keep last */ }
  }

  async function loadVitals() {
    await Promise.all([pollSystem(), pollThermal(), loadNetStatus(), pollSpeed()])
  }

  async function refresh() {
    refreshing = true
    try {
      await Promise.all([loadDevice(), loadIssues(true), loadVitals(), refreshBadges()])
    } finally { refreshing = false }
  }

  async function runAction(action: string, id: string) {
    actionRunning = id
    try {
      if (action === 'touchpad-rebind') {
        await invoke('touchpad:rebind')
        await loadDevice()
      } else if (action === 'camera-rebuild') {
        await invoke('camera:rebuild')
        await loadDevice()
      } else if (action === 'camera-load') {
        await invoke('camera:loadModules')
        await loadDevice()
      } else if (action === 'rtc-set-utc') {
        await invoke('device:setRtcUtc')
        await loadDevice()
      } else if (action === 'msi-ec-load') {
        await invoke('device:loadMsiEc')
        await loadDevice()
      } else if (action === 'enroll-mok') {
        // The result carries the one-time MOK Manager password — show it,
        // don't just reload (the check stays 'fail' until the user reboots
        // and confirms the enrollment anyway).
        actionNotice = await invoke<string>('device:enrollMok')
        await loadDevice()
      }
    } catch (e) { error = String(e) }
    finally { actionRunning = null }
  }

  function parseIssueUrl(url: string): string | null {
    const cleaned = url.replace('https://github.com/', '').replace('github.com/', '')
    const m = cleaned.match(/^([a-zA-Z0-9._-]+)\/([a-zA-Z0-9._-]+)\/issues\/(\d+)$/)
    if (m) return `${m[1]}/${m[2]}/${m[3]}`
    const m2 = cleaned.match(/^([a-zA-Z0-9._-]+)\/([a-zA-Z0-9._-]+)\/(\d+)$/)
    if (m2) return `${m2[1]}/${m2[2]}/${m2[3]}`
    return null
  }

  async function addIssue() {
    addError = ''
    const ref = parseIssueUrl(addUrl.trim())
    if (!ref) { addError = 'Enter a valid GitHub issue URL or owner/repo/number'; return }
    adding = true
    try {
      await invoke('device:addIssue', ref, addLabel.trim() || ref)
      addUrl = ''; addLabel = ''; showAddForm = false
      await loadIssues(true)
    } catch (e) { addError = String(e) }
    finally { adding = false }
  }

  async function removeIssue(ref: string) {
    try {
      await invoke('device:removeIssue', ref)
      await loadIssues(false)
    } catch { /* ignore */ }
  }

  function fmtDate(ts: number) {
    return new Date(ts).toLocaleString('en-GB', { dateStyle: 'short', timeStyle: 'short' })
  }

  function fmtUpdated(iso?: string) {
    if (!iso) return ''
    return new Date(iso).toLocaleDateString('en-GB', { dateStyle: 'medium' })
  }

  function fmtSpeed(bps: number): string {
    if (bps >= 1e9) return (bps / 1e9).toFixed(1) + ' GB/s'
    if (bps >= 1e6) return (bps / 1e6).toFixed(1) + ' MB/s'
    if (bps >= 1e3) return (bps / 1e3).toFixed(0) + ' KB/s'
    return bps + ' B/s'
  }

  function sparkColor(pct: number): string {
    if (pct >= 90) return 'hsl(var(--status-fail))'
    if (pct >= 70) return 'hsl(var(--status-warn))'
    return 'hsl(var(--primary))'
  }

  function sparkPoints(data: number[]): string {
    if (data.length < 2) return ''
    return data.map((v, i) => {
      const x = (i / (data.length - 1)) * SPARK_W
      const y = SPARK_H - (v / 100) * SPARK_H
      return `${x.toFixed(1)},${y.toFixed(1)}`
    }).join(' ')
  }

  function sparkArea(data: number[]): string {
    if (data.length < 2) return ''
    const pts = data.map((v, i) => {
      const x = (i / (data.length - 1)) * SPARK_W
      const y = SPARK_H - (v / 100) * SPARK_H
      return `${x.toFixed(1)},${y.toFixed(1)}`
    })
    return `M${pts[0]} L${pts.join(' L')} L${SPARK_W},${SPARK_H} L0,${SPARK_H} Z`
  }

  function onVitalClick(e: MouseEvent, id: string) {
    e.preventDefault()
    setActive(id)
  }

  function stateIcon(state: string): typeof CheckCircle2 | typeof AlertTriangle | typeof XCircle | typeof Info {
    switch (state) {
      case 'ok': return CheckCircle2
      case 'warn': return AlertTriangle
      case 'fail': return XCircle
      default: return Info
    }
  }

  function issueStateClass(state: string) {
    switch (state) {
      case 'open': return 'text-[hsl(var(--status-warn))]'
      case 'closed': return 'text-[hsl(var(--status-ok))]'
      case 'fail': case 'error': return 'text-[hsl(var(--status-fail))]'
      case 'warn': return 'text-[hsl(var(--status-warn))]'
      default: return 'text-muted-foreground'
    }
  }

  function stateIconClass(state: string): string {
    switch (state) {
      case 'ok': return 'h-4 w-4 text-[hsl(var(--status-ok))]'
      case 'warn': return 'h-4 w-4 text-[hsl(var(--status-warn))]'
      case 'fail': return 'h-4 w-4 text-[hsl(var(--status-fail))]'
      default: return 'h-4 w-4 text-[hsl(var(--primary))]'
    }
  }

  function issueIconClass(type: string): string {
    return 'h-4 w-4 text-muted-foreground'
  }

  function issueIcon(type: string): typeof GitBranch | typeof Cpu | typeof Package | typeof Info {
    switch (type) {
      case 'github': return GitBranch
      case 'kernel': return Cpu
      case 'package': return Package
      default: return Info
    }
  }

  const isLoading = loading || vitalsLoading

  onMount(() => {
    loadDevice()
    loadIssues()
    loadVitals().then(() => { vitalsLoading = false })
    const sysIv = setInterval(pollSystem, 2000)
    const thIv = setInterval(pollThermal, 5000)
    const spIv = setInterval(pollSpeed, 2000)
    const nsIv = setInterval(loadNetStatus, 10000)
    return () => { clearInterval(sysIv); clearInterval(thIv); clearInterval(spIv); clearInterval(nsIv) }
  })
</script>

{#if visible}
  <Page>
    {#if error}
      <Alert variant="error" class="mb-4" onDismiss={() => error = ''}>
        Failed to load device info: {error}
        <Button variant="ghost" size="sm" onclick={refresh}>Retry</Button>
      </Alert>
    {/if}

    <!-- Device Summary Card -->
    <Card padding="md" class="mb-4">
      {#if loading}
        <div class="space-y-3">
          <div class="flex items-center gap-4">
            <Skeleton class="h-10 w-10 rounded-lg" />
            <div class="flex-1 space-y-2">
              <Skeleton class="h-5 w-48" />
              <Skeleton class="h-4 w-64" />
            </div>
          </div>
          <div class="grid grid-cols-2 gap-2 md:grid-cols-4 mt-4">
            {#each [1,2,3,4] as _}
              <Skeleton class="h-20" />
            {/each}
          </div>
        </div>
      {:else if info}
        <div class="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
          <div class="space-y-1">
            <p class="text-[11px] font-semibold uppercase tracking-widest text-muted-foreground">Vendor</p>
            <p class="text-lg font-medium">{info.vendor}</p>
          </div>
          <div class="space-y-1">
            <p class="text-[11px] font-semibold uppercase tracking-widest text-muted-foreground">Model</p>
            <p class="text-lg font-medium">{info.model}</p>
          </div>
          <div class="space-y-1">
            <p class="text-[11px] font-semibold uppercase tracking-widest text-muted-foreground">BIOS / Firmware</p>
            <p class="text-lg font-medium">{info.version} ({info.bios})</p>
          </div>
          <div class="space-y-1">
            <p class="text-[11px] font-semibold uppercase tracking-widest text-muted-foreground">Kernel</p>
            <p class="text-lg font-medium">{info.kernel}</p>
          </div>
        </div>
        <div class="flex flex-wrap gap-2 mt-3 pt-3 border-t border-border">
          {#if info.isLaptop}<span class="px-2 py-0.5 text-[10px] font-medium rounded-full bg-primary/10 text-primary">Laptop</span>{/if}
          {#if info.isHuawei}<span class="px-2 py-0.5 text-[10px] font-medium rounded-full bg-primary/10 text-primary">Huawei</span>{/if}
          {#if info.isMsi}<span class="px-2 py-0.5 text-[10px] font-medium rounded-full bg-primary/10 text-primary">MSI</span>{/if}
        </div>
      {/if}
    </Card>

    <!-- Vitals Grid -->
    <div class="grid gap-4 mb-4 md:grid-cols-2 lg:grid-cols-4">
      <!-- CPU -->
      <a href="#system" class={vitalLink} onclick={(e) => onVitalClick(e, 'system')}>
        <Card class={vitalHover}>
          <div class="flex items-center gap-1.5 text-[11px] text-muted-foreground">
            <Cpu size={12} /> CPU
          </div>
          <p class="text-xl font-semibold tabular-nums mt-1">{sys ? `${sys.cpu.usage}%` : '—'}</p>
          {#if cpuHistory.length >= 2}
            <svg
              viewBox="0 0 {SPARK_W} {SPARK_H}"
              preserveAspectRatio="none"
              class="mt-2 h-8 w-full"
              aria-hidden="true"
            >
              <path d={sparkArea(cpuHistory)} fill={sparkColor(sys?.cpu.usage ?? 0)} opacity="0.15" />
              <polyline
                points={sparkPoints(cpuHistory)}
                fill="none"
                stroke={sparkColor(sys?.cpu.usage ?? 0)}
                stroke-width="1.5"
                stroke-linejoin="round"
                stroke-linecap="round"
              />
            </svg>
          {:else if vitalsLoading}
            <Skeleton class="mt-2 h-8 w-full" />
          {/if}
        </Card>
      </a>

      <!-- Memory -->
      <a href="#system" class={vitalLink} onclick={(e) => onVitalClick(e, 'system')}>
        <Card class={vitalHover}>
          <div class="flex items-center gap-1.5 text-[11px] text-muted-foreground">
            <MemoryStick size={12} /> Memory
          </div>
          <p class="text-xl font-semibold tabular-nums mt-1">{memPct !== null ? `${memPct}%` : '—'}</p>
          {#if sys && sys.memory.total > 0}
            <div class="mt-2 h-2 w-full rounded-full bg-secondary/50 overflow-hidden">
              <div
                class="h-full rounded-full transition-all duration-300"
                style="width: {memPct}%; background: hsl(var(--primary))"
              />
            </div>
          {:else if vitalsLoading}
            <Skeleton class="mt-2 h-2 w-full rounded-full" />
          {/if}
        </Card>
      </a>

      <!-- Thermal -->
      <a href="#thermal" class={vitalLink} onclick={(e) => onVitalClick(e, 'thermal')}>
        <Card class={vitalHover}>
          <div class="flex items-center gap-1.5 text-[11px] text-muted-foreground">
            <Thermometer size={12} /> Thermal
          </div>
          {#if hottest}
            <p class="text-xl font-semibold tabular-nums mt-1">{hottest.celsius}°C</p>
            <p class="text-[11px] text-muted-foreground mt-0.5">{hottest.label}</p>
            {#if thermal?.throttling?.throttled}
              <span class="inline-flex items-center gap-1 text-[10px] text-[hsl(var(--status-warn))] mt-1">
                <AlertTriangle size={10} /> Throttling: {thermal.throttling.summary}
              </span>
            {/if}
          {:else if vitalsLoading}
            <Skeleton class="mt-1 h-7 w-20" />
            <Skeleton class="h-3 w-32" />
          {:else}
            <p class="text-xl font-semibold tabular-nums mt-1">—</p>
          {/if}
        </Card>
      </a>

      <!-- Network -->
      <a href="#network" class={vitalLink} onclick={(e) => onVitalClick(e, 'network')}>
        <Card class={vitalHover}>
          <div class="flex items-center gap-1.5 text-[11px] text-muted-foreground">
            <Network size={12} /> Network
          </div>
          {#if defaultIface}
            <p class="text-lg font-semibold tabular-nums mt-1">{defaultIface.name}</p>
            <p class="text-[11px] text-muted-foreground">{defaultIface.state === 'up' ? 'Connected' : 'Disconnected'}</p>
            {#if ifaceSpeed}
              <div class="flex gap-4 mt-2 text-[11px] text-muted-foreground">
                <span class="flex items-center gap-1"><ArrowDown size={10} /> {fmtSpeed(ifaceSpeed.rxBps)}</span>
                <span class="flex items-center gap-1"><ArrowUp size={10} /> {fmtSpeed(ifaceSpeed.txBps)}</span>
              </div>
            {:else if vitalsLoading}
              <Skeleton class="mt-2 h-4 w-48" />
            {/if}
          {:else if vitalsLoading}
            <Skeleton class="mt-1 h-6 w-24" />
            <Skeleton class="h-3 w-28" />
          {:else}
            <p class="text-lg font-semibold tabular-nums mt-1">—</p>
          {/if}
        </Card>
      </a>
    </div>

    <!-- Hardware Health Checks -->
    <Card padding="md" class="mb-4">
      <div class="flex items-center justify-between mb-3">
        <p class="text-[11px] font-semibold uppercase tracking-widest text-muted-foreground">Hardware Health</p>
        {#if loading}
          <Skeleton class="h-5 w-20" />
        {:else}
          <Button
            variant="icon"
            size="sm"
            aria-label="Refresh hardware checks"
            disabled={refreshing}
            onclick={refresh}
          >
            <RefreshCw size={12} class={refreshing ? 'animate-spin' : ''} />
          </Button>
        {/if}
      </div>
      {#if loading}
        <div class="space-y-2">
          {#each [1,2,3,4,5] as _}
            <div class="flex items-center gap-3">
              <Skeleton class="h-4 w-4 rounded" />
              <div class="flex-1 space-y-1">
                <Skeleton class="h-4 w-40" />
                <Skeleton class="h-3 w-60" />
              </div>
            </div>
          {/each}
        </div>
      {:else if checks.length > 0}
        <div class="space-y-2">
          {#each checks as check}
            <div class="flex items-start gap-3 p-3 rounded-lg hover:bg-accent/50 transition-colors">
              <svelte:component this={stateIcon(check.state)} class={stateIconClass(check.state)} />
              <div class="flex-1 min-w-0">
                <p class="font-medium">{check.label}</p>
                <p class="text-sm text-muted-foreground mt-0.5">{check.detail}</p>
              </div>
              {#if check.action}
                <Button
                  variant="secondary"
                  size="sm"
                  disabled={actionRunning === check.id}
                  onclick={() => runAction(check.action!, check.id)}
                >
                  {actionRunning === check.id ? '…' : 'Fix'}
                </Button>
              {/if}
            </div>
          {/each}
        </div>
      {:else}
        <p class="text-sm text-muted-foreground py-4 text-center">No hardware checks available</p>
      {/if}
    </Card>

    <!-- Issue Tracker -->
    <Card padding="md" class="mb-4">
      <div class="flex items-center justify-between px-0.5 mb-3">
        <p class="text-[11px] font-semibold uppercase tracking-widest text-muted-foreground">Issue Tracker</p>
        <div class="flex items-center gap-2">
          {#if issues?.lastChecked}
            <span class="text-[11px] text-muted-foreground">checked {fmtDate(issues.lastChecked)}</span>
          {/if}
          <Button
            variant="icon"
            size="sm"
            aria-label="Refresh issues"
            disabled={issuesLoading}
            onclick={() => loadIssues(true)}
          >
            <RefreshCw size={12} class={issuesLoading ? 'animate-spin' : ''} />
          </Button>
          <Button
            variant="secondary"
            size="sm"
            onclick={() => showAddForm = true}
          >
            <Plus size={12} class="mr-1" /> Add Issue
          </Button>
        </div>
      </div>

      {#if showAddForm}
        <div class="space-y-2 p-3 rounded-lg bg-accent/30 mb-3">
          <div class="flex gap-2">
            <input
              type="url"
              placeholder="GitHub issue URL (e.g. github.com/owner/repo/issues/123)"
              class="flex-1 px-3 py-2 text-sm rounded-md border border-input bg-background"
              bind:value={addUrl}
            />
            <input
              type="text"
              placeholder="Label (optional)"
              class="px-3 py-2 text-sm rounded-md border border-input bg-background w-40"
              bind:value={addLabel}
            />
          </div>
          <div class="flex items-center justify-end gap-2">
            {#if addError}<span class="text-sm text-[hsl(var(--status-fail))]">{addError}</span>{/if}
            <Button variant="ghost" size="sm" onclick={() => { showAddForm = false; addUrl = ''; addLabel = '' }}>Cancel</Button>
            <Button size="sm" disabled={adding} onclick={addIssue}>{adding ? '…' : 'Add'}</Button>
          </div>
        </div>
      {/if}

      {#if actionNotice}
        <Alert variant="info" class="mb-3">
          <strong>MOK Manager password (one-time):</strong> {actionNotice}
          <Button variant="ghost" size="sm" onclick={() => actionNotice = ''}>Dismiss</Button>
        </Alert>
      {/if}

      {#if issuesLoading}
        <div class="space-y-2">
          {#each [1,2,3] as _}
            <div class="flex items-center gap-3 p-3 rounded-lg">
              <Skeleton class="h-4 w-4 rounded" />
              <div class="flex-1 space-y-1">
                <Skeleton class="h-4 w-48" />
                <Skeleton class="h-3 w-64" />
              </div>
            </div>
          {/each}
        </div>
      {:else if issues?.items.length}
        <div class="space-y-2">
          {#each issues.items as issue}
            <div class="flex items-start gap-3 p-3 rounded-lg hover:bg-accent/50 transition-colors">
              <div class="flex-shrink-0 mt-0.5" class={issueStateClass(issue.state)}><svelte:component this={issueIcon(issue.type)} class={issueIconClass(issue.type)} size={12} /></div>
              <div class="flex-1 min-w-0">
                <div class="flex items-center gap-2">
                  <p class="font-medium truncate">{issue.label}</p>
                  <span class="text-[10px] font-medium px-1.5 py-0.5 rounded bg-secondary/50">{issue.type.toUpperCase()}</span>
                </div>
                <p class="text-sm text-muted-foreground mt-0.5 truncate">{issue.detail}</p>
                <div class="flex items-center gap-3 mt-1 text-[11px] text-muted-foreground">
                  {#if issue.updatedAt}<span>Updated {fmtUpdated(issue.updatedAt)}</span>{/if}
                  {#if issue.comments !== undefined}<span>{issue.comments} comments</span>{/if}
                  {#if issue.url}<a href={issue.url} target="_blank" rel="noopener" class="flex items-center gap-1 hover:text-primary"><ExternalLink size={10} /> View</a>{/if}
                </div>
              </div>
              <Button
                variant="ghost"
                size="sm"
                aria-label={`Remove ${issue.label}`}
                onclick={() => removeIssue(issue.id)}
              >
                <X size={12} />
              </Button>
            </div>
          {/each}
        </div>
      {:else if issuesError}
        <Alert variant="error" class="mb-3">
          Failed to load issues: {issuesError}
          <Button variant="ghost" size="sm" onclick={() => loadIssues(true)}>Retry</Button>
        </Alert>
      {:else}
        <p class="text-sm text-muted-foreground py-4 text-center">No tracked issues</p>
      {/if}
    </Card>

    <!-- Badges -->
    <Card padding="md">
      <div class="flex items-center justify-between mb-3">
        <p class="text-[11px] font-semibold uppercase tracking-widest text-muted-foreground">Badges</p>
        {#if badgesReady}
          <Button
            variant="icon"
            size="sm"
            aria-label="Refresh badges"
            disabled={refreshing}
            onclick={refresh}
          >
            <RefreshCw size={12} class={refreshing ? 'animate-spin' : ''} />
          </Button>
        {/if}
      </div>
      {#if !badgesReady}
        <div class="flex flex-wrap gap-2">
          {#each [1,2,3,4,5,6] as _}
            <Skeleton class="h-6 w-20 rounded-full" />
          {/each}
        </div>
      {:else if badgeItems.length > 0}
        <div class="flex flex-wrap gap-2">
          {#each badgeItems as badge}
            <span class="px-2 py-1 text-[11px] font-medium rounded-full bg-primary/10 text-primary">{badge}</span>
          {/each}
        </div>
      {:else}
        <p class="text-sm text-muted-foreground py-2">No badges</p>
      {/if}
    </Card>
  </Page>
{/if}
