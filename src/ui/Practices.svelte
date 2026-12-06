<script lang="ts">
	import { practices } from '../content/practices.ts';
	import { projects } from '../content/projects.ts';
	import { useI18n } from '../i18n/index.ts';
	import SectionHeading from './SectionHeading.svelte';

	const { t, l } = useI18n();

	const names = new Map(projects.map((project) => [project.slug, project.name]));
</script>

<section id="practices" class="scroll-mt-20" aria-labelledby="practices-title">
	<SectionHeading id="practices-title" title={t('practices.title')} intro={t('practices.intro')} />
	<ul class="mt-12 grid gap-x-12 gap-y-10 sm:grid-cols-2 lg:grid-cols-3">
		{#each practices as practice (practice.id)}
			<li class="print-avoid">
				<h3 class="text-xl font-semibold">{l(practice.title)}</h3>
				<p class="mt-2 text-[0.95rem] leading-relaxed text-muted">{l(practice.body)}</p>
				<p class="mt-3 text-sm">
					<span class="mr-1 text-muted">{t('practices.seenIn')}</span>
					{#each practice.seenIn as slug (slug)}
						<a
							href="#{slug}"
							class="text-accent not-last:after:mx-1.5 not-last:after:text-muted not-last:after:content-['·'] hover:underline"
							>{names.get(slug)}</a
						>
					{/each}
				</p>
			</li>
		{/each}
	</ul>
</section>
