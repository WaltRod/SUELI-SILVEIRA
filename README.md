# Sueli Silveira — Espaço Beleza

Landing page estática, organizada para versionamento no GitHub e publicação no Cloudflare Pages.

## Estrutura

```text
.
├── index.html
├── _headers
├── assets/
│   ├── css/
│   │   ├── main.css
│   │   └── motion.css
│   ├── images/
│   │   ├── about/
│   │   ├── brand/
│   │   ├── cta/
│   │   ├── experience/
│   │   ├── hero/
│   │   ├── results/
│   │   └── services/
│   └── videos/
└── out/                  # Arquivo local; ignorado pelo Git
```

## Executar localmente

Não há dependências, framework ou etapa de build. Abra `index.html` no navegador ou sirva a pasta com qualquer servidor HTTP estático.

## Publicar no Cloudflare Pages

- Framework preset: `None`
- Build command: deixe vazio
- Build output directory: `.`
- Production branch: `main`

O arquivo `_headers` contém cabeçalhos de segurança básicos e cache para os assets.

## Manutenção

- Estilos de layout e componentes: `assets/css/main.css`
- Transições, animações e redução de movimento: `assets/css/motion.css`
- Número de WhatsApp em formato internacional: procure por `5531981216838` em `index.html`
- Materiais antigos, referências e assets não usados: `out/` (não são enviados ao GitHub)
