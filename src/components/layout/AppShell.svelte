<!--
  @component AppShell
  @description Layout principal autenticado: sidebar dark fixa (desktop) +
  topbar no mobile. O colaborador navega pela bottom-nav (< 640px, três itens);
  o admin, com quinze itens, abre a própria sidebar como gaveta pelo botão de
  menu (< 1024px, onde os 260px da sidebar fixa já apertam as tabelas).
-->
<script lang="ts">
	import { page } from '$app/state';
	import { goto } from '$app/navigation';
	import { resolve } from '$app/paths';
	import type { Snippet } from 'svelte';
	import { isAdmin, user, clearUser } from '@/store/auth.store';
	import { resumoAdmin } from '@/store/resumo.store';
	import { authService } from '@/services/auth.service';
	import Avatar from '@/components/ui/Avatar.svelte';
	import Icon, { type IconName } from '@/components/ui/Icon.svelte';
	import Logo from '@/components/ui/Logo.svelte';
	import SeletorTema from '@/components/ui/SeletorTema.svelte';
	import { ligarAssistente } from '@/lib/assistente-widget';

	interface Props {
		children: Snippet;
	}

	let { children }: Props = $props();

	// Chat do assistente de RH, só para admin. Some no logout ($isAdmin vira false).
	$effect(() => {
		if ($isAdmin) return ligarAssistente();
	});

	type NavItem = { href: string; label: string; icon: IconName; badge?: number };
	/** Título `null` = grupo sem cabeçalho (menu do colaborador, que é curto). */
	type NavGrupo = { titulo: string | null; itens: NavItem[] };

	const NAV_COLAB: NavGrupo[] = [
		{
			titulo: null,
			itens: [
				{ href: resolve('/colaborador/registro', {}), label: 'Registrar Ponto', icon: 'clock' },
				{ href: resolve('/colaborador/historico', {}), label: 'Histórico', icon: 'history' },
				{
					href: resolve('/colaborador/justificativas', {}),
					label: 'Justificativas',
					icon: 'approval'
				}
			]
		}
	];

	/**
	 * O menu do admin tem catorze itens; sem agrupamento vira uma lista plana em que
	 * o que se usa todo dia some no meio do cadastro. A separação é por frequência
	 * de uso, não por entidade.
	 */
	const navAdmin = $derived<NavGrupo[]>([
		{
			titulo: 'Dia a dia',
			itens: [
				{ href: resolve('/admin/dashboard', {}), label: 'Dashboard', icon: 'dashboard' },
				{
					href: resolve('/admin/pendencias', {}),
					label: 'Dias em aberto',
					icon: 'alert',
					badge: $resumoAdmin.diasEmAberto
				},
				{
					href: resolve('/admin/justificativas', {}),
					label: 'Justificativas',
					icon: 'approval',
					badge: $resumoAdmin.justificativasPendentes
				},
				{ href: resolve('/admin/ajustes', {}), label: 'Ajustes', icon: 'check-circle' }
			]
		},
		{
			titulo: 'Cadastros',
			itens: [
				{ href: resolve('/admin/empresa', {}), label: 'Empresa', icon: 'building' },
				{ href: resolve('/admin/colaboradores', {}), label: 'Colaboradores', icon: 'users' },
				{ href: resolve('/admin/departamentos', {}), label: 'Departamentos', icon: 'handshake' },
				{ href: resolve('/admin/jornadas', {}), label: 'Jornadas', icon: 'clock' },
				{ href: resolve('/admin/escala', {}), label: 'Escala de folga', icon: 'calendar' },
				{ href: resolve('/admin/ferias', {}), label: 'Férias', icon: 'vacations' },
				{ href: resolve('/admin/feriados', {}), label: 'Feriados', icon: 'calendar' }
			]
		},
		{
			titulo: 'Relatórios e conformidade',
			itens: [
				{ href: resolve('/admin/relatorios', {}), label: 'Relatórios', icon: 'report' },
				{ href: resolve('/admin/banco-horas', {}), label: 'Banco de horas', icon: 'history' },
				{ href: resolve('/admin/auditoria', {}), label: 'Auditoria', icon: 'shield' }
			]
		}
	]);

	/**
	 * Admin que também bate ponto (o RH com vínculo de colaborador): as rotas
	 * `/colaborador/*` já o aceitam, mas sem o grupo no menu só se chegava pela URL.
	 */
	const navGrupos = $derived(
		$isAdmin
			? $user?.colaboradorId
				? [...navAdmin, { ...NAV_COLAB[0], titulo: 'Meu ponto' }]
				: navAdmin
			: NAV_COLAB
	);
	/** Lista plana para a bottom-nav do colaborador, que não tem cabeçalho. */
	const navItems = $derived(navGrupos.flatMap((g) => g.itens));

	/** Gaveta do admin no mobile/tablet (a bottom-nav não comporta o menu dele). */
	let menuAberto = $state(false);

	// Fecha ao navegar: o clique no item já leva à página.
	$effect(() => {
		void page.url.pathname;
		menuAberto = false;
	});

	// Com a gaveta aberta, a página por trás não rola, e o botão do chat do assistente
	// (widget externo, fora do .shell) não fica por cima do menu.
	$effect(() => {
		if (!menuAberto) return;
		const anterior = document.body.style.overflow;
		document.body.style.overflow = 'hidden';
		document.body.classList.add('menu-aberto');
		return () => {
			document.body.style.overflow = anterior;
			document.body.classList.remove('menu-aberto');
		};
	});

	/** Menu do avatar na topbar (mobile): quem é e o Sair, que a sidebar oculta levava. */
	let contaAberta = $state(false);
	let contaEl = $state<HTMLElement>();

	$effect(() => {
		void page.url.pathname;
		contaAberta = false;
	});

	function aoTeclar(e: KeyboardEvent): void {
		if (e.key !== 'Escape') return;
		menuAberto = false;
		contaAberta = false;
	}

	function aoClicarFora(e: MouseEvent): void {
		if (contaAberta && contaEl && !contaEl.contains(e.target as Node)) contaAberta = false;
	}

	const initials = $derived(
		$user
			? $user.nome
					.split(' ')
					.filter(Boolean)
					.slice(0, 2)
					.map((p) => p[0])
					.join('')
					.toUpperCase()
			: '?'
	);

	const cargo = $derived($isAdmin ? 'Administrador' : 'Colaborador');

	function isActive(href: string): boolean {
		return page.url.pathname.startsWith(href);
	}

	async function handleLogout(): Promise<void> {
		await authService.logout();
		clearUser();
		await goto(resolve('/auth/login', {}));
	}
</script>

<svelte:window onkeydown={aoTeclar} onclick={aoClicarFora} />

<div class="shell" class:shell--gaveta={$isAdmin} class:is-aberto={menuAberto}>
	<aside id="menu-principal" class="sidebar" aria-label="Menu principal">
		<div class="sidebar__top">
			<div class="sidebar__logo">
				<Logo size="md" dark />
				<button
					type="button"
					class="sidebar__fechar"
					aria-label="Fechar menu"
					onclick={() => (menuAberto = false)}
				>
					<Icon name="x" size={20} />
				</button>
			</div>

			<nav class="sidebar__nav">
				{#each navGrupos as grupo (grupo.titulo ?? 'unico')}
					{#if grupo.titulo}
						<p class="sidebar__grupo">{grupo.titulo}</p>
					{/if}
					{#each grupo.itens as item (item.href)}
						{@const active = isActive(item.href)}
						<a {...{ href: item.href }} class="nav-item" class:is-active={active}>
							<span class="nav-item__icon">
								<Icon name={item.icon} />
							</span>
							<span class="nav-item__label">{item.label}</span>
							{#if item.badge}
								<span class="nav-item__badge">{item.badge}</span>
							{/if}
						</a>
					{/each}
				{/each}
			</nav>
		</div>

		<div class="sidebar__footer">
			{#if $user}
				<div class="sidebar__user">
					<Avatar {initials} size={34} />
					<div class="sidebar__user-meta">
						<div class="sidebar__user-name">{$user.nome}</div>
						<div class="sidebar__user-cargo">{cargo}</div>
					</div>
				</div>
			{/if}
			<div class="sidebar__acoes">
				<button class="sidebar__logout" onclick={handleLogout}>
					<Icon name="logout" size={14} />
					Sair
				</button>
				<SeletorTema variante="sidebar" />
			</div>
		</div>
	</aside>

	{#if $isAdmin}
		<button
			type="button"
			class="backdrop"
			aria-label="Fechar menu"
			tabindex="-1"
			onclick={() => (menuAberto = false)}
		></button>
	{/if}

	<div class="main">
		<header class="topbar">
			<div class="topbar__inicio">
				{#if $isAdmin}
					<button
						type="button"
						class="topbar__menu"
						aria-label="Abrir menu"
						aria-expanded={menuAberto}
						aria-controls="menu-principal"
						onclick={() => (menuAberto = true)}
					>
						<Icon name="menu" size={22} />
					</button>
				{/if}
				<Logo size="sm" />
			</div>
			<div class="topbar__acoes">
				<SeletorTema />
				<div class="conta" bind:this={contaEl}>
					<button
						type="button"
						class="conta__gatilho"
						aria-label="Conta: {$user?.nome ?? ''}"
						aria-haspopup="true"
						aria-expanded={contaAberta}
						aria-controls="menu-conta"
						onclick={() => (contaAberta = !contaAberta)}
					>
						<Avatar {initials} size={30} />
					</button>
					{#if contaAberta}
						<div id="menu-conta" class="conta__menu">
							{#if $user}
								<div class="conta__quem">
									<div class="conta__nome">{$user.nome}</div>
									<div class="conta__cargo">{cargo}</div>
								</div>
							{/if}
							<button type="button" class="conta__sair" onclick={handleLogout}>
								<Icon name="logout" size={16} />
								Sair
							</button>
						</div>
					{/if}
				</div>
			</div>
		</header>

		<main class="content">
			{@render children()}
		</main>
	</div>

	<nav class="bottom-nav" aria-label="Navegação principal">
		{#each navItems as item (item.href)}
			{@const active = isActive(item.href)}
			<a {...{ href: item.href }} class="bottom-nav__item" class:is-active={active}>
				<Icon name={item.icon} size={20} />
				<span>{item.label}</span>
				{#if item.badge}
					<span class="bottom-nav__badge">{item.badge}</span>
				{/if}
			</a>
		{/each}
	</nav>
</div>

<style>
	.shell {
		display: flex;
		min-height: 100vh;
		background: var(--color-bg);
	}

	.sidebar {
		position: fixed;
		top: 0;
		left: 0;
		bottom: 0;
		width: var(--sidebar-w);
		background: var(--color-sidebar);
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		z-index: 100;
		/* O menu do admin passa da altura de um celular deitado ou de um notebook baixo. */
		overflow-y: auto;
		overscroll-behavior: contain;
	}

	.sidebar__top {
		padding: 1.25rem 1rem 0.75rem;
	}

	.sidebar__logo {
		margin-bottom: 1.5rem;
		display: flex;
		align-items: center;
		justify-content: space-between;
	}

	.sidebar__fechar {
		display: none;
		align-items: center;
		justify-content: center;
		width: 2.5rem;
		height: 2.5rem;
		margin: -0.5rem -0.5rem -0.5rem 0;
		background: none;
		border: none;
		border-radius: var(--radius-sm);
		color: var(--color-sidebar-fg-muted);
		cursor: pointer;
	}

	.sidebar__fechar:hover {
		color: var(--color-sidebar-fg-strong);
	}

	.backdrop {
		display: none;
	}

	:global(body.menu-aberto [data-assistente-rh]) {
		display: none;
	}

	.sidebar__nav {
		display: flex;
		flex-direction: column;
		gap: 0.375rem;
	}

	.sidebar__grupo {
		margin: 1rem 0 0.25rem;
		padding: 0 1rem;
		font-size: 0.6875rem;
		font-weight: 700;
		text-transform: uppercase;
		letter-spacing: 0.08em;
		color: var(--color-sidebar-icon);
	}

	.sidebar__grupo:first-child {
		margin-top: 0;
	}

	.nav-item {
		display: flex;
		align-items: center;
		gap: 0.75rem;
		padding: 0.75rem 1rem;
		border-radius: var(--radius-sm);
		color: var(--color-sidebar-item-fg);
		text-decoration: none;
		font-size: 0.9375rem;
		font-weight: 400;
		transition: all 0.15s;
	}

	.nav-item__icon {
		display: inline-flex;
		color: var(--color-sidebar-icon);
	}

	.nav-item:hover {
		color: var(--color-sidebar-fg-hover);
	}

	.nav-item.is-active {
		background: var(--color-sidebar-item-active-bg);
		color: var(--color-sidebar-item-active-fg);
		font-weight: 600;
	}

	.nav-item.is-active .nav-item__icon {
		color: var(--color-sidebar-item-active-fg);
	}

	/* Âmbar, não vermelho: é trabalho pendente do admin, não falha do sistema. */
	.nav-item__badge {
		margin-left: auto;
		background: var(--color-warning-dot);
		color: var(--color-on-warning);
		border-radius: var(--radius-pill);
		font-size: 0.7rem;
		font-weight: 700;
		padding: 0.05rem 0.4rem;
		min-width: 18px;
		text-align: center;
	}

	.sidebar__footer {
		padding: 0.75rem 1rem 1.25rem;
		border-top: 1px solid var(--color-sidebar-border);
	}

	.sidebar__user {
		display: flex;
		align-items: center;
		gap: 0.625rem;
		margin-bottom: 0.75rem;
	}

	.sidebar__user-meta {
		min-width: 0;
	}

	.sidebar__user-name {
		color: var(--color-sidebar-fg-strong);
		font-size: 0.8125rem;
		font-weight: 600;
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
	}

	.sidebar__user-cargo {
		color: var(--color-sidebar-fg-muted);
		font-size: 0.7rem;
	}

	.sidebar__acoes {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 0.5rem;
	}

	.sidebar__logout {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		color: var(--color-sidebar-fg-muted);
		background: none;
		border: none;
		cursor: pointer;
		font-size: 0.8125rem;
		font-family: inherit;
		padding: 0.375rem 0;
	}

	.sidebar__logout:hover {
		color: var(--color-sidebar-fg-strong);
	}

	.main {
		flex: 1;
		/* Sem isto o item flex cresce até o conteúdo mais largo (uma tabela) e a
		   página inteira rola na horizontal; com 0, a tabela rola no próprio contêiner. */
		min-width: 0;
		margin-left: var(--sidebar-w);
		min-height: 100vh;
		display: flex;
		flex-direction: column;
	}

	.topbar {
		display: none;
		background: var(--color-surface);
		border-bottom: 1px solid var(--color-border);
		padding: 0.875rem 1rem;
		align-items: center;
		justify-content: space-between;
	}

	.topbar__inicio {
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.topbar__menu {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		width: 2.5rem;
		height: 2.5rem;
		margin-left: -0.5rem;
		background: none;
		border: none;
		border-radius: var(--radius-sm);
		color: var(--color-text);
		cursor: pointer;
	}

	.topbar__menu:hover {
		background: var(--color-bg);
	}

	.topbar__acoes {
		display: flex;
		align-items: center;
		gap: 0.75rem;
	}

	.conta {
		position: relative;
	}

	.conta__gatilho {
		display: inline-flex;
		padding: 0;
		background: none;
		border: none;
		border-radius: 50%;
		cursor: pointer;
	}

	.conta__gatilho:focus-visible {
		outline: 2px solid var(--color-primary);
		outline-offset: 2px;
	}

	.conta__menu {
		position: absolute;
		top: calc(100% + 0.5rem);
		right: 0;
		z-index: 150;
		min-width: 13rem;
		max-width: calc(100vw - 2rem);
		background: var(--color-surface);
		border: 1px solid var(--color-border);
		border-radius: var(--radius-sm);
		box-shadow: 0 0.75rem 2rem rgba(0, 0, 0, 0.2);
		padding: 0.375rem;
	}

	.conta__quem {
		padding: 0.5rem 0.625rem 0.625rem;
		border-bottom: 1px solid var(--color-border);
		margin-bottom: 0.375rem;
	}

	.conta__nome {
		font-size: 0.875rem;
		font-weight: 600;
		color: var(--color-text);
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
	}

	.conta__cargo {
		font-size: 0.75rem;
		color: var(--color-text-subtle);
	}

	.conta__sair {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		width: 100%;
		padding: 0.625rem;
		background: none;
		border: none;
		border-radius: var(--radius-sm);
		color: var(--color-text);
		font: inherit;
		font-size: 0.875rem;
		cursor: pointer;
		text-align: left;
	}

	.conta__sair:hover {
		background: var(--color-bg);
	}

	.content {
		flex: 1;
		padding: 2rem;
	}

	.bottom-nav {
		display: none;
		position: fixed;
		bottom: 0;
		left: 0;
		right: 0;
		background: var(--color-surface);
		border-top: 1px solid var(--color-border);
		z-index: 100;
	}

	.bottom-nav__item {
		flex: 1;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.25rem;
		padding: 0.625rem 0;
		color: var(--color-text-subtle);
		text-decoration: none;
		font-size: 0.6875rem;
		font-weight: 400;
		position: relative;
	}

	.bottom-nav__item.is-active {
		color: var(--color-primary);
		font-weight: 600;
	}

	.bottom-nav__badge {
		position: absolute;
		top: 6px;
		right: calc(50% - 16px);
		background: var(--color-danger);
		color: var(--color-on-primary);
		border-radius: var(--radius-pill);
		font-size: 0.6rem;
		font-weight: 700;
		padding: 0.05rem 0.3rem;
	}

	/* Admin: a sidebar vira gaveta, aberta pelo botão de menu da topbar. */
	@media (max-width: 1023px) {
		.shell--gaveta .sidebar {
			width: min(var(--sidebar-w), 85vw);
			z-index: 210;
			transform: translateX(-100%);
			visibility: hidden;
			transition:
				transform 0.22s ease,
				visibility 0s linear 0.22s;
		}
		.shell--gaveta.is-aberto .sidebar {
			transform: none;
			visibility: visible;
			transition: transform 0.22s ease;
			box-shadow: 0 0 2rem rgba(0, 0, 0, 0.3);
		}
		.shell--gaveta .sidebar__fechar {
			display: inline-flex;
		}
		.shell--gaveta .backdrop {
			display: block;
			position: fixed;
			inset: 0;
			z-index: 200;
			border: none;
			padding: 0;
			background: var(--color-overlay);
			opacity: 0;
			pointer-events: none;
			transition: opacity 0.22s ease;
		}
		.shell--gaveta.is-aberto .backdrop {
			opacity: 1;
			pointer-events: auto;
		}
		.shell--gaveta .main {
			margin-left: 0;
		}
		.shell--gaveta .topbar {
			display: flex;
			position: sticky;
			top: 0;
			z-index: 90;
		}
	}

	@media (max-width: 1023px) and (prefers-reduced-motion: reduce) {
		.shell--gaveta .sidebar,
		.shell--gaveta.is-aberto .sidebar,
		.shell--gaveta .backdrop {
			transition: none;
		}
	}

	@media (max-width: 639px) {
		.content {
			padding: 1rem;
		}
		/* Colaborador: sidebar some e a navegação vai para a bottom-nav. */
		.shell:not(.shell--gaveta) .sidebar {
			display: none;
		}
		.shell:not(.shell--gaveta) .main {
			margin-left: 0;
		}
		.shell:not(.shell--gaveta) .topbar {
			display: flex;
		}
		.shell:not(.shell--gaveta) .content {
			padding-bottom: 5rem;
		}
		.shell:not(.shell--gaveta) .bottom-nav {
			display: flex;
		}
	}
</style>
