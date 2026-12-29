# Benigno Soluções — Sistema de Gestão de Competências

Projeto acadêmico da PUC Goiás (2026/2) para o cenário da **RH Soluções**: metas, competências, desempenho e satisfação de colaboradores. Sistema análogo de referência: Culture Amp.

## Minha parte neste projeto — André Alancardete

**Banco de dados PostgreSQL de um sistema de gestão de pessoas, da modelagem aos testes.** Projeto acadêmico em equipe (PUC Goiás, 2026/2): fui responsável pelo banco, revisei o back-end e contribuí no documento de arquitetura.

**Tecnologias:** PostgreSQL 17 · SQL · PL/pgSQL · PowerShell · Git e GitHub (pull requests)

### Competências demonstradas

- **Modelagem relacional:** DDL com chaves estrangeiras, restrições `CHECK` e `EXCLUDE` (períodos sem sobreposição) e índices para consultas de agregado e retenção. [001_ddl_recorte.sql](db/001_ddl_recorte.sql)
- **Consolidação das regras de negócio:** auxiliei na consolidação das regras de negócio do projeto.
- **Regras de negócio no banco:** funções e gatilhos em PL/pgSQL para as regras que o esquema sozinho não garante. [003_regras_semanticas.sql](db/003_regras_semanticas.sql)
- **Segurança e privacidade:** papéis separados para aplicação e manutenção, escuta apenas local, credencial separada do cadastro e rotinas de retenção de dados. [configuração](docs/banco/1.9-postgresql.md) · [retenção](docs/banco/1.7-retencao.md)
- **Dados derivados:** agregados semanais invalidados por evento, views e auditoria. [005](db/005_agregados_invalidacao.sql) · [006](db/006_derivados_auditoria.sql)
- **Qualidade e reprodutibilidade:** testes em SQL, seed com 50 usuários, 10 departamentos e 52 semanas ISO, e script que aplica tudo em ordem e para na primeira falha. [testes](db/testes/) · [executar_tudo.ps1](db/executar_tudo.ps1)
- **Documentação técnica:** conferência do modelo ER e do dicionário de dados contra o DDL, esquema físico gerado do catálogo e diagrama de classes. [docs/banco](docs/banco/)
- **Arquitetura de software:** requisitos e escopo, decisões arquiteturais, visão de contexto, desenho detalhado e segurança e tratamento de erros (itens 2.1, 2.2, 2.3, 2.7 e 2.8). [aps/](aps/)

> Este repositório é uma cópia do projeto em equipe [LucasRikelmi/benigno-gestao-competencias](https://github.com/LucasRikelmi/benigno-gestao-competencias). O sistema é da equipe inteira (ver [Equipe e autoria](#equipe-e-autoria)). Os links de demonstração, quadros, issues e PRs abaixo apontam para o original.

---

**Demonstração:** https://lucasrikelmi.github.io/benigno-gestao-competencias/

**Documento de arquitetura (Parte III, PDF):** [aps/documento/Benigno_Solucoes_Parte_III_Arquitetura_v10.pdf](aps/documento/Benigno_Solucoes_Parte_III_Arquitetura_v10.pdf)

A demonstração é o front-end real com uma API simulada no navegador, com dados fictícios e sem banco. O painel "demo", no canto inferior, entra em cada perfil (Colaborador, Gestor, RH, Diretoria e Administração) e troca de perfil sem sair. Nada é gravado: ao recarregar, os dados voltam ao estado inicial. Ela mostra as telas e as regras do cliente. Não demonstra o back-end, a persistência nem a segurança do servidor.

## Quadros Kanban (GitHub Projects)

- [Benigno.log](https://github.com/users/grazidsm/projects/1/views/1): requisitos (pasta `requisitos/`).
- [SoftwareWeb.log](https://github.com/users/LucasRikelmi/projects/1): arquitetura, front-end e back-end (APS).

Os quadros continuam nos repositórios de origem e apontam para as issues e os PRs originais.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| [requisitos/](requisitos/) | Engenharia de requisitos: visão, especificação, casos de uso, custos, questionários, entrevistas e protótipo |
| [aps/](aps/) | Documento de arquitetura web (seções, diagramas, gestão e apêndices) |
| [docs/](docs/) | Telas do protótipo, diagramas de estado, seções do documento (`docs/secoes/`) e documentação do banco (`docs/banco/`) |
| [db/](db/) | Banco de dados do recorte: DDL, seed de demonstração, regras, retenção, agregados e testes em SQL |
| [app/front/](app/front/) | Front-end em HTML, CSS e JavaScript sem framework |
| [app/back/](app/back/) | API em Node.js/Express com PostgreSQL; itens 3.1 a 3.13 em `app/back/docs/itens/` |

## Como executar

**Front-end com API simulada** (não precisa de banco):

```bash
cd app/front
node dev/servidor.mjs   # http://127.0.0.1:8080/
```

Usuários de teste em [app/front/README.md](app/front/README.md).

**Sistema completo** (Node.js 20 ou superior e PostgreSQL): o front em `app/front` repassa `/api` para a API real em `app/back`, na mesma origem, como o Nginx faz em produção. Passo a passo em [app/back/README.md](app/back/README.md#teste-ponta-a-ponta-front--api--postgresql).

## Testes

Executados em 29/12/2026, com Node.js 22 e PostgreSQL 18:

| O quê | Resultado |
|---|---|
| Migrações do banco (`schema.sql` e `002` a `017`) em banco vazio | aplicadas sem erro |
| Testes de unidade do back-end (`npm test` em `app/back`) | 154 de 154 |
| Front contra a API real e o PostgreSQL (`testes/back-real.py`) | 26 de 26 |
| Estados das telas com a API simulada (`testes/estados.py`) | sem falhas |
| Layout de 360 a 1920 px e console (`testes/varredura.py`) | sem problemas |

O teste ponta a ponta entra com os cinco perfis e grava check-in, meta, pessoa, pergunta, parâmetros e perfil no banco. Ele também confere o painel da equipe, o log de acesso, a resposta 404 para tela de outro perfil, a recusa de e-mail duplicado (409), a proteção CSRF (403) e o 401 sem sessão.

Não testado aqui: o Nginx com TLS (`testes/nginx.py` precisa de um Nginx real, com o modelo em `app/front/dev/nginx-exemplo.conf`), carga e concorrência.

## Equipe e autoria

Autoria conforme o histórico de commits e os itens originais:

| Pessoa | Parte |
|---|---|
| Lucas Rikelmi (`LucasRikelmi`) | Documento de arquitetura (`aps/`, maior parte), front-end (`app/front/`), unificação dos repositórios, demonstração e testes ponta a ponta |
| Kamilly Benigno (`kamy-beningo`) | API (`app/back/`, itens 3.1 a 3.13) e integração inicial com o front; contribuições na APS |
| Grazieli da Silva Macedo (`grazidsm`) | Engenharia de requisitos (`requisitos/`) e quadro Benigno.log; seções 4.1 a 4.23 do documento (`docs/secoes/`) |
| André Alancardete (`alancardete`) | Banco de dados (`db/` e `docs/banco/`, itens 1.1 a 1.9) e revisão do back-end; contribuições na APS |

O front-end foi desenvolvido com o Claude (ver Uso de IA); por isso parte dos commits de `app/front/` está em nome de `Claude`.

## Origem e rastreabilidade

Este repositório unifica [aps-arquitetura](https://github.com/LucasRikelmi/aps-arquitetura) e [BenignoSolucoes](https://github.com/grazidsm/BenignoSolucoes). **Os originais são a evidência primária.**

- Os commits mantêm autor, data e SHA. Os merges de unificação foram feitos em 29/12/2026.
- [109 issues](https://github.com/LucasRikelmi/benigno-gestao-competencias/issues?q=is%3Aissue) e [126 PRs](https://github.com/LucasRikelmi/benigno-gestao-competencias/pulls?q=is%3Apr) foram recriados. Como recriação, constam no GitHub em nome de `LucasRikelmi` e com a data de 29/12/2026.
- Autor, datas, aprovações, merge e responsáveis originais estão no topo de cada item. Aprovações aparecem como texto; itens sem aprovação registrada estão indicados.
- Filtros: `label:origem:aps`, `label:origem:benigno` e, nos PRs, `label:autor:<login>`.
- Os PRs já mergeados na origem apontam para branches `pr/<origem>-<número>/base`. As demais branches originais têm o prefixo `aps/` ou `benigno/`.
- 73 PRs ficaram abertos na origem, sem aprovação registrada. Na unificação, `LucasRikelmi` os aprovou e mergeou na `main` em 29/12/2026, com um comentário em cada PR. O do front-end (#2) foi fechado sem merge porque o conteúdo já estava na `main`. Arquivos que esses PRs criavam na raiz foram movidos para `requisitos/00-gerenciamento/issues/` e `app/back/docs/itens/`.

## Uso de IA

O projeto usou o Claude (Anthropic), registrado nos commits, nos itens do documento e no apêndice de prompts. A unificação deste repositório também foi executada com o Claude.

## Contribuição

Fluxo da equipe em [CONTRIBUTING.md](CONTRIBUTING.md). Histórico da reorganização em [docs/historico/README-aps.md](docs/historico/README-aps.md).
