<script>
    // Arvest v1: "Connect" now opens v2 (beta). This page explains that the first version
    // is being retired slowly, and keeps the way to it.
    import Seo from '$lib/components/Seo.svelte';
    import BreadCrumbs from '$lib/components/general_ui/BreadCrumbs.svelte';
    import BigButton from '$lib/components/general_ui/BigButton.svelte';
    import { APP_URL, LEGACY_APP_URL } from '$lib/scripts/nav.js';
    import { base } from '$app/paths';

    import { lang } from '$lib/scripts/stores.js';
    import BCVocab from '$lib/data/vocab/footer.json';
    let langVal;
	lang.subscribe(value => {
		langVal = value;
	});

    const T = {
        title: { en: "Arvest v1 is being retired", fr: "Arvest v1 est en fin de vie" },
        lede: {
            en: "Arvest v2, in beta, is now the version that opens when you connect. The first version stays open for a while, so you can carry on your work and move to v2 at your own pace.",
            fr: "Arvest v2, en bêta, est désormais la version qui s'ouvre quand vous vous connectez. La première version reste ouverte encore un temps, pour que vous puissiez continuer votre travail et passer à la v2 à votre rythme."
        },
        open_v2: { en: "Open Arvest v2 (beta) →", fr: "Ouvrir Arvest v2 (bêta) →" },
        open_v1: { en: "Open Arvest v1", fr: "Ouvrir Arvest v1" },
        what_h: { en: "What changes", fr: "Ce qui change" },
        what: {
            en: [
                "The Connect button of this site now opens Arvest v2.",
                "Arvest v2 uses the same account and the same API: sign in with your usual email address and password, and your documents are there.",
                "Arvest v1, built on our fork of the IIIF viewer Mirador, still works. It gets no new features, only the fixes needed to keep it running."
            ],
            fr: [
                "Le bouton Connexion de ce site ouvre désormais Arvest v2.",
                "Arvest v2 utilise le même compte et la même API : connectez-vous avec votre adresse e-mail et votre mot de passe habituels, vos documents y sont.",
                "Arvest v1, construit sur notre fork du visualiseur IIIF Mirador, fonctionne toujours. Il ne reçoit plus de nouvelles fonctionnalités, seulement les corrections nécessaires pour qu'il continue de tourner."
            ]
        },
        when_h: { en: "Retiring it slowly", fr: "Un retrait progressif" },
        when: {
            en: "Nothing closes overnight. Arvest v1 stays available while v2 is in beta; we will announce its closing date in the news well in advance. If something you rely on in v1 is missing from v2, tell us: it helps us decide what comes next.",
            fr: "Rien ne ferme du jour au lendemain. Arvest v1 reste disponible tant que la v2 est en bêta ; nous annoncerons sa date de fermeture dans le blog bien à l'avance. Si quelque chose dont vous avez besoin dans la v1 manque dans la v2, dites-le nous : cela nous aide à choisir la suite."
        },
        contact: { en: "Contact us", fr: "Nous contacter" },
        news: { en: "News", fr: "Blog" },
        v1_h: { en: "Still need the first version?", fr: "Encore besoin de la première version ?" },
        v1: {
            en: "Your v1 projects and workspaces are still there. Open Arvest v1 with the same account:",
            fr: "Vos projets et espaces de travail v1 sont toujours là. Ouvrez Arvest v1 avec le même compte :"
        }
    };
</script>

<Seo
    title={T.title[langVal]}
    description={T.lede[langVal]}
/>

<BreadCrumbs
    breadcrumbs={[
        { text: BCVocab.home[langVal], href: base + "/" + langVal },
        { text: BCVocab.legacy[langVal], href: base + "/" + langVal + "/arvest-v1" }
    ]}
/>

<header class="page_head">
    <h1>{T.title[langVal]}</h1>
    <p class="lede">{T.lede[langVal]}</p>
    <div class="actions">
        <BigButton label={T.open_v2[langVal]} url={APP_URL} kind="primary" size="large" />
    </div>
</header>

<div class="prose">
    <h2>{T.what_h[langVal]}</h2>
    <ul>
        {#each T.what[langVal] as line}
            <li>{line}</li>
        {/each}
    </ul>

    <h2>{T.when_h[langVal]}</h2>
    <p>{T.when[langVal]}</p>
    <p>
        <a href="{base}/{langVal}/about/contact">{T.contact[langVal]}</a> ·
        <a href="{base}/{langVal}/community/news">{T.news[langVal]}</a>
    </p>
</div>

<aside class="card legacy">
    <div>
        <p class="legacy_title">{T.v1_h[langVal]}</p>
        <p>{T.v1[langVal]}</p>
    </div>
    <BigButton label={T.open_v1[langVal]} url={LEGACY_APP_URL} kind="quiet" />
</aside>

<style>
    .actions {
        margin-top: 1.25rem;
    }

    .legacy {
        display: flex;
        align-items: center;
        gap: 1rem;
        margin-top: 2.5rem;
        padding: 1rem 1.25rem;
        max-width: 48rem;
    }

    .legacy > div {
        flex: 1;
        min-width: 0;
    }

    .legacy_title {
        font-family: var(--font-display);
        color: var(--primary-text);
        font-size: 1.15rem;
    }

    .legacy p {
        color: var(--secondary-text);
        font-size: 0.9rem;
        line-height: 1.45;
    }

    @media (max-width: 600px) {
        .legacy {
            flex-direction: column;
            align-items: flex-start;
        }
    }
</style>
