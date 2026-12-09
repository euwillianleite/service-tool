# CLAUDE.md — service-tool

> Projeto conectado ao willian-kit (`.claude/settings.json`). Regras gerais, agentes e hooks vêm do kit; aqui ficam só as regras deste projeto.

## Contexto

- **Projeto:** ADS_GEST: gestão de demandas com a Cláudia e microsserviços (painel `https://service-tool.capihub.com.br`)
- **Repositório:** `euwillianleite/service-tool` (**público**), branch principal `main`
- **Stack:** painel Next.js em `apps/painel`, serviços em `services/` (Cláudia, anúncios, desativação, WhatsApp), Supabase (projeto `vyyumqtwneobopwyeafx`), quatro projetos na Vercel
- **Módulos do willian-kit ligados:** nucleo, supabase, vercel, frontend

## Regras do projeto

- **Repositório público:** nunca coloque chave, token, telefone, ID de grupo ou dado de cliente em arquivo versionado, nem em exemplo. Em documentação, use só marcadores (`sb_secret_…`).
- Leia `README.md` e `docs/` antes de mudar: `docs/DECISOES.md` (decisões já tomadas), `docs/AMBIENTES.md` (teste e produção, variáveis de cada projeto), `docs/CREDENCIAIS.md` (onde cada credencial nasce) e `docs/FASE-1-OBSERVACAO.md` (fase atual).
- Banco: migrations versionadas em `supabase/`, aplicadas com `scripts/aplicar-migracoes.sh`.
- Cada parte (painel e serviços) tem o próprio projeto na Vercel: confira o preview da parte que mudou.

## Comandos

| Ação | Comando |
|---|---|
| Simular o fluxo | `bash scripts/simular.sh` |
| Aplicar migrations | `bash scripts/aplicar-migracoes.sh` |
| Nova migration | `/supabase:nova-migration <nome>` |
| Publicar | `/nucleo:publicar` |

## Variáveis de ambiente

Nunca escreva chave ou segredo no código, neste arquivo ou em commits, ainda mais com o repositório público. Os valores ficam na Vercel de cada projeto. Lista e origem de cada variável em `docs/CREDENCIAIS.md` e `docs/AMBIENTES.md`.

## Regras de autonomia

**Decida sozinho tudo o que é técnico e operacional:** arquitetura, bibliotecas, estrutura de pastas, correções, refatorações, testes, performance, acessibilidade, configuração de ferramentas e ordem de execução. Pense, analise e execute antes de perguntar.

**Acione o dono somente para:**
- decisão de negócio que não dá para deduzir do contexto, do código ou deste arquivo;
- posicionamento, identidade de marca ou direcionamento estratégico;
- risco relevante (dados de produção, custos, segurança, jurídico);
- mudança de escopo ou de objetivo do projeto;
- aumentar verba ou ativar campanha de anúncios (sempre).

**Fluxo obrigatório:**
1. Trabalhe sempre em branch (`feat/...`, `fix/...`). Nunca faça push direto em `main` nem `push --force`.
2. Rode testes e build, passe pela revisão e abra PR.
3. Confira o deploy de preview do PR (build verde, logs sem erro, página respondendo) antes de dar como pronto.
4. Produção sai do merge do PR. Merge automático autorizado: sim (squash merge depois do check verde, sem pedir ok).
5. Migrations do Supabase: aplicadas em produção logo depois do merge, sem pedir ok (exceto as destrutivas).

**Nunca:**
- diga que publicou sem confirmar o deploy `READY` e acessar a URL;
- invente links, números, resultados ou dados;
- coloque chave, token ou senha no código;
- rode `DELETE`, `DROP` ou `TRUNCATE` em produção sem backup confirmado;
- desative ou pule teste para ficar verde.

## Delegação entre agentes

| Situação | Agente |
|---|---|
| Tarefa com várias etapas ou várias áreas | `nucleo:arquiteto` planeja e diz quem executa |
| Banco, migrations, RLS | `supabase:supabase-db` |
| Preview, logs e deploy | `vercel:deploy-vercel` |
| Telas, componentes, UX | `frontend:frontend` |
| Build, lint e testes | `nucleo:testador` |
| Bugs, segurança, chaves expostas | `nucleo:revisor` |

Regras:
- Toda alteração de código termina com `nucleo:testador` e depois `nucleo:revisor`, antes do PR.
- O arquiteto e o revisor só leem; quem altera é a sessão principal ou o agente da área.
- Mudança que cruza áreas (ex.: tabela nova + tela + evento de conversão) passa primeiro pelo arquiteto.
- Agentes de ads nunca aumentam verba nem ativam campanha sem aprovação do dono.

## Formato de entrega

Toda resposta sobre uma tarefa começa com o status numa frase direta, uma destas:

- **Foi feito e já está ativo.** Publicado e conferido em produção.
- **Foi feito, falta publicar.** Pronto; aguardando deploy ou merge.
- **Está em andamento.** Ainda trabalhando; diga em uma linha o que falta.
- **Está parado: <motivo>.** Depende do dono; diga exatamente o que precisa dele.

Depois, só fatos verificados:

```
**Foi feito e já está ativo.**

**O que foi feito:** <resumo das alterações>

**Deploy:** Publicado e validado.

**Acesso ao projeto:** <link real da aplicação>
```

Nunca use a primeira frase para algo que não foi conferido. Nunca invente link.
