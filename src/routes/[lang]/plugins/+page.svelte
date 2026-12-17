<script>
    // Plugins that bring Arvest into other tools: one small card each. To add one, add an
    // entry to PLUGINS (its image in static/imgs/plugins/).
    import Seo from '$lib/components/Seo.svelte';
    import BreadCrumbs from '$lib/components/general_ui/BreadCrumbs.svelte';
    import { base } from '$app/paths';

    import { lang } from '$lib/scripts/stores.js';
    import BCVocab from '$lib/data/vocab/footer.json';
    let langVal;
	lang.subscribe(value => {
		langVal = value;
	});

    const T = {
        lede: {
            en: "Arvest works with the tools you already use. These plugins connect your Arvest account to other software.",
            fr: "Arvest fonctionne avec les outils que vous utilisez déjà. Ces plugins relient votre compte Arvest à d'autres logiciels."
        },
        repo: { en: "See on GitHub ↗", fr: "Voir sur GitHub ↗" }
    };

    const PLUGINS = [
        {
            name: "Panoptic",
            image: "/imgs/plugins/panoptic.png",
            github: "https://github.com/ARVEST-APP/panoptic-arvest-plugin",
            desc: {
                en: "Bring your Arvest documents into Panoptic, explore them with clustering, semantic search and spatial views, then send the results back to Arvest as data or as a project.",
                fr: "Importez vos documents Arvest dans Panoptic, explorez-les par clustering, recherche sémantique et vues spatiales, puis renvoyez les résultats vers Arvest, en données ou en projet."
            }
        }
    ];
</script>

<Seo
    title={BCVocab.plugins[langVal]}
    description={T.lede[langVal]}
/>

<BreadCrumbs
    breadcrumbs={[
        { text: BCVocab.home[langVal], href: base + "/" + langVal },
        { text: BCVocab.further[langVal] },
        { text: BCVocab.plugins[langVal], href: base + "/" + langVal + "/plugins" }
    ]}
/>

<header class="page_head">
    <h1>{BCVocab.plugins[langVal]}</h1>
    <p class="lede">{T.lede[langVal]}</p>
</header>

<div class="plugins">
    {#each PLUGINS as p}
        <a class="card plugin" href={p.github}>
            <img src="{base}{p.image}" alt="" width="64" height="64" loading="lazy" />
            <div>
                <h2>{p.name}</h2>
                <p>{p.desc[langVal]}</p>
                <span class="repo">{T.repo[langVal]}</span>
            </div>
        </a>
    {/each}
</div>

<style>
    .plugins {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(min(100%, 22rem), 1fr));
        gap: 1rem;
    }

    .plugin {
        display: flex;
        align-items: flex-start;
        gap: 1rem;
        padding: 1.1rem 1.25rem;
        color: inherit;
        text-decoration: none;
    }

    .plugin img {
        flex: none;
        width: 4rem;
        height: 4rem;
        object-fit: contain;
    }

    .plugin h2 {
        font-size: 1.2rem;
    }

    .plugin p {
        margin-top: 0.35rem;
        color: var(--secondary-text);
        font-size: 0.9rem;
        line-height: 1.45;
    }

    .repo {
        display: inline-block;
        margin-top: 0.6rem;
        color: var(--primary);
        font-size: 0.88rem;
    }
</style>
