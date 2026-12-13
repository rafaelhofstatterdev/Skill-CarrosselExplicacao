# Skill-CarrosselExplicacao

Skill **carrossel-explicacao** para Claude Code (até 2026-12-12 se chamava `carrossel`, no repositório Skill-Carrossel): cria carrosséis de Instagram do **Rafazitos (@urafazitos)**, que são política do RS com **dado, fonte e lado**, em linguagem que qualquer trabalhador entende.

## Dois formatos

Este repositório é o carrossel **longo de explicação e opinião**: texto, dado e fonte, lâminas internas em carvão. O carrossel **curto e ilustrado** (poucas palavras, cena em vez de parágrafo, para explicação rápida, humor e serviço útil) está em [Skill-CarrosselCurto](https://github.com/rafaelhofstatterdev/Skill-CarrosselCurto).

## Conteúdo

Serve para qualquer tema: economia, política, filosofia, sociologia, problemas da cidade, erros do capitalismo, socialismo, desenvolvimentismo e notícias do dia.

- `carrossel-explicacao/SKILL.md`: regras fixas, fluxo de trabalho, biblioteca de lâminas e sistema visual.
- `carrossel-explicacao/template.html`: biblioteca com 13 tipos de lâmina (capa com foto, capa sem foto, capa objeto, conceito, texto, tabela, dado gigante, lista, comparação, linha do tempo, frase, citação e CTA). O rodapé e a paginação são gerados automaticamente.
- `carrossel-explicacao/references/tipos.md`: 8 tipos de carrossel (denúncia, conceito, lista, mito × fato, linha do tempo, comparação, problema da cidade, resposta rápida), cada um com sua sequência.
- `carrossel-explicacao/references/linguagem.md`: guia de voz e glossário popular, do termo técnico para a palavra do dia a dia.
- `carrossel-explicacao/references/checklist.md`: checklist para viralizar, compartilhar, converter seguidor, linguagem, rigor e visual.
- `carrossel-explicacao/scripts/render.sh`: renderiza as lâminas em PNG com Chrome headless.
- `exemplos/leite-zucco/`: exemplo completo do tipo denúncia.

## Instalar

```bash
git clone https://github.com/rafaelhofstatterdev/Skill-CarrosselExplicacao.git
ln -s "$PWD/Skill-CarrosselExplicacao/carrossel-explicacao" ~/.claude/skills/carrossel-explicacao
```

## Renderizar

```bash
carrossel-explicacao/scripts/render.sh carrossel-explicacao/template.html saida 13
```

## Como a skill nasceu

Ela saiu de oito iterações sobre o mesmo carrossel. Cada uma deixou uma decisão:

1. A capa precisa parar o scroll, e cada lâmina tem de funcionar sozinha no story.
2. Uma afirmação por lâmina, com gancho e desfecho. O "siga" vai depois da história.
3. O Rafael aparece como autor. Ser engenheiro civil é a credencial, e a metáfora da fundação é a assinatura.
4. O formato é editorial, no estilo do JOTA, com texto corrido e fontes visíveis.
5. Os fatos são checados como atuais, e a causalidade não é inventada.
6. O ritmo alterna lâminas densas e leves, e o CTA pede um comentário.
7. A capa fica centralizada e limpa, sem chapéu. O botão diz "SIGA".
8. A linguagem é popular, entendida por quem não terminou o ensino fundamental.

Fontes: Barlow e Barlow Condensed, de Jeremy Tribby, sob a SIL Open Font License.
