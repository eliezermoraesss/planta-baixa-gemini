# 🏠 Planta da Casa 66m² — Tour 3D Interativo (versão Gemini)

Tour 3D interativo da planta da casa: casa térrea de **66 m²** em terreno de **10 m × 20 m** (planta da construtora), em escala 1:1. Esta é a versão gerada no **Gemini** — a mais completa das duas, com interface em painéis de vidro (glassmorphism).

🌐 **Site publicado:** https://casa-planta-3d-gemini.vercel.app

## A planta

Garagem/fachada, sala de estar, sala de jantar, cozinha, hall, três dormitórios (sendo uma suíte), banheiro social, banheiro da suíte e área de serviço/lavanderia — mobiliados e com texturas procedurais (porcelanato, madeira, grama, calçada).

## Recursos desta versão

- 🚶 **Passeio em primeira pessoa** pelos cômodos
- 🛸 **Órbita / Planta 3D**: girar, zoom e mover a câmera livremente (OrbitControls)
- 🏠 **Ocultar/mostrar o teto** para ver a planta por cima
- ☀️🌙 **Modo dia/noite**, com iluminação interna acendendo à noite
- 📍 **Teleporte rápido para 12 lugares**: fachada/garagem, sala de estar, sala de jantar, cozinha, hall, dormitório 01, banho social, dormitório 02, banho suíte, suíte, área de serviço e vista aérea
- 🏷️ Indicador do ambiente atual no menu de teleporte
- 📱 **D-pad na tela** para andar no celular (modo passeio)
- ⌨️ **Controles desktop**: `W A S D` ou setas para andar, arrastar o mouse para olhar, `Q`/`E` para subir/descer a altura da câmera; no modo órbita, scroll dá zoom e botão direito move a câmera

## Como rodar localmente

É um site estático de arquivo único — não precisa instalar nada:

```bash
# opção 1: abrir direto no navegador
open index.html

# opção 2: servidor estático simples
python3 -m http.server 8000
# depois acesse http://localhost:8000
```

## Tecnologia

- HTML + JavaScript, sem build
- [Three.js](https://threejs.org/) (r128) + OrbitControls via CDN
- [Tailwind CSS](https://tailwindcss.com/) via CDN e fonte Inter (Google Fonts)
- ⚠️ **É preciso internet** para abrir o tour: Three.js, Tailwind e a fonte são carregados de CDN externa; sem eles a página carrega, mas o 3D não renderiza

## Outras versões do mesmo projeto

- **Versão Claude** (leve e direta): https://casa-planta-3d-claude.vercel.app
- **Versão Muse** (juntando o melhor das duas): https://casa-planta-3d-muse.vercel.app
