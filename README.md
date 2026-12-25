# Ezassist AI Workforce Showcase

An interactive prototype for Hack for Humanity Bangladesh 2026. It introduces seven AI workers and shows how a small team of them, with a person in charge, could handle a real civic or business problem.

![Overview page](docs/overview.png)

## Explore

| Area | What it shows |
|---|---|
| **Overview** | How seven focused workers fit into one workflow |
| **AI Workers** | What each worker receives, does, produces and hands to a person |
| **Build Your Team** | Your own idea matched to a set of workers, with a printable one-page plan |
| **Solution Demos** | Two guided stories, NagarSathi and FloodReady |
| **Hackathon Fit** | Links to the three challenge tracks |

### Guided demos

- **NagarSathi** handles missed waste collection. Four workers prepare the voice intake, triage, pattern insight and resident follow-up.
- **FloodReady** coordinates local flood reports. Five workers prepare the situation report, verification checklist, bilingual update, outreach sequence and closure plan.

A fictional neighbourhood bakery then shows all seven workers across one business journey, from the order page to growth insights.

## Design principles

1. Each worker has one clear role.
2. A solution uses only the workers it needs.
3. One worker's output becomes the next worker's input.
4. A person approves every consequential action.

The prototype runs entirely in the browser with scripted, deterministic content. All cases and figures are fictional.

## Quick start

You need Node.js 22 and npm 10 or newer.

```sh
npm ci
npm run dev          # http://localhost:5173
npm run build
```

## Layout

```text
src/
  ProductApp.tsx         navigation and showcase pages
  IdeaMatcher.tsx        idea-to-worker matching
  OperationalDemos.tsx   guided demos
  productData.ts         worker and project content
  solutionRecipes.ts     starter problems and recommendations
docs/
  PROJECT_WORKFLOW.md    interaction and QA notes
```

Built with React, TypeScript, Vite and Lucide icons.

## Authors

[@sheikh2583](https://github.com/sheikh2583) and [@RaiZen094](https://github.com/RaiZen094)

## Licence

No open-source licence has been granted. Contact the authors before reusing the code or product material.
