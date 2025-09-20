# Wireframes Interativos - Preço Justo

## Visão Geral

Este documento apresenta os wireframes interativos para a aplicação móvel Preço Justo, seguindo as melhores práticas de design de interface e experiência do usuário.

## Princípios de Design

### Design System
- **Paleta de Cores**: Azul primário (#2196F3), cinza neutro (#757575), verde sucesso (#4CAF50)
- **Tipografia**: Roboto (Android) / San Francisco (iOS)
- **Espaçamento**: Sistema de grid baseado em 8px
- **Componentes**: Material Design (Android) / Human Interface Guidelines (iOS)

### Padrões de Navegação
- **Bottom Tab Navigation**: Para navegação principal
- **Stack Navigation**: Para fluxos lineares
- **Modal**: Para ações secundárias
- **Drawer**: Para menu de configurações

## Wireframes das Telas

### 1. Tela de Login

```
┌─────────────────────────────────────┐
│  [Logo Preço Justo]                 │
│                                     │
│  Faça login para continuar          │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ Email                           │ │
│  │ [________________]              │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ Senha                           │ │
│  │ [________________] [👁]         │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │           ENTRAR                │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │         CRIAR CONTA             │ │
│  └─────────────────────────────────┘ │
│                                     │
│  Esqueceu sua senha?                │
└─────────────────────────────────────┘
```

**Elementos Interativos:**
- Campo de email com validação em tempo real
- Campo de senha com toggle de visibilidade
- Botão "Entrar" com loading state
- Link "Esqueceu sua senha?" com navegação

### 2. Tela de Cadastro

```
┌─────────────────────────────────────┐
│  ← Voltar                           │
│                                     │
│  Criar Conta                        │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ Nome Completo                   │ │
│  │ [________________]              │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ Email                           │ │
│  │ [________________]              │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ Senha                           │ │
│  │ [________________] [👁]         │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ Confirmar Senha                 │ │
│  │ [________________] [👁]         │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │           CRIAR CONTA           │ │
│  └─────────────────────────────────┘ │
│                                     │
│  Ao criar conta, você concorda com  │
│  nossos Termos de Uso               │
└─────────────────────────────────────┘
```

**Elementos Interativos:**
- Validação de senha em tempo real
- Confirmação de senha com verificação
- Checkbox de aceite dos termos
- Botão "Criar Conta" com validação

### 3. Tela Principal (Home)

```
┌─────────────────────────────────────┐
│  Preço Justo              [+]       │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ 🔍 Buscar produtos...           │ │
│  └─────────────────────────────────┘ │
│                                     │
│  Categorias                         │
│  [Alimentos] [Bebidas] [Limpeza]    │
│  [Higiene]  [Outros]               │
│                                     │
│  Produtos Recentes                  │
│  ┌─────────────────────────────────┐ │
│  │ [📷] Arroz 5kg          [❤️]   │ │
│  │      R$ 18,90                  │ │
│  │      Supermercado ABC           │ │
│  │      20/09/2025                │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ [📷] Feijão 1kg         [❤️]   │ │
│  │      R$ 8,50                   │ │
│  │      Mercado XYZ               │ │
│  │      19/09/2025                │ │
│  └─────────────────────────────────┘ │
│                                     │
│  [🏠] [🔍] [❤️] [👤]                │
└─────────────────────────────────────┘
```

**Elementos Interativos:**
- Barra de busca com sugestões
- Categorias com scroll horizontal
- Cards de produtos com tap para detalhes
- Botão de favorito com animação
- Bottom tab navigation

### 4. Tela de Busca

```
┌─────────────────────────────────────┐
│  ← Voltar                           │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ 🔍 Arroz                       │ │
│  └─────────────────────────────────┘ │
│                                     │
│  Filtros                            │
│  [Localização] [Preço] [Data]       │
│                                     │
│  15 resultados encontrados          │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ [📷] Arroz 5kg          [❤️]   │ │
│  │      R$ 18,90                  │ │
│  │      Supermercado ABC           │ │
│  │      📍 2.5 km                 │ │
│  │      20/09/2025                │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ [📷] Arroz 1kg          [❤️]   │ │
│  │      R$ 4,50                   │ │
│  │      Mercado XYZ               │ │
│  │      📍 1.2 km                 │ │
│  │      19/09/2025                │ │
│  └─────────────────────────────────┘ │
│                                     │
│  [🏠] [🔍] [❤️] [👤]                │
└─────────────────────────────────────┘
```

**Elementos Interativos:**
- Campo de busca com histórico
- Filtros com modal de opções
- Ordenação por preço/distância
- Cards com informações de localização
- Pull-to-refresh

### 5. Tela de Cadastro de Produto

```
┌─────────────────────────────────────┐
│  ← Voltar                           │
│                                     │
│  Cadastrar Produto                  │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ [📷] Adicionar Foto             │ │
│  │                                 │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ Nome do Produto                 │ │
│  │ [________________]              │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ Preço                           │ │
│  │ R$ [________]                   │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ Localização                     │ │
│  │ [________________] [📍]         │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ Data                            │ │
│  │ [20/09/2025] [📅]               │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │           CADASTRAR             │ │
│  └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

**Elementos Interativos:**
- Câmera/galeria para foto
- Validação de preço em tempo real
- GPS para localização automática
- Date picker para data
- Validação de formulário

### 6. Tela de Detalhes do Produto

```
┌─────────────────────────────────────┐
│  ← Voltar                    [⋯]    │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │                                 │ │
│  │        [📷 Imagem]              │ │
│  │                                 │ │
│  └─────────────────────────────────┘ │
│                                     │
│  Arroz 5kg                          │
│  R$ 18,90                           │
│                                     │
│  📍 Supermercado ABC                │
│  📅 20/09/2025                      │
│                                     │
│  Interações                         │
│  [❤️] [👎] [💬] [📤]                │
│                                     │
│  Comentários (3)                    │
│  ┌─────────────────────────────────┐ │
│  │ João S.                         │ │
│  │ Preço bom! Recomendo.           │ │
│  │ 2h atrás                        │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ Maria L.                        │ │
│  │ Produto de qualidade.           │ │
│  │ 5h atrás                        │ │
│  └─────────────────────────────────┘ │
│                                     │
│  [🏠] [🔍] [❤️] [👤]                │
└─────────────────────────────────────┘
```

**Elementos Interativos:**
- Galeria de imagens com swipe
- Botões de interação com animação
- Lista de comentários com scroll
- Menu de opções (compartilhar, denunciar)
- Input para adicionar comentário

### 7. Tela de Favoritos

```
┌─────────────────────────────────────┐
│  Favoritos                          │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ [📷] Arroz 5kg          [❤️]   │ │
│  │      R$ 18,90                  │ │
│  │      Supermercado ABC           │ │
│  │      20/09/2025                │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ [📷] Feijão 1kg         [❤️]   │ │
│  │      R$ 8,50                   │ │
│  │      Mercado XYZ               │ │
│  │      19/09/2025                │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ [📷] Açúcar 1kg         [❤️]   │ │
│  │      R$ 3,20                   │ │
│  │      Padaria Central           │ │
│  │      18/09/2025                │ │
│  └─────────────────────────────────┘ │
│                                     │
│  [🏠] [🔍] [❤️] [👤]                │
└─────────────────────────────────────┘
```

**Elementos Interativos:**
- Lista de favoritos com swipe para remover
- Botão de favorito com animação
- Pull-to-refresh
- Empty state quando não há favoritos

### 8. Tela de Perfil

```
┌─────────────────────────────────────┐
│  ← Voltar                           │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ [👤]                            │ │
│  │ João Silva                      │ │
│  │ joao@email.com                  │ │
│  └─────────────────────────────────┘ │
│                                     │
│  Estatísticas                       │
│  ┌─────────────────────────────────┐ │
│  │ Produtos Cadastrados            │ │
│  │ 15                             │ │
│  └─────────────────────────────────┘ │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │ Produtos Favoritados            │ │
│  │ 8                              │ │
│  └─────────────────────────────────┘ │
│                                     │
│  Configurações                      │
│  [⚙️] Configurações                │
│  [🔔] Notificações                 │
│  [❓] Ajuda                        │
│  [📄] Termos de Uso                │
│  [🔒] Privacidade                  │
│                                     │
│  ┌─────────────────────────────────┐ │
│  │           SAIR                  │ │
│  └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

**Elementos Interativos:**
- Avatar editável
- Estatísticas com gráficos
- Menu de configurações
- Botão de logout com confirmação

## Fluxo de Navegação

### Fluxo Principal

```
Login → Home → Busca → Detalhes
  ↓      ↓      ↓        ↓
Cadastro Favoritos Perfil Configurações
```

### Fluxo de Cadastro de Produto

```
Home → Cadastrar Produto → Confirmação → Home
  ↓           ↓              ↓           ↓
  └─── Câmera/Galeria ────────┘
```

### Fluxo de Busca

```
Home → Busca → Filtros → Resultados → Detalhes
  ↓      ↓       ↓         ↓          ↓
  └─── Histórico ──────────┘
```

## Estados da Interface

### Estados de Loading

```
┌─────────────────────────────────────┐
│  [⏳] Carregando produtos...        │
└─────────────────────────────────────┘
```

### Estados de Erro

```
┌─────────────────────────────────────┐
│  [❌] Erro ao carregar              │
│                                     │
│  Tente novamente                    │
│  ┌─────────────────────────────────┐ │
│  │           TENTAR                │ │
│  └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

### Estados Vazios

```
┌─────────────────────────────────────┐
│  [📭] Nenhum produto encontrado     │
│                                     │
│  Que tal cadastrar o primeiro?      │
│  ┌─────────────────────────────────┐ │
│  │         CADASTRAR               │ │
│  └─────────────────────────────────┘ │
└─────────────────────────────────────┘
```

## Animações e Transições

### Transições de Tela
- **Push**: Slide da direita para esquerda
- **Modal**: Slide de baixo para cima
- **Pop**: Slide da esquerda para direita

### Animações de Componentes
- **Botões**: Scale animation no tap
- **Cards**: Fade in com delay escalonado
- **Loading**: Rotating animation
- **Favoritos**: Heart animation com scale

### Microinterações
- **Pull-to-refresh**: Elastic animation
- **Swipe**: Momentum-based animation
- **Tap feedback**: Haptic feedback
- **Loading states**: Skeleton screens

## Responsividade

### Breakpoints
- **Mobile**: 320px - 768px
- **Tablet**: 768px - 1024px

### Adaptações
- **Layout**: Grid responsivo
- **Tipografia**: Escala fluida
- **Componentes**: Tamanhos adaptativos
- **Navegação**: Tab navigation em mobile, drawer em tablet

## Acessibilidade

### Recursos de Acessibilidade
- **Screen readers**: Labels descritivos
- **Navegação**: Tab order lógico
- **Contraste**: WCAG 2.1 AA
- **Tamanho de toque**: Mínimo 44px
- **Haptic feedback**: Para ações importantes

### Implementação
```javascript
// Exemplo de implementação de acessibilidade
<TouchableOpacity
  accessible={true}
  accessibilityLabel="Adicionar produto aos favoritos"
  accessibilityRole="button"
  accessibilityHint="Toque para adicionar ou remover dos favoritos"
  onPress={toggleFavorite}>
  <Icon name="favorite" size={24} color={isFavorite ? 'red' : 'gray'} />
</TouchableOpacity>
```

## Conclusão

Estes wireframes fornecem uma base sólida para o desenvolvimento da interface da aplicação Preço Justo, priorizando a usabilidade, acessibilidade e experiência do usuário. A implementação seguirá os padrões de design estabelecidos e as melhores práticas de desenvolvimento mobile.
