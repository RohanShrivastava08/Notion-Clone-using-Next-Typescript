<h1 align="center">Notion-Inspired Workspace</h1>

<p align="center">A document workspace for writing, organizing and publishing notes with a real-time backend.</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-111827?style=flat-square&amp;logo=nextdotjs&amp;logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" />
  <img alt="Convex" src="https://img.shields.io/badge/Convex-A65B00?style=flat-square&amp;logo=convex&amp;logoColor=white" />
  <img alt="Clerk" src="https://img.shields.io/badge/Clerk-6246B5?style=flat-square&amp;logo=clerk&amp;logoColor=white" />
  <img alt="BlockNote" src="https://img.shields.io/badge/BlockNote-475569?style=flat-square&amp;logo=markdown&amp;logoColor=white" />
</p>

<p align="center">
  <a href="https://note-making-sepia.vercel.app/">Live demo</a> · <a href="#getting-started">Getting started</a> · <a href="https://github.com/RohanShrivastava08/Notion-Clone-using-Next-Typescript/issues">Report an issue</a>
</p>

![Notion-Inspired Workspace application preview](https://github.com/user-attachments/assets/bb14d3e8-544d-4e24-abde-4ddc15e3bb4f)

## Overview

An independent learning project inspired by document-centric productivity workspaces. It combines Next.js, Convex, Clerk, BlockNote and EdgeStore to explore rich-text editing, nested documents, authentication and publishing.

## Key features

- Create, edit, nest and search documents.
- Reactive document queries and mutations using Convex.
- Rich-text editing with BlockNote, icons and cover images.
- Clerk authentication and EdgeStore image uploads.
- Archive, restore and permanently remove documents.
- Publish and unpublish documents with a public preview route.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Application | Next.js 14 · React 18 · TypeScript |
| UI | Tailwind CSS · shadcn/ui · next-themes |
| Backend | Convex |
| Authentication | Clerk |
| Editor & media | BlockNote · EdgeStore |

## Architecture

```text
Clerk authentication → Convex document queries/mutations → BlockNote editor → EdgeStore media / public document preview
```

## Getting started

### 1. Clone and install

Use a compatible Node.js version (Node.js 22.12+ recommended) and npm. The repository includes a package lockfile.

```bash
git clone https://github.com/RohanShrivastava08/Notion-Clone-using-Next-Typescript.git
cd Notion-Clone-using-Next-Typescript
npm ci
```

### 2. Configure the application

Create your own Convex, Clerk and EdgeStore projects. Run `npx convex dev` to link a development deployment and generate the Convex client types. Configure the Clerk JWT template for Convex, and replace the existing issuer domain in `convex/auth.config.js` with your own Clerk issuer (the application ID is `convex`).

```dotenv
NEXT_PUBLIC_CONVEX_URL=your_convex_deployment_url
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
EDGE_STORE_ACCESS_KEY=your_edgestore_access_key
EDGE_STORE_SECRET_KEY=your_edgestore_secret_key
```

Add the values to `.env.local`, keeping EdgeStore credentials server-side. Convex CLI may also populate `CONVEX_DEPLOYMENT`. Keep `npx convex dev` running in a separate terminal while developing. Use a dedicated development deployment and test the document authorization and public preview behavior before exposing the app.

### 3. Start the development server

```bash
npm run dev
```

Open `http://localhost:3000` (or the URL printed by the development server).

## Usage

1. Sign in and create a document.
2. Edit using the rich-text editor, organize nested pages and add icons or cover images.
3. Archive or restore documents as needed; publish only pages intended for public access.

## Project structure

```text
app/(main)/          # Authenticated document workspace
app/(marketing)/     # Public landing page
app/(public)/        # Published document preview
app/api/edgestore/   # Image upload API
components/          # Editor, providers, dialogs and search
convex/              # Schema, authentication and document operations
hooks/               # Workspace state and UI hooks
lib/                 # Shared utilities and EdgeStore client
public/              # Static assets
```

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | `next dev` |
| `npm run build` | `next build` |
| `npm run start` | `next start` |
| `npm run lint` | `next lint` |
| `npm run trunk` | `trunk` |
| `npm run fmt` | `trunk fmt` |

## Additional screenshots

<details>
<summary>View 12 additional project screenshots</summary>

![Notion-Inspired Workspace screenshot 2](https://github.com/user-attachments/assets/c4c95914-2ac1-4f69-a28c-272e59f260d7)

![Notion-Inspired Workspace screenshot 3](https://github.com/user-attachments/assets/53ec6df7-e5e4-455e-b773-744eb05556a5)

![Notion-Inspired Workspace screenshot 4](https://github.com/user-attachments/assets/568f4bfc-a709-486e-a8dc-079377191dce)

![Notion-Inspired Workspace screenshot 5](https://github.com/user-attachments/assets/014ebb4a-47de-46da-9afd-aabb8d8791ac)

![Notion-Inspired Workspace screenshot 6](https://github.com/user-attachments/assets/24e114d8-4273-4e74-bbce-167939006e95)

![Notion-Inspired Workspace screenshot 7](https://github.com/user-attachments/assets/3272c276-007a-4488-9beb-bbbec942cb5a)

![Notion-Inspired Workspace screenshot 8](https://github.com/user-attachments/assets/950ab677-0c6b-49f7-8cf7-9150faf53ab4)

![Notion-Inspired Workspace screenshot 9](https://github.com/user-attachments/assets/59eac92f-331a-4fc7-b56d-d93dcbb8a8fe)

![Notion-Inspired Workspace screenshot 10](https://github.com/user-attachments/assets/d93d0781-eb09-49dc-92e6-18d72a94fc2d)

![Notion-Inspired Workspace screenshot 11](https://github.com/user-attachments/assets/a723853b-3c17-4d1d-a2be-b54898c59358)

![Notion-Inspired Workspace screenshot 12](https://github.com/user-attachments/assets/385a724b-25b7-4c7f-a7f8-9c9b42ed5903)

![Notion-Inspired Workspace screenshot 13](https://github.com/user-attachments/assets/ae191678-c81a-40ca-8011-3e18b9643278)

</details>

## Notes and limitations

This is an independent learning project, not affiliated with Notion. Published content is intended to be accessible through its public preview route. The existing EdgeStore handler permits deletion through its configured hook; review and restrict upload/delete permissions before a production deployment.

## Contributing

Issues and pull requests with a clear description are welcome. For larger changes, please discuss the proposal first.

## Author

**Rohan Shrivastava** · [GitHub](https://github.com/RohanShrivastava08) · [Portfolio](https://minimal-portfolio-ten-chi.vercel.app/) · [Peerlist](https://peerlist.io/rohansh08)
