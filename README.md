# Magic MCP — Installatiegids #

Gebruik AI om direct vanuit Claude Code mooie UI-componenten te genereren in je project.

---

## Hoe open je een terminal?

Een terminal is het tekstvenster waarmee je commando's typt. Zo open je hem:

- **Windows**: druk op `Windows-toets + R`, typ `cmd` en druk op Enter — of zoek naar **"Terminal"** in het Startmenu
- **Mac**: druk op `Cmd + Spatie`, typ `Terminal` en druk op Enter
- **Linux**: druk op `Ctrl + Alt + T`

Je ziet nu een zwart (of wit) venster met een knipperende cursor. Typ hier de commando's precies over zoals ze hieronder staan, en druk na elk commando op **Enter**.

---

## Vereisten

- [Node.js](https://nodejs.org/) (LTS-versie) — controleer met `node --version`
- [Claude Code](https://claude.ai/code) geïnstalleerd — controleer met `claude --version`

---

## Stap 1: API key ophalen

1. Maak een account aan op [21st.dev](https://21st.dev/magic/console)
2. Genereer een nieuwe API key en sla deze op

---

## Stap 2: Magic MCP installeren

Voer dit uit in je terminal (Claude Code hoeft nog niet open te zijn):

```bash
npx @21st-dev/cli@latest install claude --api-key <jouw-api-key>
```

---

## Stap 3: Nieuw project opzetten

Maak een lege map aan en voer de volgende commando's uit in je terminal. Claude Code kan deze stappen nog niet voor je doen — dit moet je zelf uitvoeren.

```bash
mkdir mijn-project
cd mijn-project
```

### 3a. Next.js installeren

```bash
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir=false
```

Beantwoord de vragen als volgt:

| Vraag | Antwoord |
|-------|----------|
| Would you like to use React Compiler? | **No** |
| Would you like your code inside a `src/` directory? | **No** |

### 3b. shadcn installeren

```bash
npx shadcn@latest init
```

| Vraag | Antwoord |
|-------|----------|
| Select a component library | **Radix** |
| Which preset would you like to use? | **Nova - Lucide / Geist** |

### 3c. Dev server starten

```bash
npm run dev
```

Open je browser op **http://localhost:3000** (of `3001` als 3000 al in gebruik is — je ziet het juiste adres in je terminal).

---

## Stap 4: Claude Code starten

Open een nieuw terminalvenster (laat `npm run dev` draaien) en start Claude Code vanuit je projectmap:

```bash
claude
```

Omdat je de MCP in Stap 2 hebt geïnstalleerd en Claude Code nu opnieuw opstart, is Magic MCP actief.

---

## Stap 5: Component toevoegen

1. Ga naar [21st.dev](https://21st.dev) en zoek een component die je wil gebruiken
2. Klik op de **"Copy prompt"** knop bij het component
3. Plak de prompt in Claude Code en verstuur

Claude Code regelt de rest automatisch: het installeert de benodigde dependencies, maakt de bestanden aan op de juiste plek en past `app/page.tsx` aan. De website herlaadt vanzelf.

---

## Projectstructuur

```
mijn-project/
├── app/
│   └── page.tsx          # Homepage — wordt automatisch aangepast
├── components/
│   └── ui/               # Gegenereerde UI-componenten
├── lib/
│   └── utils.ts          # Hulpfuncties
└── ...
```
