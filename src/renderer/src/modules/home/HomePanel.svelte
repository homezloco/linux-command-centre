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
    Shield, HardDrive, Wifi, Zap, Monitor,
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

  const checksSummary = $derived.by(() => {
    const counts = { ok: 0, warn: 0, fail: 0, info: 0 }
    for (const c of checks) counts[c.state]++
    return counts
  })

  const issuesSummary = $derived.by(() => {
    if (!issues) return { open: 0, closed: 0, other: 0 }
    let open = 0, closed = 0, other = 0
    for (const i of issues.items) {
      if (i.state === 'open') open++
      else if (i.state === 'closed') closed++
      else other++
    }
    return { open, closed, other }
  })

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
    return `M${pts[0]} L${pts.slice(1).join(' L')} L${SPARK_W},${SPARK_H} L0,${SPARK_H} Z`
  }

  function stateBadgeClass(state: HwCheck['state']) {
    const base = 'text-[10px] font-medium px-1.5 py-0.5 rounded-full'
    if (state === 'ok') return `${base} bg-status-ok/10 text-status-ok`
    if (state === 'warn') return `${base} bg-status-warn/10 text-status-warn`
    if (state === 'fail') return `${base} bg-status-fail/10 text-status-fail`
    return `${base} bg-secondary text-muted-foreground`
  }

  function issueStateColor(state: IssueItem['state']) {
    if (state === 'ok') return 'text-status-ok'
    if (state === 'open') return 'text-status-warn'
    if (state === 'closed') return 'text-status-ok'
    if (state === 'warn') return 'text-status-warn'
    if (state === 'fail') return 'text-status-fail'
    if (state === 'error') return 'text-status-fail'
    return 'text-primary'
  }

  function onVitalClick(e: MouseEvent, panel: string) {
    e.preventDefault()
    setActive(panel)
  }

  onMount(() => {
    void loadDevice().finally(() => { loading = false })
    void loadIssues()
  })

  $effect(() => {
    if (!visible) return
    void loadVitals().finally(() => { vitalsLoading = false })
    const sysId = setInterval(() => {
      void pollSystem()
      void loadNetStatus()
    }, 5000)
    const thermalId = setInterval(() => { void pollThermal() }, 5000)
    const speedId = setInterval(() => { void pollSpeed() }, 1000)
    return () => {
      clearInterval(sysId)
      clearInterval(thermalId)
      clearInterval(speedId)
    }
  })
</script>

<Page width="wide">
  {#snippet actions()}
    <Button
      variant="icon"
      size="sm"
      aria-label="Refresh dashboard"
      disabled={refreshing}
      onclick={() => refresh()}
    >
      <RefreshCw size={14} class={refreshing ? 'animate-spin' : ''} />
    </Button>
  {/snippet}

  <div class="space-y-5">
    {#if error}
      <Alert message={error} />
    {/if}

    {#if !info}
      {#if loading}
        <Skeleton class="h-24 w-full" />
      {/if}
    {:else}
      <Card class="p-5">
        <div class="flex items-start gap-4">
          <div class="w-12 h-12 rounded-xl flex items-center justify-center shrink-0 text-lg font-bold
                    {info.isHuawei ? 'bg-red-500/10 text-red-400' : info.isMsi ? 'bg-blue-500/10 text-blue-400' : 'bg-secondary text-muted-foreground'}">
            {info.vendor.slice(0, 2).toUpperCase()}
          </div>
          <div class="flex-1 min-w-0 space-y-1">
            <p class="text-[13px] font-semibold leading-tight truncate">{info.model}{info.version && info.version !== info.model ? ` · ${info.version}` : ''}</p>
            <p class="text-xs text-muted-foreground">{info.vendor}</p>
            <div class="flex flex-wrap gap-3 mt-2">
              <span class="flex items-center gap-1 text-xs text-muted-foreground">
                <Cpu size={11} />
                {info.kernel}
              </span>
              {#if info.bios}
                <span class="text-xs text-muted-foreground/60">BIOS {info.bios}</span>
              {/if}
              {#if !info.isLaptop}
                <span class="text-[11px] font-medium px-1.5 py-0.5 rounded-full bg-secondary text-muted-foreground">Desktop</span>
              {/if}
              {#if info.isHuawei}
                <span class="text-[11px] font-medium px-1.5 py-0.5 rounded-full bg-red-500/10 text-red-400">Huawei</span>
              {:else if info.isMsi}
                <span class="text-[11px] font-medium px-1.5 py-0.5 rounded-full bg-blue-500/10 text-blue-400">MSI</span>
              {/if}
            </div>
          </div>
        </div>
      </Card>
    {/if}

    {#if info}
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3">
        <Card class="p-4">
          <div class="flex items-center gap-2 text-xs text-muted-foreground mb-1">
            <Cpu size={11} /> System Health
          </div>
          <div class="grid grid-cols-4 gap-2 text-center">
            <div>
              <p class="text-xl font-semibold tabular-nums {sparkColor(sys?.cpu.usage ?? 0)}">{sys ? `${sys.cpu.usage}%` : '—'}</p>
              <p class="text-[10px] text-muted-foreground">CPU</p>
            </div>
            <div>
              <p class="text-xl font-semibold tabular-nums {memPct != null ? (memPct >= 90 ? 'text-status-fail' : memPct >= 70 ? 'text-status-warn' : '') : ''}">{memPct != null ? `${memPct}%` : '—'}</p>
              <p class="text-[10px] text-muted-foreground">Memory</p>
            </div>
            <div>
              <p class="text-xl font-semibold tabular-nums {hottest && hottest.celsius >= 80 ? 'text-status-fail' : hottest && hottest.celsius >= 65 ? 'text-status-warn' : ''}">{hottest ? `${Math.round(hottest.celsius)}°C` : '—'}</p>
              <p class="text-[10px] text-muted-foreground">Temp</p>
            </div>
            <div>
              <p class="text-xl font-semibold tabular-nums {defaultIface?.state === 'up' ? 'text-status-ok' : 'text-status-fail'}">{defaultIface?.state === 'up' ? '●' : '○'}</p>
              <p class="text-[10px] text-muted-foreground">Network</p>
            </div>
          </div>
        </Card>

        <Card class="p-4">
          <div class="flex items-center gap-2 text-xs text-muted-foreground mb-1">
            <Shield size={11} /> Hardware Checks
          </div>
          <div class="grid grid-cols-4 gap-2 text-center">
            <div>
              <p class="text-xl font-semibold tabular-nums text-status-ok">{checksSummary.ok}</p>
              <p class="text-[10px] text-muted-foreground">OK</p>
            </div>
            <div>
              <p class="text-xl font-semibold tabular-nums text-status-warn">{checksSummary.warn}</p>
              <p class="text-[10px] text-muted-foreground">Warn</p>
            </div>
            <div>
              <p class="text-xl font-semibold tabular-nums text-status-fail">{checksSummary.fail}</p>
              <p class="text-[10px] text-muted-foreground">Fail</p>
            </div>
            <div>
              <p class="text-xl font-semibold tabular-nums text-muted-foreground">{checksSummary.info}</p>
              <p class="text-[10px] text-muted-foreground">Info</p>
            </div>
          </div>
        </Card>

        <Card class="p-4">
          <div class="flex items-center gap-2 text-xs text-muted-foreground mb-1">
            <GitBranch size={11} /> Known Issues
          </div>
          <div class="grid grid-cols-4 gap-2 text-center">
            <div>
              <p class="text-xl font-semibold tabular-nums text-status-warn">{issuesSummary.open}</p>
              <p class="text-[10px] text-muted-foreground">Open</p>
            </div>
            <div>
              <p class="text-xl font-semibold tabular-nums text-status-ok">{issuesSummary.closed}</p>
              <p class="text-[10px] text-muted-foreground">Closed</p>
            </div>
            <div>
              <p class="text-xl font-semibold tabular-nums text-muted-foreground">{issuesSummary.other}</p>
              <p class="text-[10px] text-muted-foreground">Other</p>
            </div>
            <div>
              <p class="text-xl font-semibold tabular-nums">{issues?.items.length ?? 0}</p>
              <p class="text-[10px] text-muted-foreground">Total</p>
            </div>
          </div>
        </Card>

        <Card class="p-4">
          <div class="flex items-center gap-2 text-xs text-muted-foreground mb-1">
            <Zap size={11} /> Quick Actions
          </div>
          <div class="grid grid-cols-2 gap-2">
            <Button variant="secondary" size="sm" class="h-auto py-2" onclick={() => setActive('system')}>System Details</Button>
            <Button variant="secondary" size="sm" class="h-auto py-2" onclick={() => setActive('thermal')}>Thermal</Button>
            <Button variant="secondary" size="sm" class="h-auto py-2" onclick={() => setActive('network')}>Network</Button>
            <Button variant="secondary" size="sm" class="h-auto py-2" onclick={() => setActive('battery')}>Battery</Button>
          </div>
        </Card>
      </div>
    {/if}

    <div class="grid grid-cols-2 lg:grid-cols-5 gap-3">
      {#if vitalsLoading}
        {#each [0, 1, 2, 3, 4] as i (i)}
          <Skeleton class="h-[5.5rem] w-full {i === 4 ? 'col-span-2 lg:col-span-1' : ''}" />
        {/each}
      {:else}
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
            {/if}
          </Card>
        </a>

        <a href="#system" class={vitalLink} onclick={(e) => onVitalClick(e, 'system')}>
          <Card class={vitalHover}>
            <div class="flex items-center gap-1.5 text-[11px] text-muted-foreground">
              <MemoryStick size={12} /> Memory
            </div>
            <p class="text-xl font-semibold tabular-nums mt-1">{memPct != null ? `${memPct}%` : '—'}</p>
          </Card>
        </a>

        <a href="#thermal" class={vitalLink} onclick={(e) => onVitalClick(e, 'thermal')}>
          <Card class={vitalHover}>
            <div class="flex items-center gap-1.5 text-[11px] text-muted-foreground">
              <Thermometer size={12} /> Thermal
            </div>
            <p class="text-xl font-semibold tabular-nums mt-1">{hottest ? `${Math.round(hottest.celsius)}°C` : '—'}</p>
            {#if thermal?.throttling?.throttled}
              <span class="text-[10px] text-status-fail flex items-center gap-1 mt-1"><AlertTriangle size={10} /> Throttling</span>
            {/if}
          </Card>
        </a>

        <a href="#network" class={vitalLink} onclick={(e) => onVitalClick(e, 'network')}>
          <Card class={vitalHover}>
            <div class="flex items-center gap-1.5 text-[11px] text-muted-foreground">
              <Wifi size={12} /> Network
            </div>
            <p class="text-xl font-semibold tabular-nums mt-1">{defaultIface?.name ?? '—'}</p>
            {#if ifaceSpeed}
              <p class="text-[10px] text-muted-foreground flex items-center gap-1 mt-1">
                <ArrowDown size={9} /> {fmtSpeed(ifaceSpeed.rxBps)}<span class="mx-1">/</span><ArrowUp size={9} /> {fmtSpeed(ifaceSpeed.txBps)}
              </p>
            {/if}
          </Card>
        </a>

        <a href="#battery" class={vitalLink} onclick={(e) => onVitalClick(e, 'battery')}>
          <Card class={vitalHover}>
            <div class="flex items-center gap-1.5 text-[11px] text-muted-foreground">
              <HardDrive size={12} /> Storage
            </div>
            <p class="text-xl font-semibold tabular-nums mt-1">—</p>
            <p class="text-[10px] text-muted-foreground mt-1">Not implemented</p>
          </Card>
        </a>
      {/if}
    </div>

    {#if checks.length}
      <div class="space-y-2">
        <div class="flex items-center justify-between px-0.5">
          <p class="text-[11px] font-semibold uppercase tracking-widest text-muted-foreground">Hardware Checks</p>
          <Button
            variant="icon"
            size="sm"
            aria-label="Refresh hardware checks"
            disabled={refreshing}
            onclick={() => loadDevice()}
          >
            <RefreshCw size={12} class={refreshing ? 'animate-spin' : ''} />
          </Button>
        </div>
        <Card>
          <div class="space-y-1 p-3">
            {#each checks as check}
              <div class="flex items-center justify-between gap-3 px-2 py-2 rounded-lg hover:bg-accent transition-colors">
                <div class="flex items-center gap-3 min-w-0 flex-1">
                  <span class={stateBadgeClass(check.state)}>{check.state.toUpperCase()}</span>
                  <div class="min-w-0">
                    <p class="text-[13px] font-medium truncate">{check.label}</p>
                    <p class="text-xs text-muted-foreground truncate">{check.detail}</p>
                  </div>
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
        </Card>
      </div>
    {/if}

    <div class="space-y-2">
      <div class="flex items-center justify-between px-0.5">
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
            onclick={() => { showAddForm = true }}
          >
            Add Issue
          </Button>
        </div>
      </div>

      {#if showAddForm}
        <Card class="p-4 space-y-3">
          <div class="space-y-1">
            <label class="text-xs font-medium">GitHub Issue URL</label>
            <input
              type="text"
              class="w-full px-3 py-2 text-[13px] bg-input border border-input rounded-lg focus:outline-none focus:ring-2 focus:ring-ring"
              placeholder="https://github.com/owner/repo/issues/123"
              bind:value={addUrl}
            />
            {#if addError}<p class="text-xs text-status-fail">{addError}</p>{/if}
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium">Label (optional)</label>
            <input
              type="text"
              class="w-full px-3 py-2 text-[13px] bg-input border border-input rounded-lg focus:outline-none focus:ring-2 focus:ring-ring"
              placeholder="e.g. wifi-firmware"
              bind:value={addLabel}
            />
          </div>
          <div class="flex justify-end gap-2">
            <Button variant="ghost" size="sm" onclick={() => { showAddForm = false; addUrl = ''; addLabel = '' }}>Cancel</Button>
            <Button size="sm" disabled={adding} onclick={addIssue}>{adding ? 'Adding…' : 'Add'}</Button>
          </div>
        </Card>
      {/if}

      {#if issuesLoading}
        <Skeleton class="h-24 w-full" />
      {:else if issuesError}
        <Alert message={issuesError} variant="error" />
      {:else if issues?.items.length}
        <Card>
          <div class="space-y-1 p-3 max-h-[300px] overflow-y-auto">
            {#each issues.items as issue}
              <div class="flex items-start gap-3 px-2 py-2 rounded-lg hover:bg-accent transition-colors">
                <div class="flex items-center gap-2 shrink-0">
                  {#if issue.type === 'github'}<GitBranch size={14} class={issueStateColor(issue.state)} />
                  {:else if issue.type === 'kernel'}<Cpu size={14} class={issueStateColor(issue.state)} />
                  {:else if issue.type === 'package'}<Package size={14} class={issueStateColor(issue.state)} />
                  {:else}<Info size={14} class={issueStateColor(issue.state)} />{/if}
                </div>
                <div class="flex-1 min-w-0">
                  <p class="text-[13px] font-medium truncate">{issue.label}</p>
                  <p class="text-xs text-muted-foreground truncate">{issue.detail}</p>
                  <div class="flex items-center gap-2 mt-1 text-[10px] text-muted-foreground">
                    <span class="px-1.5 py-0.5 rounded text-[9px] font-medium uppercase
                              {issue.state === 'open' ? 'bg-status-warn/10 text-status-warn' :
                               issue.state === 'closed' ? 'bg-status-ok/10 text-status-ok' :
                               'bg-secondary text-muted-foreground'}">{issue.state}</span>
                    {#if issue.updatedAt}<span>{fmtUpdated(issue.updatedAt)}</span>{/if}
                    {#if issue.comments !== undefined}<span>{issue.comments} comments</span>{/if}
                  </div>
                </div>
                <div class="flex items-center gap-1 shrink-0">
                  {#if issue.url}
                    <a href={issue.url} target="_blank" rel="noopener" class="text-[11px] text-muted-foreground hover:text-foreground"><ExternalLink size={12} /></a>
                  {/if}
                  <Button
                    variant="ghost"
                    size="sm"
                    aria-label="Remove issue"
                    onclick={() => removeIssue(issue.id)}
                  >
                    <X size={12} />
                  </Button>
                </div>
              </div>
            {/each}
          </div>
        </Card>
      {:else if !issuesLoading && !issuesError}
        <Card class="p-6 text-center">
          <Package class="mx-auto text-muted-foreground/50" size={32} />
          <p class="text-sm text-muted-foreground mt-2">No tracked issues</p>
          <Button variant="secondary" size="sm" class="mt-3" onclick={() => { showAddForm = true }}>Add your first issue</Button>
        </Card>
      {/if}
    </div>

    {#if actionNotice}
      <Alert variant="info" message={actionNotice} />
    {/if}
  </div>
</Page>