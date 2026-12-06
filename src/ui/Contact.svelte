<script lang="ts">
	import { profile } from '../content/profile.ts';
	import { useI18n } from '../i18n/index.ts';
	import ExternalLink from './ExternalLink.svelte';
	import Icon from './Icon.svelte';
	import SectionHeading from './SectionHeading.svelte';

	const { t } = useI18n();
</script>

<section id="contact" class="print-avoid scroll-mt-20" aria-labelledby="contact-title">
	<SectionHeading id="contact-title" title={t('contact.title')} intro={t('contact.body')} />
	<ul class="mt-8 flex flex-wrap gap-3">
		<li>
			<a href="mailto:{profile.email}" class="btn-primary px-5 py-2.5">
				<Icon name="envelope" class="size-4" />
				<span class="sr-only">{t('contact.email')}:</span>
				{profile.email}
			</a>
		</li>
		<li>
			<ExternalLink href={profile.github} class="btn-secondary px-5 py-2.5">
				<Icon name="code-bracket" class="size-4" />
				<span class="sr-only">{t('contact.github')}:</span>
				github.com/{profile.login}
			</ExternalLink>
		</li>
		<li class="print:hidden">
			<button type="button" class="btn-ghost px-5 py-2.5" onclick={() => window.print()}>
				<Icon name="printer" class="size-4" />
				{t('contact.print')}
			</button>
		</li>
	</ul>
</section>
