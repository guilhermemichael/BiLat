<p align="center"><img src="assets/banner.svg" alt="BiLat — Plataforma Web SaaS Bilateral de Impacto Social e Conexão Pro Bono" width="100%"></p>

<p align="center">
  <img alt="Estágio: conceito" src="https://img.shields.io/badge/Est%C3%A1gio-Projeto%20conceitual-5D1E33?style=flat-square">
  <img alt="Engenharia de Software | UMC" src="https://img.shields.io/badge/Engenharia%20de%20Software-UMC-567F9C?style=flat-square">
  <img alt="ODS 9 e 17" src="https://img.shields.io/badge/Agenda%202030-ODS%209%20%26%2017-5A4F68?style=flat-square">
</p>

<p align="center">
  <a href="#a-proposta">A proposta</a> ·
  <a href="#experiência-do-produto">Experiência</a> ·
  <a href="docs/engenharia.md">Engenharia</a> ·
  <a href="docs/arquitetura.md">Arquitetura</a> ·
  <a href="docs/identidade.md">Identidade</a> ·
  <a href="#equipe">Equipe</a>
</p>

> Toda transformação começa com um encontro.

## Filme conceitual

[![Quatro momentos do motion BiLat](assets/motion-prancha.jpg)](assets/bilat-motion.mp4)

[**Assistir ao motion de 40 segundos**](assets/bilat-motion.mp4) · [Conceito criativo e identidade](docs/identidade.md)

## A proposta

O **BiLat — Plataforma Web SaaS Bilateral de Impacto Social e Conexão Pro Bono** é um projeto acadêmico conceitual de Engenharia de Software da Universidade de Mogi das Cruzes (UMC), elaborado em 2026. A proposta é aproximar organizações sociais que precisam de competências especializadas de estudantes e profissionais que desejam aplicá-las em ações de voluntariado.

Em vez de depender de atividades sem prazo definido, o projeto organiza a colaboração em **missões de 4 a 40 horas**, com escopo, entregáveis e prazo. Cada missão pode ser recomendada conforme o perfil do voluntário, acompanhada em um fluxo de execução e, após a validação prevista, reconhecida por um certificado verificável.

| Instituições | Voluntários |
| --- | --- |
| Publicam demandas e definem entregáveis. | Encontram missões compatíveis com suas competências. |
| Gerenciam candidaturas, evidências e entregas. | Acompanham prazos, executam e enviam evidências. |
| Validam o trabalho e avaliam a colaboração. | Constroem histórico, reputação e comprovação de horas. |

### Impacto e propósito

A iniciativa se alinha ao **ODS 9 — Indústria, Inovação e Infraestrutura**, ao propor infraestrutura digital para o terceiro setor, e ao **ODS 17 — Parcerias e Meios de Implementação**, ao conectar profissionais, estudantes, instituições e coordenações de extensão.

## Como o BiLat foi concebido

```mermaid
flowchart TD
    A["Instituição publica missão"] --> M["Motor de compatibilidade"]
    B["Voluntário cadastra competências"] --> M
    M --> C["Recomendação e candidatura"]
    C --> D["Aceite e termo de adesão"]
    D --> E["Execução e evidências"]
    E --> F{"Instituição valida?"}
    F -- Não --> E
    F -- Sim --> G["Avaliação bilateral"]
    G --> H["Certificado de impacto e histórico"]
    H --> I["Consulta pública de autenticidade"]
```

O motor de match proposto considera competências, disponibilidade, local ou modalidade, causas ligadas aos ODS e carga horária. O desenho prevê um limite mínimo de compatibilidade de 50% para recomendações, certificação com hash e QR Code e reputação por Impact XP.

## Experiência do produto

Os quatro protótipos navegáveis estão disponíveis neste repositório como páginas HTML independentes. Para experimentar, baixe o HTML correspondente e abra-o em um navegador. O login é demonstrativo e dispensa credenciais reais.

| Perfil | Tema claro | Tema escuro |
| --- | --- | --- |
| **Voluntário** | [HTML](prototipos/voluntario-claro.html) | [HTML](prototipos/voluntario-escuro.html) |
| **Instituição** | [HTML](prototipos/instituicao-claro.html) | [HTML](prototipos/instituicao-escuro.html) |

<table>
<tr><td align="center"><strong>Home · Voluntário</strong><br><img src="assets/voluntario-claro.jpg" alt="Home voluntário em tema claro" width="100%"></td><td align="center"><strong>Home · Instituição</strong><br><img src="assets/instituicao-claro.jpg" alt="Home instituição em tema claro" width="100%"></td></tr>
<tr><td align="center"><strong>Voluntário · Dark mode</strong><br><img src="assets/voluntario-escuro.jpg" alt="Home voluntário em tema escuro" width="100%"></td><td align="center"><strong>Instituição · Dark mode</strong><br><img src="assets/instituicao-escuro.jpg" alt="Home instituição em tema escuro" width="100%"></td></tr>
</table>

Explore o [catálogo visual de interfaces](docs/experiencia.md), o [sitemap](assets/sitemap.svg) e o [wireframe de média fidelidade](docs/experiencia.md#wireframe).

## Engenharia de Software

O projeto reuniu briefing, matriz CSD, requisitos funcionais e não funcionais, regras de negócio, gestão ágil, modelagem UML, rastreabilidade, sitemap, wireframes e protótipos.

| Documento | Conteúdo |
| --- | --- |
| [Visão de produto](docs/produto.md) | Problema, públicos, objetivos, jornada e diferenciais |
| [Especificação e qualidade](docs/engenharia.md) | Requisitos, critérios de aceite, regras e rastreabilidade |
| [Arquitetura e modelagem](docs/arquitetura.md) | Componentes, dados, diagramas e stack proposta |
| [Experiência e prototipação](docs/experiencia.md) | Interfaces, temas, sitemap, wireframe e validação |
| [Gestão e evolução](docs/gestao.md) | Organização do trabalho e roadmap de implementação |
| [Identidade e motion](docs/identidade.md) | Marca, narrativa audiovisual e conceito |

A arquitetura prevista contempla HTML5, CSS, JavaScript, Python/Django e banco relacional SQLite na fase inicial. O modelo incremental orienta a futura implementação.

**Estágio atual:** especificação acadêmica e protótipos HTML interativos. Os fluxos, números, autenticação, certificados e indicadores nas interfaces são demonstrativos. Backend, persistência, algoritmo de match, APIs, pagamentos e verificação criptográfica integram a proposta de evolução.

## Equipe

| Integrante | Responsabilidade acadêmica |
| --- | --- |
| [Guilherme Michael da Silva Araújo](https://github.com/guilhermemichael) | Product Owner e Analista de Sistemas |
| Eduarda Hirayama Cardoso Costa | Gestora de Arquitetura, Tester (QA) e Programadora |
| Vitória Torres Barcellos | Scrum Master e Programadora |

Engenharia de Software · Universidade de Mogi das Cruzes (UMC) · Grupo 01 · 2º ES-F  
Orientação: Prof.ª Alessandra da Silva Martins · 2026

---

<p align="center"><strong>BiLat</strong><br>Competências encontram propósito. Da intenção à ação.</p>
