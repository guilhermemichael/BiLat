# Arquitetura e modelagem

[← Voltar ao projeto](../README.md)

A arquitetura abaixo sintetiza a proposta acadêmica, com diagramas conceituais derivados das entidades e fluxos especificados.

## Stack proposta

| Camada | Tecnologia |
|---|---|
| Interface | HTML5, CSS, JavaScript |
| Aplicação | Python 3.12 / Django |
| Persistência inicial | SQLite |
| Padrão | MVT (Model–View–Template) |
| Implantação prevista | Linux em nuvem, HTTPS, CI/CD |

## Componentes

```mermaid
flowchart TD
    V["Interface do voluntário"] --> A["Aplicação Django"]
    I["Interface da instituição"] --> A
    E["Página de verificação pública"] --> A
    A --> M["Match e candidaturas"]
    A --> F["Missões, Kanban e evidências"]
    A --> C["Termos e certificados"]
    A --> R["Avaliações e reputação"]
    M --> D[("Banco relacional")]
    F --> D
    C --> D
    R --> D
```

## Modelo de domínio

```mermaid
erDiagram
    VOLUNTARIO ||--o{ CANDIDATURA : realiza
    INSTITUICAO ||--o{ MISSAO : publica
    MISSAO ||--o{ CANDIDATURA : recebe
    CANDIDATURA ||--o{ EVIDENCIA : possui
    CANDIDATURA ||--o{ AVALIACAO : recebe
    CANDIDATURA ||--o| CERTIFICADO : pode_gerar
    CANDIDATURA ||--o| TERMO_ADESAO : formaliza
```

Esta é uma visão simplificada das associações, destinada à apresentação do conceito. O esquema físico e as restrições transacionais serão definidos durante a implementação.

## Sequência de execução e validação

```mermaid
sequenceDiagram
    participant V as Voluntário
    participant B as BiLat
    participant I as Instituição
    I->>B: Publicar missão
    V->>B: Candidatar-se
    B->>I: Encaminhar candidatura
    I->>B: Aceitar candidatura
    V->>B: Executar e enviar evidência
    B->>I: Solicitar validação
    alt Entrega validada
        I->>B: Concluir
        V->>B: Avaliar
        I->>B: Avaliar
        B-->>V: Disponibilizar certificado previsto
    else Ajustes necessários
        I->>B: Solicitar revisão
        B-->>V: Notificar ajustes
    end
```

## Estados de trabalho

```mermaid
stateDiagram-v2
    [*] --> AFazer
    AFazer --> EmExecucao
    EmExecucao --> EmValidacao: evidência
    EmValidacao --> EmExecucao: revisão
    EmValidacao --> Concluido: instituição valida
    Concluido --> [*]
```

## Reconhecimento verificável

A solução prevê registros de integridade SHA-256 para termos e certificados, consulta externa por QR Code, controle de acesso por perfil, histórico de eventos e revisão de dados sensíveis. A segurança efetiva depende de implementação, testes e políticas operacionais.

O próximo incremento em backend deve contemplar autenticação, migrações, regras de acesso e testes automatizados, seguido pelos serviços de missão, recomendação e certificação.

## Diagramas originais do trabalho

Estas imagens foram extraídas das figuras da documentação acadêmica, preservando o conteúdo dos modelos.

| Modelo | Figura |
|---|---|
| Visão geral do sistema | [Diagrama de sistema](../assets/diagramas/sistema.jpg) |
| Estrutura de entidades | [Diagrama de classes](../assets/diagramas/classes.jpg) |
| Arquitetura de componentes | [Diagrama de componentes](../assets/diagramas/componentes.jpg) |
| Objetos em andamento | [Diagrama de objetos](../assets/diagramas/objetos-em-andamento.jpg) |
| Objetos concluídos | [Diagrama de objetos](../assets/diagramas/objetos-concluido.jpg) |
| Candidatura e execução | [Diagrama de atividades](../assets/diagramas/atividades.jpg) |
| Interação do voluntário | [Sequência](../assets/diagramas/sequencia-voluntario.jpg) |
| Interação da instituição | [Sequência](../assets/diagramas/sequencia-instituicao.jpg) |
| Frequência de interação | [Voluntário](../assets/diagramas/frequencia-voluntario.jpg) · [Instituição](../assets/diagramas/frequencia-instituicao.jpg) |
| Atores e funcionalidades | [Casos de uso](../assets/diagramas/casos-de-uso.jpg) |
| Troca de mensagens | [Comunicação](../assets/diagramas/comunicacao.jpg) |
| Desenvolvimento incremental | [Ciclo de vida](../assets/diagramas/ciclo-de-vida.jpg) |

![Diagrama de componentes](../assets/diagramas/componentes.jpg)

![Diagrama de classes](../assets/diagramas/classes.jpg)
