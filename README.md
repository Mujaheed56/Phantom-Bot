# Phantom Bot

Self-hosted WhatsApp bot built with Node.js and Baileys featuring 343 commands across AI, downloads, group moderation, media tools, games, economy, and Islamic utilities.

![Version](https://img.shields.io/badge/Version-v6.0.0-18181b?style=flat-square)
![Commands](https://img.shields.io/badge/Commands-343-2563eb?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-18+-16a34a?style=flat-square)
![Baileys](https://img.shields.io/badge/Baileys-7.0.0--rc13-ea580c?style=flat-square)

> **Don't want deployment stress?** Try **[Phantom Mini](https://mini.usebotforge.app/)** — hosted 24/7 with a web dashboard, remote command console, and instant WhatsApp pairing. Zero server setup required.

---

## Quick Start

1. Obtain a `SESSION_ID` from the [Pairing Portal](https://phantom-session-web.onrender.com).
2. Clone the repository, install dependencies, and configure your `.env` file.
3. Start the bot process.

```bash
git clone https://github.com/Mujaheed56/Phantom-Bot.git
cd Phantom-Bot
npm install
cp .env.example .env
npm start
```

---

## Configuration

Configure environment variables in `.env` or edit `config.js` directly. Only `SESSION_ID` and `GEMINI_API_KEY` are required for a working setup.

### Core Settings

| Variable | Description | Required |
|---|---|---|
| `SESSION_ID` | Session token generated from the pairing portal | Yes |
| `OWNER_NUMBER` | Override default owner phone number | Optional |
| `PREFIX` | Command trigger prefix (default: `!`) | Optional |
| `AUTO_READ` | Mark incoming messages as read automatically | Optional |
| `AUTO_TYPING` | Show typing indicator while generating replies | Optional |
| `TIMEZONE` | Timezone for prayer times and reminders (default: `Africa/Lagos`) | Optional |

### AI Providers

| Variable | Provider | Default Model | Required |
|---|---|---|---|
| `GEMINI_API_KEY` | [Google AI Studio](https://aistudio.google.com/app/apikey) | `gemini-3.6-flash` | Yes |
| `GROK_API_KEY` | [xAI Console](https://console.x.ai/) | `grok-4.6` | Optional |
| `OPENAI_API_KEY` | [OpenAI Platform](https://platform.openai.com/api-keys) | `gpt-5.6-sol` | Optional |
| `CLAUDE_API_KEY` | [Anthropic Console](https://console.anthropic.com/settings/keys) | `claude-opus-5` | Optional |
| `PERPLEXITY_API_KEY` | [Perplexity API](https://www.perplexity.ai/settings/api) | `sonar-reasoning` | Optional |
| `DEEPSEEK_API_KEY` | [DeepSeek Platform](https://platform.deepseek.com/api_keys) | `deepseek-v4-pro` | Optional |
| `OPENROUTER_API_KEY` | [OpenRouter](https://openrouter.ai/keys) | `meta-llama/llama-3.3-70b-instruct:free` | Optional |
| `TOGETHER_API_KEY` | [Together AI](https://api.together.xyz/settings/api-keys) | `meta-llama/Llama-3.3-70B-Instruct-Turbo` | Optional |
| `MISTRAL_API_KEY` | [Mistral Console](https://console.mistral.ai/api-keys/) | `mistral-large-latest` | Optional |

### Voice and Feature Keys

| Variable | Provider | Usage | Required |
|---|---|---|---|
| `FISH_AUDIO_API_KEY` | [Fish Audio](https://fish.audio/) | Neural voice synthesis (`s2.1-pro-free`) | Optional |
| `ELEVENLABS_API_KEY` | [ElevenLabs](https://elevenlabs.io/app/settings/api-keys) | Text-to-speech voice generation | Optional |
| `REMOVEBG_API_KEY` | [Remove.bg](https://www.remove.bg/dashboard#api-key) | Image background removal | Optional |
| `FOOTBALL_API_KEY` | [API-Football](https://www.api-football.com/) | Live football scores, tables, and player stats | Optional |

---

## Commands (343 across 15 categories)

<details>
<summary><strong>AI</strong> (18)</summary>

`ai` · `chatgpt` · `chatpdf` · `claude` · `deepsearch` · `deepseek` · `editimg` · `gemini` · `grok` · `imagine` · `llama` · `mixtral` · `openrouter` · `perplexity` · `removebg` · `solve` · `translate` · `vision`

</details>

<details>
<summary><strong>Converter</strong> (4)</summary>

`bassboost` · `tomp3` · `toptt` · `tovideo`

</details>

<details>
<summary><strong>Download</strong> (16)</summary>

`apk` · `facebook` · `img` · `instagram` · `lyrics` · `mediafire` · `mediainfo` · `pinterest` · `play` · `song` · `spotify` · `tiktok` · `twitter` · `wallpaper` · `yt` · `ytsearch`

</details>

<details>
<summary><strong>Economy</strong> (30)</summary>

`auction` · `balance` · `bet` · `bounty` · `buy` · `crime` · `daily` · `deposit` · `duel` · `fish` · `gamble` · `gift` · `heist` · `inventory` · `jackpot` · `loan` · `lottery` · `mine` · `networth` · `payback` · `register` · `rob` · `sell` · `slots` · `stocks` · `trade` · `transfer` · `weekly` · `withdraw` · `work`

</details>

<details>
<summary><strong>Football</strong> (1)</summary>

`football`

</details>

<details>
<summary><strong>Fun</strong> (40)</summary>

`8ball` · `advice` · `aesthetic` · `birthday` · `choose` · `compatibility` · `compliment` · `confess` · `couple` · `dare` · `emojimix` · `fact` · `fakeinfo` · `flip` · `fortune` · `gaytest` · `hack` · `horoscope` · `joke` · `meme` · `mock` · `pickup` · `quote` · `quotepic` · `rate` · `react` · `reverse` · `roast` · `roll` · `rps` · `say` · `sfx` · `ship` · `simp` · `truth` · `ttt` · `tweet` · `typewriter` · `wasted` · `wordchain`

</details>

<details>
<summary><strong>Games</strong> (24)</summary>

`2048` · `akinator` · `battle` · `blackjack` · `charades` · `connect4` · `dungeon` · `emojiguess` · `flagquiz` · `guess` · `hangman` · `hunt` · `mathquiz` · `minesweeper` · `pet` · `quiz` · `quizduel` · `riddle` · `rpg` · `scramble` · `snake` · `typingrace` · `wordle` · `wouldyourather`

</details>

<details>
<summary><strong>General</strong> (13)</summary>

`alive` · `changelog` · `help` · `info` · `menu` · `owner` · `ping` · `repo` · `report` · `stats` · `store` · `support` · `uptime`

</details>

<details>
<summary><strong>Group</strong> (64)</summary>

`activity` · `add` · `admins` · `allowcmd` · `analytics` · `announce` · `anonymous` · `antibadword` · `antidelete` · `antiflood` · `antiforeign` · `antilink` · `antispam` · `antistatus` · `ar` · `autoreact` · `autorole` · `ban` · `bizhours` · `chatrank` · `del` · `demote` · `gbackup` · `goodbye` · `groupinfo` · `groupreset` · `grouptransfer` · `hidetag` · `kick` · `kickall` · `leaderboard` · `link` · `list` · `mediaonly` · `members` · `modstats` · `mute` · `muteall` · `notes` · `pin` · `poll` · `promote` · `purge` · `recap` · `resetwarn` · `revoke` · `rules` · `setdesc` · `setgoodbye` · `setgrouppp` · `setname` · `setwelcome` · `sgroupadd` · `slowmode` · `tag` · `tagall` · `tempban` · `unmute` · `votekick` · `warn` · `welcome` · `whisper` · `whitelist` · `wrapped`

</details>

<details>
<summary><strong>Islamic</strong> (26)</summary>

`asmaul` · `dhikr` · `dua` · `duas99` · `fasting` · `fiqh` · `hadith` · `hajj` · `iftar` · `islamicdate` · `islamichistory` · `islamicname` · `islamicquiz` · `islamicschedule` · `juz` · `prayer` · `prophet` · `quran` · `quranaudio` · `ramadan` · `sadaqah` · `sahih` · `seerah` · `surah` · `tafsir` · `zakat`

</details>

<details>
<summary><strong>Media</strong> (11)</summary>

`addtext` · `blur` · `circle` · `deepfry` · `enhance` · `gif` · `grayscale` · `invert` · `pixelate` · `triggered` · `trim`

</details>

<details>
<summary><strong>Owner</strong> (32)</summary>

`addsudo` · `anticall` · `autoread` · `autoreply` · `autostatusview` · `autotyping` · `block` · `broadcast` · `busautoreply` · `chatbot` · `clear` · `eval` · `exec` · `feedback` · `fullbackup` · `globalban` · `hideinimg` · `logmessages` · `maintenance` · `premium` · `private` · `resetdb` · `restart` · `restore` · `revealimg` · `setprefix` · `setprovider` · `shutdown` · `train` · `unblock` · `update` · `voicebot`

</details>

<details>
<summary><strong>Plugins</strong> (1)</summary>

`plugins`

</details>

<details>
<summary><strong>Search</strong> (11)</summary>

`anime` · `antonym` · `book` · `country` · `detectlang` · `imdb` · `manga` · `nasa` · `recipe` · `synonym` · `urban`

</details>

<details>
<summary><strong>Utility</strong> (52)</summary>

`afk` · `afklist` · `avatar` · `base64` · `bmi` · `calc` · `carbon` · `chart` · `count` · `crypto` · `currency` · `define` · `diary` · `encode` · `flashcards` · `font` · `github` · `groupvcf` · `hexcolor` · `invoice` · `iplookup` · `mathsolve` · `news` · `ocr` · `password` · `pastebin` · `profile` · `qr` · `qrread` · `remind` · `run` · `save` · `schedule` · `shop` · `shorten` · `speedtest` · `ss` · `sticker` · `stickerbank` · `tempmail` · `timezone` · `todo` · `toimg` · `topdf` · `tp` · `tts` · `unitconvert` · `vcf` · `vv` · `weather` · `whois` · `wiki`

</details>

---

## Deployment

### Managed Option: Phantom Mini

Don't want deployment stress? Try **[Phantom Mini](https://mini.usebotforge.app/)** — no servers, no environment variables, and no manual pairing strings. Connect your WhatsApp number directly from the web portal and manage settings, AI Twin, Voice Whisperer, and remote commands from the dashboard.

### BotForge (Official Hosting)

Keep your self-hosted instance running 24/7 with automatic restarts and persistent session storage on [BotForge](https://www.usebotforge.app/).

[![Deploy on BotForge](https://img.shields.io/badge/Deploy%20on-BotForge-2563eb?style=for-the-badge)](https://www.usebotforge.app/)

- One-click deployment without manual server provisioning
- Automatic restarts and persistent WhatsApp auth storage across redeploys
- Real-time log streaming and CPU/RAM metrics at [usebotforge.app](https://www.usebotforge.app/)

### Render

1. Create a **Background Worker** on [Render](https://render.com/deploy) connected to your repository.
2. Add `SESSION_ID`, `GEMINI_API_KEY`, and any optional keys in Environment Variables.
3. Deploy using `npm start`.

### Heroku

```bash
heroku create
git push heroku main
```

### Railway or VPS

```bash
git clone https://github.com/Mujaheed56/Phantom-Bot.git
cd Phantom-Bot
npm install
npm start
```

---

## Links

| Resource | URL |
|---|---|
| Phantom Mini (Hosted) | [mini.usebotforge.app](https://mini.usebotforge.app/) |
| Official Hosting | [usebotforge.app](https://www.usebotforge.app/) |
| Pairing Portal | [phantom-session-web.onrender.com](https://phantom-session-web.onrender.com) |
| Repository | [github.com/Mujaheed56/Phantom-Bot](https://github.com/Mujaheed56/Phantom-Bot) |
| WhatsApp Channel | [whatsapp.com/channel/0029Vb7luTs4NVirFizIEE2A](https://whatsapp.com/channel/0029Vb7luTs4NVirFizIEE2A) |

---

## License

Free to use, modify, and distribute under the following terms:

- Commercial sale of this bot or modified derivatives is prohibited.
- Paid access or commercial bundling is prohibited.
- Original attribution and repository links must remain intact.

See [LICENSE](LICENSE) for complete terms.

