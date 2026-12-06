<script lang="ts">
	import { profile } from '../content/profile.ts';
	import { projects } from '../content/projects.ts';
	import { useI18n } from '../i18n/index.ts';
	import Icon from './Icon.svelte';

	/** Shows the "Open to new opportunities" badge; profile.ts decides it for the page. */
	let { openToWork = profile.openToWork }: { openToWork?: boolean } = $props();

	const { t } = useI18n();

	const facts = $derived([
		{ label: t('hero.fact.projects'), value: String(projects.length) },
		{ label: t('hero.fact.code'), value: t('hero.fact.code.value') },
		{ label: t('hero.fact.platforms'), value: t('hero.fact.platforms.value') },
		{ label: t('hero.fact.i18n'), value: t('hero.fact.i18n.value') }
	]);
</script>

<section id="top" class="scroll-mt-20" aria-labelledby="hero-title">
	<div class="mx-auto max-w-6xl px-4 pt-14 pb-16 sm:px-6 sm:pt-24 sm:pb-20 print:pt-0 print:pb-6">
		<div class="flex flex-col-reverse gap-10 md:flex-row md:items-center md:justify-between">
			<div class="max-w-2xl">
				{#if openToWork}
					<p
						class="mb-6 inline-flex items-center gap-2 rounded-full bg-surface px-3 py-1 text-sm text-muted ring-1 ring-line"
					>
						<span class="size-2 rounded-full bg-emerald-500" aria-hidden="true"></span>
						{t('hero.open')}
					</p>
				{/if}
				<p class="font-serif text-xl text-muted sm:text-2xl">{t('hero.hello')}</p>
				<h1
					id="hero-title"
					class="mt-2 text-4xl leading-[1.05] font-semibold tracking-tight sm:text-6xl"
				>
					{t('hero.title')}
				</h1>
				<p class="mt-6 max-w-xl text-lg leading-relaxed text-muted">{t('hero.intro')}</p>
				<div class="mt-8 flex flex-wrap gap-3 print:hidden">
					<a href="#projects" class="btn-primary px-5 py-2.5">
						{t('hero.cta.projects')}
						<Icon name="chevron-down" class="size-4" />
					</a>
					<a href="#contact" class="btn-secondary px-5 py-2.5">
						<Icon name="envelope" class="size-4" />
						{t('hero.cta.contact')}
					</a>
				</div>
			</div>

			<img
				src="/avatar-256.webp"
				srcset="/avatar-128.webp 128w, /avatar-256.webp 256w"
				sizes="(min-width: 640px) 176px, 128px"
				width="256"
				height="256"
				alt={t('hero.avatar')}
				class="size-32 shrink-0 self-center rounded-full bg-shot sm:size-44 md:mr-6 print:size-24"
			/>
		</div>

		<dl
			class="mt-14 grid grid-cols-2 gap-x-8 gap-y-6 border-t border-line pt-6 lg:grid-cols-4 print:mt-6"
			aria-label={t('hero.facts')}
		>
			{#each facts as fact (fact.label)}
				<div>
					<dt class="text-sm text-muted">{fact.label}</dt>
					<dd class="mt-1 font-medium">{fact.value}</dd>
				</div>
			{/each}
		</dl>
	</div>
</section>
