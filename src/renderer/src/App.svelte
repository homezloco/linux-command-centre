<script>
  import { isSidebarCollapsed } from './stores/nav';
</script>

<div class="app-shell">
  <aside class:collapsed={$isSidebarCollapsed}>
    <nav>
      <!-- Sidebar Navigation Items -->
    </nav>
  </aside>
  <main>
    <header>
      <!-- Command Palette and User Actions -->
    </header>
    <section class="content">
      <slot />
    </section>
  </main>
</div>

<style>
  .app-shell {
    display: flex;
    height: 100vh;
  }
  aside {
    width: 250px;
    transition: width 0.3s;
  }
  aside.collapsed {
    width: 60px;
  }
  main {
    flex: 1;
    display: flex;
    flex-direction: column;
  }
</style>
