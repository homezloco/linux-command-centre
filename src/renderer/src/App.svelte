<script lang="ts">
  import { onMount } from 'svelte'
  import type { Component } from 'svelte'
  import { Battery, Thermometer, Wifi, Bluetooth, Volume2, Monitor,
           Zap, Mouse, RefreshCw, LayoutGrid, Shield, Keyboard,
           HardDrive, Server, Network, Activity, Usb, ScrollText,
           Lock, Clock, MousePointer, Paintbrush, Users, Wrench,
           Printer, ShieldCheck, Bell, Globe, AppWindow,
           Languages, Accessibility, FileText, Camera, KeyRound, CalendarClock,
           Globe2, FolderOpen, Gauge, Layers, Timer, Home, Pin,
           ChevronDown, ChevronRight, Radar } from 'lucide-svelte'
  import BatteryPanel    from './modules/battery/BatteryPanel.svelte'
  import ThermalPanel    from './modules/thermal/ThermalPanel.svelte'
  import WifiPanel       from './modules/wifi/WifiPanel.svelte'
  import BluetoothPanel  from './modules/bluetooth/BluetoothPanel.svelte'
  import AudioPanel      from './modules/audio/AudioPanel.svelte'
  import DisplayPanel    from './modules/display/DisplayPanel.svelte'
  import PowerPanel      from './modules/power/PowerPanel.svelte'
  import TouchpadPanel   from './modules/touchpad/TouchpadPanel.svelte'
  import UpdatesPanel    from './modules/updates/UpdatesPanel.svelte'
  import StartupPanel    from './modules/startup/StartupPanel.svelte'
  import SecurityPanel   from './modules/security/SecurityPanel.svelte'
  import StoragePanel    from './modules/storage/StoragePanel.svelte'
  import SystemPanel     from './modules/system/SystemPanel.svelte'
  import NetworkPanel    from './modules/network/NetworkPanel.svelte'
  import ProcessesPanel  from './modules/processes/ProcessesPanel.svelte'
  import LogsPanel       from './modules/logs/LogsPanel.svelte'
  import UsbPanel        from './modules/usb/UsbPanel.svelte'
  import VpnPanel        from './modules/vpn/VpnPanel.svelte'
  import KeyboardPanel   from './modules/keyboard/KeyboardPanel.svelte'
  import DateTimePanel   from './modules/datetime/DateTimePanel.svelte'
  import MousePanel      from './modules/mouse/MousePanel.svelte'
  import AppearancePanel  from './modules/appearance/AppearancePanel.svelte'
  import UsersPanel       from './modules/users/UsersPanel.svelte'
  import DefaultAppsPanel from './modules/defaultapps/DefaultAppsPanel.svelte'
  import LocalePanel      from './modules/locale/LocalePanel.svelte'
  import AccessibilityPanel from './modules/accessibility/AccessibilityPanel.svelte'
  import HostsPanel       from './modules/hosts/HostsPanel.svelte'
  import CameraPanel      from './modules/camera/CameraPanel.svelte'
  import SSHPanel         from './modules/ssh/SSHPanel.svelte'
  import CrontabPanel     from './modules/crontab/CrontabPanel.svelte'
  import DnsPanel         from './modules/dns/DnsPanel.svelte'
  import MountsPanel      from './modules/mounts/MountsPanel.svelte'
  import ServicesPanel    from './modules/services/ServicesPanel.svelte'
  import PrintersPanel    from './modules/printers/PrintersPanel.svelte'
  import FirewallPanel    from './modules/firewall/FirewallPanel.svelte'
  import NotificationsPanel from './modules/notifications/NotificationsPanel.svelte'
  import ProxyPanel       from './modules/proxy/ProxyPanel.svelte'
  import SmartPanel       from './modules/smart/SmartPanel.svelte'
  import GrubPanel        from './modules/grub/GrubPanel.svelte'
  import TimersPanel      from './modules/timers/TimersPanel.svelte'
  import HomePanel        from './modules/home/HomePanel.svelte'
  import RootWatchPanel   from './modules/rootwatch/RootWatchPanel.svelte'
  import AppShell         from './AppShell.svelte'
  import Toaster          from '$lib/Toaster.svelte'
  import { toasts }        from '$stores/toasts'

  type PanelComponent = Component<{ visible?: boolean }>
  type Mod = {
    id: string
    label: string
    icon: typeof Battery
    component: PanelComponent
    keywords?: string[]
  }
  type Group = { label: string; items: Mod[] }

  const groups: Group[] = [
    {
      label: 'Overview',
      items: [
        { id: 'home',      label: 'Home',        icon: Home,     component: HomePanel as PanelComponent,      keywords: ['hostname', 'health', 'overview', 'device'] },
        { id: 'system',    label: 'System info', icon: Server,   component: SystemPanel as PanelComponent,    keywords: ['specs', 'sysctl', 'lscpu', 'dmidecode'] },
        { id: 'processes', label: 'Processes',   icon: Activity, component: ProcessesPanel as PanelComponent, keywords: ['htop', 'top', 'ps', 'kill'] },
      ]
    },
    {
      label: 'Network',
      items: [
        { id: 'network',   label: 'Interfaces', icon: Network,     component: NetworkPanel as PanelComponent,    keywords: ['nmcli', 'ip', 'ifconfig', 'interfaces', 'nic'] },
        { id: 'vpn',       label: 'VPN',        icon: Lock,        component: VpnPanel as PanelComponent },
        { id: 'wifi',      label: 'Wi-Fi',      icon: Wifi,        component: WifiPanel as PanelComponent,       keywords: ['nmcli', 'ssid', 'wireless'] },
        { id: 'bluetooth', label: 'Bluetooth',  icon: Bluetooth,   component: BluetoothPanel as PanelComponent },
        { id: 'proxy',     label: 'Proxy',      icon: Globe,       component: ProxyPanel as PanelComponent },
        { id: 'firewall',  label: 'Firewall',   icon: ShieldCheck, component: FirewallPanel as PanelComponent,   keywords: ['ufw', 'iptables', 'nft'] },
        { id: 'dns',       label: 'DNS',        icon: Globe2,      component: DnsPanel as PanelComponent,        keywords: ['resolv', 'systemd-resolved', 'nameserver'] },
        { id: 'hosts',     label: 'Hosts',      icon: FileText,    component: HostsPanel as PanelComponent },
      ]
    },
    {
      label: 'Hardware',
      items: [
        { id: 'battery',   label: 'Battery',     icon: Battery,     component: BatteryPanel as PanelComponent },
        { id: 'thermal',   label: 'Thermal',     icon: Thermometer, component: ThermalPanel as PanelComponent },
        { id: 'display',   label: 'Display',     icon: Monitor,     component: DisplayPanel as PanelComponent },
        { id: 'audio',     label: 'Audio',       icon: Volume2,     component: AudioPanel as PanelComponent },
        { id: 'mouse',     label: 'Mouse',       icon: MousePointer,component: MousePanel as PanelComponent },
        { id: 'touchpad',  label: 'Touchpad',    icon: Mouse,       component: TouchpadPanel as PanelComponent },
        { id: 'keyboard',  label: 'Keyboard',    icon: Keyboard,    component: KeyboardPanel as PanelComponent },
        { id: 'usb',       label: 'USB',         icon: Usb,         component: UsbPanel as PanelComponent },
        { id: 'storage',   label: 'Storage',     icon: HardDrive,   component: StoragePanel as PanelComponent },
        { id: 'mounts',    label: 'Mounts',      icon: FolderOpen,  component: MountsPanel as PanelComponent },
        { id: 'smart',     label: 'Disk Health', icon: Gauge,       component: SmartPanel as PanelComponent },
        { id: 'printers',  label: 'Printers',    icon: Printer,     component: PrintersPanel as PanelComponent },
        { id: 'camera',    label: 'Camera',      icon: Camera,      component: CameraPanel as PanelComponent },
      ]
    },
    {
      label: 'Settings',
      items: [
        { id: 'power',         label: 'Power',         icon: Zap,          component: PowerPanel as PanelComponent,         keywords: ['tuned', 'ppd', 'lid', 'idle'] },
        { id: 'security',      label: 'Security',      icon: Shield,       component: SecurityPanel as PanelComponent },
        { id: 'rootwatch',     label: 'RootWatch',     icon: Radar,        component: RootWatchPanel as PanelComponent,    keywords: ['security', 'fleet', 'monitoring', 'agent'] },
        { id: 'startup',       label: 'Startup',       icon: LayoutGrid,   component: StartupPanel as PanelComponent },
        { id: 'grub',          label: 'Boot Manager',  icon: Layers,       component: GrubPanel as PanelComponent,          keywords: ['boot', 'grub', 'kernel cmdline'] },
        { id: 'datetime',      label: 'Date & Time',   icon: Clock,        component: DateTimePanel as PanelComponent },
        { id: 'appearance',    label: 'Appearance',    icon: Paintbrush,   component: AppearancePanel as PanelComponent,    keywords: ['theme', 'gtk', 'wallpaper', 'light', 'dark', 'icons', 'cursor'] },
        { id: 'notifications', label: 'Notifications', icon: Bell,         component: NotificationsPanel as PanelComponent },
        { id: 'users',         label: 'Users',         icon: Users,        component: UsersPanel as PanelComponent,        keywords: ['sudo', 'passwd', 'adduser'] },
        { id: 'defaultapps',   label: 'Default Apps',  icon: AppWindow,    component: DefaultAppsPanel as PanelComponent },
        { id: 'locale',        label: 'Language',      icon: Languages,    component: LocalePanel as PanelComponent },
        { id: 'accessibility', label: 'Accessibility', icon: Accessibility,component: AccessibilityPanel as PanelComponent, keywords: ['a11y', 'contrast', 'orca', 'magnifier'] },
      ]
    },
    {
      label: 'Tools',
      items: [
        { id: 'updates',  label: 'Updates',  icon: RefreshCw,     component: UpdatesPanel as PanelComponent,  keywords: ['apt', 'dpkg', 'upgrade', 'unattended'] },
        { id: 'logs',     label: 'Logs',     icon: ScrollText,    component: LogsPanel as PanelComponent,     keywords: ['dmesg', 'journal', 'journalctl', 'syslog'] },
        { id: 'services', label: 'Services', icon: Wrench,        component: ServicesPanel as PanelComponent, keywords: ['systemd', 'systemctl', 'unit'] },
        { id: 'ssh',      label: 'SSH Keys', icon: KeyRound,      component: SSHPanel as PanelComponent,      keywords: ['sshd', 'keys'] },
        { id: 'crontab',  label: 'Crontab',  icon: CalendarClock, component: CrontabPanel as PanelComponent,  keywords: ['cron', 'at'] },
        { id: 'timers',   label: 'Timers',   icon: Timer,         component: TimersPanel as PanelComponent },
      ]
    },
  ]

  const allMods = groups.flatMap(g => g.items)
  const paletteItems = groups.flatMap(g => g.items.map(m => ({ ...m, group: g.label })))
  const modById = new Map(allMods.map((m) => [m.id, m]))
  const groupById = new Map(paletteItems.map((m) => [m.id, m.group]))
  const knownIds = new Set(allMods.map((m) => m.id))
  const componentById = new Map<string, PanelComponent>(allMods.map((m) => [m.id, m.component]))

  const shellProps = {
    groups,
    allMods,
    paletteItems,
    modById,
    groupById,
    knownIds,
    componentById,
  }
</script>

<AppShell {...shellProps} />

<Toaster />