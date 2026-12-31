# JW Programa Lite

Versão simples do JW Programa (PWA, offline, em português) com só o essencial:

- **Reuniões** por semana (4 ou 5 semanas por mês), com copiar para outras semanas
- **Pregação** (Meu Programa, com calendário e designação)
- **Relatório de campo** (cronómetro, atividade por dia e relatório do mês)

> Projeto independente, criado por um programador particular. **Não foi criado, patrocinado nem
> aprovado pelas Testemunhas de Jeová** e não é um recurso oficial.

## Ficheiros

| Ficheiro | Função |
|---|---|
| `index.html` | Estrutura dos ecrãs |
| `style.css` | Estilos (tema claro e escuro) |
| `app.js` | Lógica da aplicação |
| `sw.js` | Service worker (funcionamento sem internet) |
| `manifest.json` | Dados de instalação da PWA |
| `192.png`, `512.png` | Ícones |
| `.nojekyll` | Impede o processamento Jekyll no GitHub Pages |

## Publicar no GitHub Pages

Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
O app fica em `https://<utilizador>.github.io/<repositório>/`.

## Dados

Tudo fica guardado no telemóvel, com o prefixo `lite:`, separado do JW Programa completo
(mesmo estando no mesmo endereço `github.io`). As cópias de segurança dos dois apps são compatíveis:
é possível restaurar no Lite uma cópia feita no app completo.

Não coloque palavras-passe, chaves (`.keystore`, `.jks`) nem dados pessoais neste repositório.
