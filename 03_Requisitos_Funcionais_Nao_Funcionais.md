# Requisitos Funcionais e Não Funcionais - Preço Justo

## Visão Geral

Este documento apresenta os requisitos funcionais e não funcionais do sistema Preço Justo, elaborados a partir da análise dos processos de negócio e seguindo as melhores práticas de engenharia de requisitos.

## Requisitos Funcionais

### RF-001: Gerenciamento de Usuários
| ID | Descrição | Prioridade |
|----|-----------|------------|
| RF-001.1 | Permitir cadastro de novos usuários | ALTA |
| RF-001.2 | Permitir login de usuários existentes | ALTA |
| RF-001.3 | Permitir recuperação de senha | MÉDIA |
| RF-001.4 | Permitir edição de perfil do usuário | MÉDIA |
| RF-001.5 | Permitir exclusão de conta | BAIXA |

### RF-002: Cadastro de Produtos
| ID | Descrição | Prioridade |
|----|-----------|------------|
| RF-002.1 | Permitir cadastro de produtos com nome, preço, local e data | ALTA |
| RF-002.2 | Permitir upload de foto do produto | ALTA |
| RF-002.3 | Permitir edição de produtos cadastrados pelo usuário | MÉDIA |
| RF-002.4 | Permitir exclusão de produtos cadastrados pelo usuário | MÉDIA |
| RF-002.5 | Permitir validação automática de dados inseridos | ALTA |

### RF-003: Consulta de Preços
| ID | Descrição | Prioridade |
|----|-----------|------------|
| RF-003.1 | Permitir busca de produtos por nome | ALTA |
| RF-003.2 | Exibir resultados com foto, local, preço e data | ALTA |
| RF-003.3 | Permitir filtros por localização | ALTA |
| RF-003.4 | Permitir filtros por data | MÉDIA |
| RF-003.5 | Permitir ordenação por preço | MÉDIA |
| RF-003.6 | Permitir ordenação por distância | BAIXA |

### RF-004: Gestão de Favoritos
| ID | Descrição | Prioridade |
|----|-----------|------------|
| RF-004.1 | Permitir adicionar produtos aos favoritos | ALTA |
| RF-004.2 | Permitir remover produtos dos favoritos | ALTA |
| RF-004.3 | Exibir lista de produtos favoritos | ALTA |
| RF-004.4 | Permitir notificações de mudanças de preço | MÉDIA |

### RF-005: Interações Sociais
| ID | Descrição | Prioridade |
|----|-----------|------------|
| RF-005.1 | Permitir likes em postagens | MÉDIA |
| RF-005.2 | Permitir deslikes em postagens | MÉDIA |
| RF-005.3 | Permitir comentários em postagens | MÉDIA |
| RF-005.4 | Exibir contadores de interações | MÉDIA |

### RF-006: Relatórios e Estatísticas
| ID | Descrição | Prioridade |
|----|-----------|------------|
| RF-006.1 | Exibir estatísticas de uso do usuário | BAIXA |
| RF-006.2 | Exibir relatórios de produtos mais consultados | BAIXA |
| RF-006.3 | Exibir relatórios de estabelecimentos mais utilizados | BAIXA |

## Requisitos Não Funcionais

### RNF-001: Performance
| ID | Descrição | Prioridade | Critério |
|----|-----------|------------|----------|
| RNF-001.1 | Tempo de resposta para consultas | ALTA | < 2 segundos |
| RNF-001.2 | Tempo de resposta para cadastros | ALTA | < 5 segundos |
| RNF-001.3 | Capacidade de usuários simultâneos | ALTA | 1000 usuários |
| RNF-001.4 | Tempo de carregamento de imagens | MÉDIA | < 3 segundos |

### RNF-002: Usabilidade
| ID | Descrição | Prioridade | Critério |
|----|-----------|------------|----------|
| RNF-002.1 | Interface intuitiva e responsiva | ALTA | Testes de usabilidade |
| RNF-002.2 | Compatibilidade com dispositivos móveis | ALTA | Android e iOS |
| RNF-002.3 | Acessibilidade | MÉDIA | WCAG 2.1 AA |
| RNF-002.4 | Tempo de aprendizado | MÉDIA | < 10 minutos |

### RNF-003: Confiabilidade
| ID | Descrição | Prioridade | Critério |
|----|-----------|------------|----------|
| RNF-003.1 | Disponibilidade do sistema | ALTA | 99.5% |
| RNF-003.2 | Recuperação de falhas | ALTA | < 1 hora |
| RNF-003.3 | Backup automático | ALTA | Diário |
| RNF-003.4 | Integridade dos dados | ALTA | 100% |

### RNF-004: Segurança
| ID | Descrição | Prioridade | Critério |
|----|-----------|------------|----------|
| RNF-004.1 | Autenticação segura | ALTA | Criptografia SSL |
| RNF-004.2 | Proteção de dados pessoais | ALTA | LGPD |
| RNF-004.3 | Controle de acesso | ALTA | Baseado em roles |
| RNF-004.4 | Auditoria de ações | MÉDIA | Log completo |

### RNF-005: Compatibilidade
| ID | Descrição | Prioridade | Critério |
|----|-----------|------------|----------|
| RNF-005.1 | Compatibilidade com navegadores | MÉDIA | Chrome, Firefox, Safari |
| RNF-005.2 | Compatibilidade com sistemas operacionais | ALTA | Android 8+, iOS 12+ |
| RNF-005.3 | Responsividade | ALTA | Tablets e smartphones |
| RNF-005.4 | Integração com APIs externas | MÉDIA | RESTful APIs |

### RNF-006: Manutenibilidade
| ID | Descrição | Prioridade | Critério |
|----|-----------|------------|----------|
| RNF-006.1 | Código bem documentado | BAIXA | Padrões de documentação |
| RNF-006.2 | Arquitetura modular | MÉDIA | Separação de responsabilidades |
| RNF-006.3 | Testes automatizados | MÉDIA | Cobertura > 80% |
| RNF-006.4 | Versionamento | ALTA | Git com branches |

## Matriz de Rastreabilidade

### Relacionamento com Processos de Negócio

| Requisito | Processo Relacionado | Justificativa |
|-----------|---------------------|---------------|
| RF-002.1 | Cadastro de Produto | Necessário para permitir entrada de dados |
| RF-003.1 | Consulta de Preços | Essencial para funcionalidade principal |
| RF-004.1 | Gestão de Favoritos | Melhora experiência do usuário |
| RF-005.1 | Interação Social | Aumenta engajamento |
| RNF-001.1 | Consulta de Preços | Garante performance adequada |
| RNF-003.1 | Todos os processos | Garante disponibilidade do sistema |

### Relacionamento com Objetivos de Negócio

| Requisito | Objetivo de Negócio | Impacto |
|-----------|-------------------|---------|
| RF-003.1 | Facilitar comparação de preços | Alto |
| RF-002.1 | Incentivar colaboração | Alto |
| RF-004.1 | Melhorar experiência do usuário | Médio |
| RNF-002.1 | Aumentar adoção | Alto |
| RNF-003.1 | Garantir confiabilidade | Alto |

## Priorização de Requisitos

### Método MoSCoW

#### Must Have (Obrigatórios)
- RF-001.1, RF-001.2: Gerenciamento básico de usuários
- RF-002.1, RF-002.2: Cadastro de produtos
- RF-003.1, RF-003.2: Consulta de preços
- RNF-001.1, RNF-001.2: Performance básica
- RNF-002.1, RNF-002.2: Usabilidade básica

#### Should Have (Importantes)
- RF-001.3, RF-001.4: Gestão de perfil
- RF-002.3, RF-002.4: Edição de produtos
- RF-003.3, RF-003.4: Filtros de busca
- RF-004.1, RF-004.2, RF-004.3: Favoritos
- RNF-003.1, RNF-003.2: Confiabilidade

#### Could Have (Desejáveis)
- RF-005.1, RF-005.2, RF-005.3: Interações sociais
- RF-006.1, RF-006.2, RF-006.3: Relatórios
- RNF-002.3, RNF-002.4: Acessibilidade
- RNF-004.3, RNF-004.4: Segurança avançada

#### Won't Have (Não implementados)
- RF-003.6: Ordenação por distância
- RF-001.5: Exclusão de conta
- RNF-006.1, RNF-006.2: Documentação avançada

## Validação dos Requisitos

### Critérios de Aceitação

#### RF-002.1: Cadastro de Produtos
- **Critério 1**: Usuário deve conseguir cadastrar produto em menos de 5 minutos
- **Critério 2**: Sistema deve validar todos os campos obrigatórios
- **Critério 3**: Dados devem ser salvos corretamente no banco
- **Critério 4**: Usuário deve receber confirmação de cadastro

#### RF-003.1: Consulta de Preços
- **Critério 1**: Busca deve retornar resultados em menos de 2 segundos
- **Critério 2**: Resultados devem incluir foto, preço, local e data
- **Critério 3**: Sistema deve lidar com buscas sem resultados
- **Critério 4**: Interface deve ser intuitiva e responsiva

### Testes de Validação

#### Testes Funcionais
- **Teste 1**: Cadastro de produto com dados válidos
- **Teste 2**: Cadastro de produto com dados inválidos
- **Teste 3**: Busca de produto existente
- **Teste 4**: Busca de produto inexistente
- **Teste 5**: Aplicação de filtros de busca

#### Testes Não Funcionais
- **Teste 1**: Tempo de resposta sob carga normal
- **Teste 2**: Tempo de resposta sob carga alta
- **Teste 3**: Compatibilidade com diferentes dispositivos
- **Teste 4**: Segurança de dados
- **Teste 5**: Usabilidade da interface

## Conclusão

Os requisitos apresentados cobrem todas as funcionalidades essenciais do sistema Preço Justo, priorizando as características que mais impactam na experiência do usuário e nos objetivos de negócio. A implementação seguirá uma abordagem incremental, começando pelos requisitos de maior prioridade e valor.
