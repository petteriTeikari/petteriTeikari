# Petteri Teikari, PhD

> Building trust infrastructure at the intersection of hardware, AI, and compliance — where messy physical reality needs to become auditable evidence.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#E8F4FD', 'primaryBorderColor': '#7BA7C9', 'primaryTextColor': '#2C3E50', 'secondaryColor': '#FDF2E9', 'secondaryBorderColor': '#D4A574', 'secondaryTextColor': '#2C3E50', 'tertiaryColor': '#EAFAF1', 'tertiaryBorderColor': '#82C9A1', 'tertiaryTextColor': '#2C3E50', 'lineColor': '#5D6D7E', 'textColor': '#2C3E50', 'background': '#FFFFFF', 'mainBkg': '#E8F4FD', 'nodeBorder': '#7BA7C9', 'clusterBkg': '#F8F9FA', 'clusterBorder': '#BDC3C7', 'fontSize': '14px'}}}%%
graph LR
    A[Neuroscience PhD<br/>Lyon 2008-2012] --> B[Medical Imaging<br/>Toronto · Singapore<br/>2015-2019]
    B --> C[Clinical Translation<br/>UCL · RetiSpec<br/>2019-2023]
    C --> D[Trust Infrastructure<br/>Agentic AI · DPP<br/>2024-present]

    style A fill:#FDF2E9,stroke:#D4A574
    style B fill:#E8F4FD,stroke:#7BA7C9
    style C fill:#E8F4FD,stroke:#7BA7C9
    style D fill:#EAFAF1,stroke:#82C9A1
```

Generalist scientist/engineer. M.Sc. Electrical Engineering (Aalto), PhD Neuroscience (Lyon). 700+ citations, 3 patents. Careers across 8 countries, from chronobiology and two-photon microscopy to agentic AI systems and EU regulatory compliance.

## What I Build

**The consistent thread**: systems that extract reliable, auditable insights from uncertain real-world data.

| Domain | What I Did | Key Output |
|--------|-----------|------------|
| **Visual neuroscience** | Melanopsin photoreception, circadian rhythms, open-source LED stimulator | [193-citation hardware paper](https://scholar.google.co.uk/citations?user=3u9mcSwAAAAJ) |
| **Medical imaging** | Two-photon vessel segmentation, retinal diagnostics, CT hemorrhage detection | [67-citation deep learning paper](https://arxiv.org/abs/1606.02382), 2 patents |
| **Biosignal analysis** | Foundation models for pupillary light reflex time series | [foundation_PLR](https://github.com/petteriTeikari/foundation_PLR) |
| **Trust infrastructure** | Music attribution with confidence scoring, agentic AI, MCP consent | [music-attribution-scaffold](https://github.com/petteriTeikari/music-attribution-scaffold) |

## Active Projects

**[music-attribution-scaffold](https://github.com/petteriTeikari/music-attribution-scaffold)** — Research scaffold for multi-source music attribution with calibrated confidence scoring, entity resolution, and machine-readable consent via MCP. Companion code to [SSRN No. 6109087](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6109087). Python, FastAPI, Next.js 15, PydanticAI.

**[foundation_PLR](https://github.com/petteriTeikari/foundation_PLR)** — Evaluating time series foundation models (UniTS, Chronos, TimesFM) on pupillary light reflex biosignals. Can modern TSFMs handle 10 Hz clinical time series with non-stationary dynamics?

## Repository Clusters

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#E8F4FD', 'primaryBorderColor': '#7BA7C9', 'primaryTextColor': '#2C3E50', 'lineColor': '#5D6D7E', 'textColor': '#2C3E50', 'background': '#FFFFFF', 'fontSize': '13px'}}}%%
graph TD
    subgraph current [" Current Focus "]
        M[music-attribution-scaffold]
        F[foundation_PLR]
        U[UniTS]
    end

    subgraph vessels [" Vessel Segmentation "]
        VD[vesselNN_dataset ⭐16]
        VN[vesselNN ⭐14]
        TV[twoPhotonVessels ⭐11]
    end

    subgraph photo [" Photoreception "]
        LL[lightLab]
        QP[quick_pooling]
        SS[silentSubstitution]
    end

    subgraph clinical [" Clinical "]
        KM[KiMoRe_wrapper ⭐11]
        MI[mixedImageSeparation ⭐7]
        MV[minivess_mlops]
    end

    F --> U
    VD --> VN

    style current fill:#EAFAF1,stroke:#82C9A1
    style vessels fill:#E8F4FD,stroke:#7BA7C9
    style photo fill:#FDF2E9,stroke:#D4A574
    style clinical fill:#FEF9E7,stroke:#D4AC0D
```

## How I Work

These repositories are built with **Claude Code** — autonomous agentic coding workflows, not manual line-by-line development. The active projects use structured task decomposition, self-correcting TDD loops, and parallel agent orchestration.

This is what modern software engineering looks like: define the architecture, let the agents build, review and iterate.

## Links

[Google Scholar](https://scholar.google.co.uk/citations?user=3u9mcSwAAAAJ) ·
[LinkedIn](https://www.linkedin.com/in/petteriteikari/) ·
[SSRN](https://papers.ssrn.com/sol3/cf_dev/AbsByAuth.cfm?per_id=6479065)
