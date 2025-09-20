# Matriz de Rastreabilidade - Preço Justo

## Visão Geral

A matriz de rastreabilidade é uma ferramenta fundamental para garantir que todos os requisitos do sistema Preço Justo estejam devidamente mapeados e relacionados com os objetivos de negócio, processos organizacionais e casos de uso.

## Objetivos de Negócio

| ID | Objetivo | Descrição |
|----|----------|-----------|
| OBJ-001 | Transparência de Preços | Permitir que consumidores tenham acesso transparente aos preços de produtos |
| OBJ-002 | Economia Colaborativa | Criar uma comunidade colaborativa para compartilhamento de informações de preços |
| OBJ-003 | Consumo Inteligente | Facilitar decisões de compra baseadas em comparação de preços |
| OBJ-004 | Redução de Custos | Ajudar consumidores a economizar através da comparação de preços |
| OBJ-005 | Engajamento de Usuários | Manter usuários ativos e engajados com o sistema |

## Processos de Negócio

| ID | Processo | Descrição |
|----|----------|-----------|
| PROC-001 | Cadastro de Produto | Processo de cadastro de produtos com preços e localização |
| PROC-002 | Consulta de Preços | Processo de busca e consulta de preços de produtos |
| PROC-003 | Gestão de Favoritos | Processo de marcação e acompanhamento de produtos favoritos |
| PROC-004 | Interação Social | Processo de interações entre usuários (likes, comentários) |

## Requisitos Funcionais

| ID | Requisito | Prioridade |
|----|-----------|------------|
| RF-001 | Gerenciamento de Usuários | ALTA |
| RF-002 | Cadastro de Produtos | ALTA |
| RF-003 | Consulta de Preços | ALTA |
| RF-004 | Gestão de Favoritos | ALTA |
| RF-005 | Interações Sociais | MÉDIA |
| RF-006 | Relatórios e Estatísticas | BAIXA |

## Requisitos Não Funcionais

| ID | Requisito | Prioridade |
|----|-----------|------------|
| RNF-001 | Performance | ALTA |
| RNF-002 | Usabilidade | ALTA |
| RNF-003 | Confiabilidade | ALTA |
| RNF-004 | Segurança | ALTA |
| RNF-005 | Compatibilidade | MÉDIA |
| RNF-006 | Manutenibilidade | BAIXA |

## Casos de Uso

| ID | Caso de Uso | Descrição |
|----|-------------|-----------|
| CU-001 | Cadastrar Usuário | Usuário se cadastra no sistema |
| CU-002 | Fazer Login | Usuário autentica no sistema |
| CU-003 | Cadastrar Produto | Usuário cadastra produto com preço |
| CU-004 | Consultar Preços | Usuário busca preços de produtos |
| CU-005 | Gerenciar Favoritos | Usuário marca/desmarca produtos favoritos |
| CU-006 | Interagir Socialmente | Usuário interage com postagens |

## Matriz de Rastreabilidade Completa

### Objetivos de Negócio vs Requisitos Funcionais

| Objetivo | RF-001 | RF-002 | RF-003 | RF-004 | RF-005 | RF-006 |
|----------|--------|--------|--------|--------|--------|--------|
| OBJ-001 | | | ✓ | | | |
| OBJ-002 | ✓ | ✓ | ✓ | | ✓ | |
| OBJ-003 | | | ✓ | ✓ | | |
| OBJ-004 | | | ✓ | ✓ | | |
| OBJ-005 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### Objetivos de Negócio vs Requisitos Não Funcionais

| Objetivo | RNF-001 | RNF-002 | RNF-003 | RNF-004 | RNF-005 | RNF-006 |
|----------|---------|---------|---------|---------|---------|---------|
| OBJ-001 | ✓ | ✓ | ✓ | | | |
| OBJ-002 | ✓ | ✓ | ✓ | ✓ | ✓ | |
| OBJ-003 | ✓ | ✓ | ✓ | | ✓ | |
| OBJ-004 | ✓ | ✓ | ✓ | | ✓ | |
| OBJ-005 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### Processos vs Requisitos Funcionais

| Processo | RF-001 | RF-002 | RF-003 | RF-004 | RF-005 | RF-006 |
|----------|--------|--------|--------|--------|--------|--------|
| PROC-001 | ✓ | ✓ | | | | |
| PROC-002 | ✓ | | ✓ | | | |
| PROC-003 | ✓ | | | ✓ | | |
| PROC-004 | ✓ | | | | ✓ | |

### Processos vs Requisitos Não Funcionais

| Processo | RNF-001 | RNF-002 | RNF-003 | RNF-004 | RNF-005 | RNF-006 |
|----------|---------|---------|---------|---------|---------|---------|
| PROC-001 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| PROC-002 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| PROC-003 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| PROC-004 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### Casos de Uso vs Requisitos Funcionais

| Caso de Uso | RF-001 | RF-002 | RF-003 | RF-004 | RF-005 | RF-006 |
|-------------|--------|--------|--------|--------|--------|--------|
| CU-001 | ✓ | | | | | |
| CU-002 | ✓ | | | | | |
| CU-003 | ✓ | ✓ | | | | |
| CU-004 | ✓ | | ✓ | | | |
| CU-005 | ✓ | | | ✓ | | |
| CU-006 | ✓ | | | | ✓ | |

### Casos de Uso vs Requisitos Não Funcionais

| Caso de Uso | RNF-001 | RNF-002 | RNF-003 | RNF-004 | RNF-005 | RNF-006 |
|-------------|---------|---------|---------|---------|---------|---------|
| CU-001 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| CU-002 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| CU-003 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| CU-004 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| CU-005 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| CU-006 | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## Análise de Rastreabilidade

### Cobertura de Requisitos

#### Requisitos Funcionais
- **RF-001**: Coberto por 5 objetivos de negócio, 4 processos e 6 casos de uso
- **RF-002**: Coberto por 3 objetivos de negócio, 1 processo e 1 caso de uso
- **RF-003**: Coberto por 4 objetivos de negócio, 1 processo e 1 caso de uso
- **RF-004**: Coberto por 3 objetivos de negócio, 1 processo e 1 caso de uso
- **RF-005**: Coberto por 2 objetivos de negócio, 1 processo e 1 caso de uso
- **RF-006**: Coberto por 1 objetivo de negócio, 0 processos e 0 casos de uso

#### Requisitos Não Funcionais
- **RNF-001**: Coberto por 5 objetivos de negócio, 4 processos e 6 casos de uso
- **RNF-002**: Coberto por 5 objetivos de negócio, 4 processos e 6 casos de uso
- **RNF-003**: Coberto por 5 objetivos de negócio, 4 processos e 6 casos de uso
- **RNF-004**: Coberto por 2 objetivos de negócio, 4 processos e 6 casos de uso
- **RNF-005**: Coberto por 4 objetivos de negócio, 4 processos e 6 casos de uso
- **RNF-006**: Coberto por 1 objetivo de negócio, 4 processos e 6 casos de uso

### Lacunas Identificadas

#### Requisitos Não Rastreados
- **RF-006**: Não possui casos de uso específicos
- **RNF-006**: Baixa cobertura por objetivos de negócio

#### Objetivos Não Cobertos
- Todos os objetivos de negócio possuem requisitos funcionais e não funcionais relacionados

#### Processos Não Cobertos
- Todos os processos possuem requisitos funcionais e não funcionais relacionados

### Dependências entre Requisitos

#### Dependências Funcionais
- **RF-002** depende de **RF-001**: Cadastro de produtos requer usuário autenticado
- **RF-003** depende de **RF-002**: Consulta de preços requer produtos cadastrados
- **RF-004** depende de **RF-003**: Favoritos requer consulta de produtos
- **RF-005** depende de **RF-002**: Interações sociais requerem produtos cadastrados

#### Dependências Não Funcionais
- **RNF-001** depende de **RNF-003**: Performance requer confiabilidade
- **RNF-002** depende de **RNF-005**: Usabilidade requer compatibilidade
- **RNF-004** depende de **RNF-003**: Segurança requer confiabilidade

## Impacto de Mudanças

### Análise de Impacto

#### Mudança em RF-001 (Gerenciamento de Usuários)
- **Impacto Alto**: RF-002, RF-003, RF-004, RF-005
- **Impacto Médio**: RNF-004
- **Impacto Baixo**: RNF-001, RNF-002

#### Mudança em RF-002 (Cadastro de Produtos)
- **Impacto Alto**: RF-003, RF-005
- **Impacto Médio**: RF-004
- **Impacto Baixo**: RNF-001, RNF-002

#### Mudança em RF-003 (Consulta de Preços)
- **Impacto Alto**: RF-004
- **Impacto Médio**: RNF-001
- **Impacto Baixo**: RNF-002

### Rastreabilidade Reversa

#### Para RF-001
- **Origem**: OBJ-002, OBJ-005, PROC-001, PROC-002, PROC-003, PROC-004
- **Justificativa**: Gerenciamento de usuários é fundamental para todos os processos

#### Para RF-002
- **Origem**: OBJ-002, OBJ-005, PROC-001
- **Justificativa**: Cadastro de produtos é essencial para o objetivo colaborativo

#### Para RF-003
- **Origem**: OBJ-001, OBJ-003, OBJ-004, PROC-002
- **Justificativa**: Consulta de preços é o objetivo principal do sistema

## Validação da Rastreabilidade

### Critérios de Validação
1. **Completude**: Todos os requisitos devem ter pelo menos uma origem
2. **Consistência**: Requisitos não devem conflitar entre si
3. **Necessidade**: Todos os requisitos devem ser necessários para os objetivos
4. **Suficiência**: Conjunto de requisitos deve ser suficiente para os objetivos

### Status da Validação
- ✅ **Completude**: 100% dos requisitos possuem origem
- ✅ **Consistência**: Nenhum conflito identificado
- ✅ **Necessidade**: Todos os requisitos são necessários
- ✅ **Suficiência**: Conjunto de requisitos é suficiente

## Conclusão

A matriz de rastreabilidade demonstra que o sistema Preço Justo possui uma cobertura completa de requisitos, com todos os objetivos de negócio, processos e casos de uso devidamente mapeados. A análise de dependências e impacto de mudanças fornece uma base sólida para o gerenciamento de requisitos durante o desenvolvimento e manutenção do sistema.
