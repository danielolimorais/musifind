<template>
  <div class="app">
    <header class="header">
      <div class="logo">
        <span class="logo-icon">
          <svg width="28" height="28" viewBox="0 0 28 28" fill="none">
            <circle cx="14" cy="14" r="12" stroke="#E85D3F" stroke-width="1.5"/>
            <circle cx="14" cy="14" r="7" stroke="#E85D3F" stroke-width="1.5"/>
            <circle cx="14" cy="14" r="2.5" fill="#E85D3F"/>
            <line x1="14" y1="2" x2="14" y2="6" stroke="#E85D3F" stroke-width="1.5" stroke-linecap="round"/>
            <line x1="14" y1="22" x2="14" y2="26" stroke="#E85D3F" stroke-width="1.5" stroke-linecap="round"/>
            <line x1="2" y1="14" x2="6" y2="14" stroke="#E85D3F" stroke-width="1.5" stroke-linecap="round"/>
            <line x1="22" y1="14" x2="26" y2="14" stroke="#E85D3F" stroke-width="1.5" stroke-linecap="round"/>
          </svg>
        </span>
        <span class="logo-text">musi<em>find</em></span>
      </div>
      <nav class="nav">
        <a href="#" class="nav-link active">descobrir</a>
        <a href="#" class="nav-link">histórico</a>
      </nav>
    </header>

    <main class="main">
      <section class="hero">
        <p class="hero-eyebrow">encontre qualquer música</p>
        <h1 class="hero-title">Descreva o que<br/>você está ouvindo</h1>
        <p class="hero-sub">Letra, melodia, emoção — nós encontramos.</p>
      </section>

      <section class="search-section">
        <div class="search-box" :class="{ focused: isFocused, loading: isLoading }">
          <div class="waveform" v-if="isLoading">
            <span v-for="i in 12" :key="i" class="wave-bar" :style="{ animationDelay: `${i * 0.08}s` }"></span>
          </div>
          <textarea
            v-model="query"
            ref="textareaRef"
            class="search-input"
            placeholder="Ex: aquela música lenta dos anos 80 com piano e uma voz feminina que fala sobre chuva..."
            rows="4"
            @focus="isFocused = true"
            @blur="isFocused = false"
            @keydown.ctrl.enter="search"
            @keydown.meta.enter="search"
            :disabled="isLoading"
          ></textarea>
          <div class="search-footer">
            <span class="hint">Ctrl + Enter para buscar</span>
            <button class="search-btn" @click="search" :disabled="isLoading || !query.trim()">
              <span v-if="!isLoading">encontrar</span>
              <span v-else>buscando...</span>
            </button>
          </div>
        </div>

        <div class="chips">
          <button
            v-for="chip in exampleChips"
            :key="chip"
            class="chip"
            @click="query = chip"
          >{{ chip }}</button>
        </div>
      </section>

      <section class="results-section" v-if="result || error">
        <Transition name="fade">
          <div v-if="error" class="error-card">
            <span class="error-icon">!</span>
            <p>{{ error }}</p>
          </div>
        </Transition>

        <Transition name="slide-up">
          <div v-if="result" class="result-card">
            <div class="result-header">
              <div class="result-vinyl">
                <div class="vinyl-inner"></div>
              </div>
              <div class="result-meta">
                <p class="result-label">resultado</p>
                <h2 class="result-title">{{ result.title }}</h2>
                <p class="result-artist">{{ result.artist }}</p>
                <div class="result-tags">
                  <span class="tag" v-if="result.year">{{ result.year }}</span>
                  <span class="tag" v-if="result.genre">{{ result.genre }}</span>
                  <span class="tag confidence" v-if="result.confidence">
                    {{ result.confidence }}% certeza
                  </span>
                </div>
              </div>
            </div>

            <div class="result-body">
              <p class="result-explanation">{{ result.explanation }}</p>
            </div>

            <div class="result-actions">
              <a
                v-if="result.spotifyQuery"
                :href="`https://open.spotify.com/search/${encodeURIComponent(result.spotifyQuery)}`"
                target="_blank"
                class="action-btn spotify"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 0C5.4 0 0 5.4 0 12s5.4 12 12 12 12-5.4 12-12S18.66 0 12 0zm5.521 17.34c-.24.359-.66.48-1.021.24-2.82-1.74-6.36-2.101-10.561-1.141-.418.122-.779-.179-.899-.539-.12-.421.18-.78.54-.9 4.56-1.021 8.52-.6 11.64 1.32.42.18.479.659.301 1.02zm1.44-3.3c-.301.42-.841.6-1.262.3-3.239-1.98-8.159-2.58-11.939-1.38-.479.12-1.02-.12-1.14-.6-.12-.48.12-1.021.6-1.141C9.6 9.9 15 10.561 18.72 12.84c.361.181.54.78.241 1.2zm.12-3.36C15.24 8.4 8.82 8.16 5.16 9.301c-.6.179-1.2-.181-1.38-.721-.18-.601.18-1.2.72-1.381 4.26-1.26 11.28-1.02 15.721 1.621.539.3.719 1.02.419 1.56-.299.421-1.02.599-1.559.3z"/>
                </svg>
                abrir no Spotify
              </a>
              <a
                v-if="result.youtubeQuery"
                :href="`https://www.youtube.com/results?search_query=${encodeURIComponent(result.youtubeQuery)}`"
                target="_blank"
                class="action-btn youtube"
              >
                <svg width="16" height="16" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/>
                </svg>
                buscar no YouTube
              </a>
              <button class="action-btn secondary" @click="reset">
                nova busca
              </button>
            </div>
          </div>
        </Transition>
      </section>
    </main>

    <footer class="footer">
      <p>musifind · powered by <span class="brand">Claude AI</span></p>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface MusicResult {
  title: string
  artist: string
  year?: string
  genre?: string
  confidence?: number
  explanation: string
  spotifyQuery?: string
  youtubeQuery?: string
}

const query = ref('')
const isFocused = ref(false)
const isLoading = ref(false)
const result = ref<MusicResult | null>(null)
const error = ref('')
const textareaRef = ref<HTMLTextAreaElement | null>(null)

const exampleChips = [
  'música lenta com piano e voz feminina sobre chuva',
  'rock anos 70 com guitarra pesada e refrão épico',
  'funk brasileiro animado pra dançar',
  'bossa nova com saxofone e acordes jazzísticos',
]

async function search() {
  if (!query.value.trim() || isLoading.value) return

  isLoading.value = true
  result.value = null
  error.value = ''

  const systemPrompt = `Você é um especialista em música com conhecimento enciclopédico. O usuário vai descrever uma música e você deve identificá-la.

Responda SOMENTE com um JSON válido, sem texto adicional, sem markdown, sem blocos de código. O JSON deve ter exatamente esta estrutura:
{
  "title": "Nome da Música",
  "artist": "Nome do Artista",
  "year": "1985",
  "genre": "Pop",
  "confidence": 85,
  "explanation": "Breve explicação de por que esta é a música, mencionando os elementos descritos pelo usuário.",
  "spotifyQuery": "Nome da Música Nome do Artista",
  "youtubeQuery": "Nome da Música Nome do Artista official"
}

Se não conseguir identificar com certeza razoável, coloque confidence abaixo de 50 e explique o que você entendeu. Nunca invente músicas que não existem.`

  try {
    const response = await fetch('https://api.anthropic.com/v1/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        model: 'claude-sonnet-4-20250514',
        max_tokens: 1000,
        system: systemPrompt,
        messages: [{ role: 'user', content: query.value }],
      }),
    })

    const data = await response.json()
    const text = data.content?.map((b: any) => b.text || '').join('') || ''

    const clean = text.replace(/```json|```/g, '').trim()
    const parsed: MusicResult = JSON.parse(clean)
    result.value = parsed
  } catch (e) {
    error.value = 'Não consegui identificar a música. Tente descrever com mais detalhes — letra, ritmo, emoção, época.'
  } finally {
    isLoading.value = false
  }
}

function reset() {
  result.value = null
  error.value = ''
  query.value = ''
  textareaRef.value?.focus()
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=DM+Sans:wght@300;400;500&display=swap');

* { box-sizing: border-box; margin: 0; padding: 0; }

.app {
  min-height: 100vh;
  background: #FAF8F3;
  color: #1A1612;
  font-family: 'DM Sans', sans-serif;
  display: flex;
  flex-direction: column;
}

/* HEADER */
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.5rem 2.5rem;
  border-bottom: 1px solid rgba(26, 22, 18, 0.08);
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo-icon {
  display: flex;
  align-items: center;
}

.logo-text {
  font-family: 'Playfair Display', serif;
  font-size: 1.4rem;
  font-weight: 400;
  letter-spacing: -0.02em;
  color: #1A1612;
}

.logo-text em {
  font-style: italic;
  color: #E85D3F;
}

.nav {
  display: flex;
  gap: 2rem;
}

.nav-link {
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 400;
  color: rgba(26, 22, 18, 0.45);
  letter-spacing: 0.02em;
  transition: color 0.2s;
}

.nav-link.active,
.nav-link:hover {
  color: #1A1612;
}

/* MAIN */
.main {
  flex: 1;
  max-width: 720px;
  width: 100%;
  margin: 0 auto;
  padding: 4rem 2rem;
}

/* HERO */
.hero {
  text-align: center;
  margin-bottom: 3rem;
}

.hero-eyebrow {
  font-size: 0.75rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #E85D3F;
  margin-bottom: 1rem;
  font-weight: 500;
}

.hero-title {
  font-family: 'Playfair Display', serif;
  font-size: clamp(2.2rem, 5vw, 3.5rem);
  font-weight: 400;
  line-height: 1.15;
  letter-spacing: -0.02em;
  color: #1A1612;
  margin-bottom: 1rem;
}

.hero-sub {
  font-size: 1rem;
  color: rgba(26, 22, 18, 0.5);
  font-weight: 300;
}

/* SEARCH */
.search-section {
  margin-bottom: 3rem;
}

.search-box {
  background: #fff;
  border: 1.5px solid rgba(26, 22, 18, 0.12);
  border-radius: 16px;
  overflow: hidden;
  transition: border-color 0.25s, box-shadow 0.25s;
  position: relative;
}

.search-box.focused {
  border-color: #E85D3F;
  box-shadow: 0 0 0 3px rgba(232, 93, 63, 0.1);
}

.search-box.loading {
  border-color: rgba(232, 93, 63, 0.4);
}

.waveform {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  padding: 1.2rem 1.5rem 0;
  height: 40px;
}

.wave-bar {
  display: block;
  width: 3px;
  background: #E85D3F;
  border-radius: 2px;
  animation: wave 1.1s ease-in-out infinite alternate;
  opacity: 0.7;
}

@keyframes wave {
  from { height: 6px; }
  to { height: 28px; }
}

.search-input {
  width: 100%;
  border: none;
  outline: none;
  background: transparent;
  font-family: 'DM Sans', sans-serif;
  font-size: 1rem;
  line-height: 1.65;
  color: #1A1612;
  resize: none;
  padding: 1.25rem 1.5rem;
  min-height: 110px;
}

.search-input::placeholder {
  color: rgba(26, 22, 18, 0.3);
  font-weight: 300;
}

.search-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.85rem 1.25rem;
  border-top: 1px solid rgba(26, 22, 18, 0.06);
  background: rgba(26, 22, 18, 0.015);
}

.hint {
  font-size: 0.75rem;
  color: rgba(26, 22, 18, 0.3);
}

.search-btn {
  background: #1A1612;
  color: #FAF8F3;
  border: none;
  border-radius: 8px;
  padding: 0.55rem 1.25rem;
  font-family: 'DM Sans', sans-serif;
  font-size: 0.875rem;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s, opacity 0.2s;
  letter-spacing: 0.02em;
}

.search-btn:hover:not(:disabled) {
  background: #E85D3F;
}

.search-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* CHIPS */
.chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 1rem;
}

.chip {
  background: transparent;
  border: 1px solid rgba(26, 22, 18, 0.15);
  border-radius: 999px;
  padding: 0.35rem 0.9rem;
  font-family: 'DM Sans', sans-serif;
  font-size: 0.8rem;
  color: rgba(26, 22, 18, 0.55);
  cursor: pointer;
  transition: all 0.2s;
}

.chip:hover {
  border-color: #E85D3F;
  color: #E85D3F;
  background: rgba(232, 93, 63, 0.04);
}

/* RESULTS */
.error-card {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  background: #fff;
  border: 1px solid rgba(232, 93, 63, 0.3);
  border-radius: 12px;
  padding: 1.25rem;
  color: #c0391a;
  font-size: 0.9rem;
}

.error-icon {
  font-weight: 700;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: rgba(232, 93, 63, 0.12);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  font-size: 0.75rem;
}

/* RESULT CARD */
.result-card {
  background: #fff;
  border: 1px solid rgba(26, 22, 18, 0.1);
  border-radius: 20px;
  overflow: hidden;
}

.result-header {
  display: flex;
  gap: 1.75rem;
  align-items: center;
  padding: 2rem;
  border-bottom: 1px solid rgba(26, 22, 18, 0.06);
}

.result-vinyl {
  flex-shrink: 0;
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background: conic-gradient(from 0deg, #1A1612 0%, #2d2925 30%, #1A1612 60%, #2d2925 90%, #1A1612 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  animation: spin 4s linear infinite;
}

.vinyl-inner {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background: #E85D3F;
  border: 3px solid #FAF8F3;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.result-meta {
  flex: 1;
}

.result-label {
  font-size: 0.7rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: rgba(26, 22, 18, 0.35);
  margin-bottom: 0.35rem;
}

.result-title {
  font-family: 'Playfair Display', serif;
  font-size: 1.6rem;
  font-weight: 700;
  color: #1A1612;
  line-height: 1.2;
  margin-bottom: 0.3rem;
}

.result-artist {
  font-size: 1rem;
  color: rgba(26, 22, 18, 0.6);
  margin-bottom: 0.75rem;
}

.result-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.tag {
  font-size: 0.75rem;
  padding: 0.2rem 0.65rem;
  border-radius: 999px;
  border: 1px solid rgba(26, 22, 18, 0.15);
  color: rgba(26, 22, 18, 0.5);
}

.tag.confidence {
  background: rgba(232, 93, 63, 0.08);
  border-color: rgba(232, 93, 63, 0.25);
  color: #c0391a;
}

.result-body {
  padding: 1.5rem 2rem;
}

.result-explanation {
  font-size: 0.95rem;
  line-height: 1.75;
  color: rgba(26, 22, 18, 0.65);
  font-weight: 300;
}

.result-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  padding: 1.25rem 2rem 1.75rem;
}

.action-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.6rem 1.2rem;
  border-radius: 8px;
  font-family: 'DM Sans', sans-serif;
  font-size: 0.875rem;
  font-weight: 500;
  text-decoration: none;
  cursor: pointer;
  border: none;
  transition: all 0.2s;
}

.action-btn.spotify {
  background: #1DB954;
  color: #fff;
}

.action-btn.spotify:hover {
  background: #17a348;
}

.action-btn.youtube {
  background: #FF0000;
  color: #fff;
}

.action-btn.youtube:hover {
  background: #cc0000;
}

.action-btn.secondary {
  background: transparent;
  color: rgba(26, 22, 18, 0.5);
  border: 1px solid rgba(26, 22, 18, 0.15);
}

.action-btn.secondary:hover {
  border-color: #1A1612;
  color: #1A1612;
}

/* FOOTER */
.footer {
  text-align: center;
  padding: 2rem;
  font-size: 0.8rem;
  color: rgba(26, 22, 18, 0.3);
  border-top: 1px solid rgba(26, 22, 18, 0.06);
}

.brand {
  color: #E85D3F;
}

/* TRANSITIONS */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

.slide-up-enter-active {
  transition: opacity 0.4s ease, transform 0.4s ease;
}
.slide-up-enter-from {
  opacity: 0;
  transform: translateY(16px);
}

/* RESPONSIVE */
@media (max-width: 600px) {
  .header {
    padding: 1.25rem 1.25rem;
  }
  .main {
    padding: 2.5rem 1.25rem;
  }
  .result-header {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>