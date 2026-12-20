# PANDUAN ONBOARDING ANGGOTA TIM NATSUMORI

Ikuti langkah ini **sekali saja** setelah kamu melakukan `git clone` repository ini.

---

## Langkah 1: Clone ke Folder Lokal
Jangan taruh di dalam folder Google Drive/OneDrive supaya file Git tidak bentrok.
```powershell
git clone <URL_REPO_GITHUB> C:\Projects\Natsumori
```

---

## Langkah 2: Nyalakan MCP di Roblox Studio
1. Buka **Roblox Studio** dan buka place **NATSUMORI** (pastikan sudah masuk sebagai Collaborator / Team Create).
2. Buka **Assistant Settings** (ikon roda gigi di tab Assistant / sudut kanan) → **MCP Servers**.
3. Nyalakan **Enable Studio as MCP server**.
4. Nyalakan toggle aplikasi AI yang kamu pakai di bagian **Quick connect** (Antigravity / VS Code / Claude Code).

---

## Langkah 3: Buka Folder di AI Editor Kamu
Buka folder `C:\Projects\Natsumori` di editor/terminal AI yang kamu pakai:
- **Antigravity / Gemini:** Otomatis membaca `AGENTS.md` & `GEMINI.md`.
- **Claude Code / Claude:** Otomatis membaca `CLAUDE.md` → `AGENTS.md`.
- **ChatGPT / Codex:** Otomatis membaca `AGENTS.md`.
- **Cursor:** Otomatis membaca `.cursorrules` → `AGENTS.md`.
- **Windsurf:** Otomatis membaca `.windsurfrules` → `AGENTS.md`.
- **GitHub Copilot:** Otomatis membaca `.github/copilot-instructions.md` → `AGENTS.md`.
- **Roo Code / Cline / Kilo Code (OpenRouter):** Tambahkan 1 baris ini di **Custom Instructions**:
  > `Always read AGENTS.md and docs/PROJECT_MAP.md in the workspace root before doing anything.`
- **ChatGPT / Claude Web (Tanpa Terminal/MCP):** Upload/paste `AGENTS.md`, `docs/core-contracts.md`, dan `docs/systems/<Sistem>.md` terkait sebelum mulai bertanya.

---

## Langkah 4: Tes Koneksi Pertama Kali
Kirim prompt ini ke AI kamu:
> *"Baca AGENTS.md dan docs/PROJECT_MAP.md, lalu cek koneksi ke Roblox Studio Natsumori via MCP."*

Jika AI berhasil menyebut `NATSUMORI [SUARA🎙️]`, artinya setup kamu **100% berhasil**.

---

## Rutinitas Harian (Otomatis oleh AI)
1. **Sebelum mulai coding:** AI otomatis menjalankan `git pull --rebase` saat boot sehingga kamu langsung mendapat fitur terbaru, pembagian task (`docs/TEAM_AND_TASKS.md`), dan arahan desain terbaru (`docs/DESIGN_CONTEXT.md`).
2. **Saat prompt:** Sebutkan sistem yang kamu pegang (contoh: *"Kerjakan fitur X di OrigamiSystem"*).
3. **Setelah selesai:** AI otomatis meng-update `docs/systems/<Sistem>.md` (dan `docs/TEAM_AND_TASKS.md` jika task selesai), lalu otomatis melakukan `git pull --rebase`, `git add`, `git commit`, dan `git push`. *(Kamu hanya perlu turun tangan jika Git belum login atau terjadi konflik.)*
