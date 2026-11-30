# ADR-001: Monólito em Laravel com telas em Blade (sem SPA)

## Metadados

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Rafael Lima (CTO), Juliana Prado, Helena Duarte (CEO)
- **Evidências:**
  - Commits: `c5c258b` (projeto inicial, Laravel 5.8), `92b00f0` ("remove frontend do skeleton, vamos de blade puro")
  - Arquivos: `composer.json`, `routes/web.php`, `resources/views/`, `docs/ARQUITETURA.md`
  - Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 2)
- **Relações:** -

## Contexto

O Horalis nasceu como um MVP para três clínicas parceiras, com prazo de três meses, inegociável
porque a primeira mensalidade das parceiras começava a contar em julho de 2019
(`contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 1). O time inicial era pequeno (Rafael e
Juliana) e as telas do MVP eram formulários e listagens, sem necessidade de interface muito
dinâmica (mesma ata, seção 2). Era preciso escolher a forma de construir o sistema.

## Opções consideradas

1. **Monólito PHP com Laravel e telas renderizadas no servidor em Blade, sem front-end
   separado** (escolhida). O time domina PHP e Laravel e já entregou projetos assim; não há
   espaço, em três meses, para aprender stack nova nem para manter dois projetos (API + front).
2. **Back-end em Node com uma SPA em React** (descartada). Ninguém do time tinha experiência
   real com essa combinação e o prazo do MVP não comportava a curva de aprendizado
   (ata de kickoff, seção 2). Rafael registrou que pode fazer sentido rever no futuro se houver
   app ou front mais rico - o que, de fato, motivou depois a API para o app (ver
   [ADR-006](ADR-006-api-rest-versionada-na-url.md)), sem abandonar o painel em Blade.

## Decisão

Construir o Horalis como um monólito Laravel com as telas do painel renderizadas no servidor em
Blade. Sem front-end separado nem build de JavaScript. O commit `92b00f0` removeu o esqueleto de
front-end do projeto logo no início ("vamos de blade puro"), e as rotas do painel seguem servindo
views Blade até hoje (`routes/web.php`, `resources/views/`).

## Consequências

**Positivas**
- Entrega rápida dentro do prazo de três meses, com um único projeto para desenvolver, versionar
  e implantar.
- Sem duas bases de código para manter (API + front) durante o MVP.

**Negativas**
- Interface limitada ao que a renderização no servidor oferece; nada de interatividade rica no
  painel sem recorrer a JavaScript avulso.
- A decisão amarrou o painel ao ciclo de request/response do Laravel; o app do paciente, anos
  depois, precisou de uma camada de API própria no mesmo monólito
  ([ADR-006](ADR-006-api-rest-versionada-na-url.md)).
