# Diagrama de Fluxo de Navegação - Preço Justo

## Visão Geral

Este documento apresenta o diagrama de fluxo de navegação da aplicação móvel Preço Justo, detalhando todos os caminhos possíveis de navegação entre as telas e funcionalidades.

## Arquitetura de Navegação

### Estrutura Principal

```
App
├── SplashScreen
├── AuthNavigator
│   ├── LoginScreen
│   ├── RegisterScreen
│   └── ForgotPasswordScreen
└── TabNavigator
    ├── HomeTab
    │   ├── HomeScreen
    │   ├── ProductDetailScreen
    │   └── AddProductScreen
    ├── SearchTab
    │   ├── SearchScreen
    │   ├── SearchResultsScreen
    │   └── FiltersScreen
    ├── FavoritesTab
    │   └── FavoritesScreen
    └── ProfileTab
        ├── ProfileScreen
        ├── EditProfileScreen
        ├── SettingsScreen
        └── HelpScreen
```

## Fluxo de Navegação Detalhado

### 1. Fluxo de Autenticação

```mermaid
graph TD
    A[SplashScreen] --> B{Usuário Autenticado?}
    B -->|Não| C[LoginScreen]
    B -->|Sim| D[TabNavigator]
    
    C --> E[RegisterScreen]
    C --> F[ForgotPasswordScreen]
    C --> G{Login Válido?}
    
    E --> H{Registro Válido?}
    H -->|Sim| D
    H -->|Não| E
    
    F --> I{Email Enviado?}
    I -->|Sim| C
    I -->|Não| F
    
    G -->|Sim| D
    G -->|Não| C
    
    D --> J[HomeScreen]
```

### 2. Fluxo Principal (Tab Navigator)

```mermaid
graph TD
    A[TabNavigator] --> B[HomeTab]
    A --> C[SearchTab]
    A --> D[FavoritesTab]
    A --> E[ProfileTab]
    
    B --> F[HomeScreen]
    C --> G[SearchScreen]
    D --> H[FavoritesScreen]
    E --> I[ProfileScreen]
    
    F --> J[ProductDetailScreen]
    F --> K[AddProductScreen]
    
    G --> L[SearchResultsScreen]
    G --> M[FiltersScreen]
    
    J --> N[ShareProduct]
    J --> O[ReportProduct]
    
    K --> P[CameraScreen]
    K --> Q[LocationScreen]
    
    L --> J
    
    M --> L
    
    I --> R[EditProfileScreen]
    I --> S[SettingsScreen]
    I --> T[HelpScreen]
    
    R --> I
    S --> I
    T --> I
```

### 3. Fluxo de Busca de Produtos

```mermaid
graph TD
    A[HomeScreen] --> B[SearchScreen]
    B --> C{Digite Termo?}
    C -->|Sim| D[SearchResultsScreen]
    C -->|Não| B
    
    D --> E{Aplicar Filtros?}
    E -->|Sim| F[FiltersScreen]
    E -->|Não| G[ProductDetailScreen]
    
    F --> H{Filtros Aplicados?}
    H -->|Sim| D
    H -->|Não| F
    
    G --> I[ShareProduct]
    G --> J[AddToFavorites]
    G --> K[ReportProduct]
    
    I --> G
    J --> G
    K --> G
```

### 4. Fluxo de Cadastro de Produto

```mermaid
graph TD
    A[HomeScreen] --> B[AddProductScreen]
    B --> C[ProductForm]
    
    C --> D[CameraScreen]
    C --> E[LocationScreen]
    C --> F[DatePicker]
    
    D --> G{Foto Capturada?}
    G -->|Sim| C
    G -->|Não| D
    
    E --> H{Localização Obtida?}
    H -->|Sim| C
    H -->|Não| E
    
    F --> I{Data Selecionada?}
    I -->|Sim| C
    I -->|Não| F
    
    C --> J{Formulário Válido?}
    J -->|Sim| K[ConfirmationScreen]
    J -->|Não| C
    
    K --> L{Produto Cadastrado?}
    L -->|Sim| M[HomeScreen]
    L -->|Não| C
```

### 5. Fluxo de Gestão de Favoritos

```mermaid
graph TD
    A[FavoritesScreen] --> B{Lista Vazia?}
    B -->|Sim| C[EmptyStateScreen]
    B -->|Não| D[FavoritesList]
    
    C --> E[SearchScreen]
    
    D --> F[ProductDetailScreen]
    D --> G{Remover Favorito?}
    
    G -->|Sim| H[ConfirmationDialog]
    G -->|Não| D
    
    H --> I{Confirmado?}
    I -->|Sim| J[RemoveFavorite]
    I -->|Não| D
    
    J --> D
    
    F --> K[ShareProduct]
    F --> L[RemoveFromFavorites]
    F --> M[ReportProduct]
    
    K --> F
    L --> F
    M --> F
```

### 6. Fluxo de Perfil do Usuário

```mermaid
graph TD
    A[ProfileScreen] --> B[UserInfo]
    A --> C[Statistics]
    A --> D[SettingsMenu]
    
    B --> E[EditProfileScreen]
    E --> F{Alterações Salvas?}
    F -->|Sim| A
    F -->|Não| E
    
    D --> G[SettingsScreen]
    D --> H[HelpScreen]
    D --> I[AboutScreen]
    D --> J[Logout]
    
    G --> K[NotificationSettings]
    G --> L[PrivacySettings]
    G --> M[AccountSettings]
    
    K --> G
    L --> G
    M --> G
    
    H --> N[FAQ]
    H --> O[ContactSupport]
    
    N --> H
    O --> H
    
    J --> P[ConfirmationDialog]
    P --> Q{Confirmado?}
    Q -->|Sim| R[LoginScreen]
    Q -->|Não| A
```

## Estados de Navegação

### Estados de Autenticação

| Estado | Condição | Próxima Tela |
|--------|----------|--------------|
| Splash | App iniciando | Login ou Home |
| Login | Usuário não autenticado | Home (sucesso) ou Login (erro) |
| Register | Novo usuário | Home (sucesso) ou Register (erro) |
| ForgotPassword | Esqueceu senha | Login (sucesso) ou ForgotPassword (erro) |

### Estados de Navegação Principal

| Estado | Condição | Próxima Tela |
|--------|----------|--------------|
| Home | Usuário autenticado | ProductDetail, AddProduct |
| Search | Busca ativa | SearchResults, Filters |
| Favorites | Lista de favoritos | ProductDetail, EmptyState |
| Profile | Perfil do usuário | EditProfile, Settings, Help |

## Transições de Tela

### Tipos de Transição

| Transição | Uso | Animação |
|-----------|-----|----------|
| Push | Navegação hierárquica | Slide da direita para esquerda |
| Modal | Ações secundárias | Slide de baixo para cima |
| Tab | Navegação principal | Fade in/out |
| Pop | Voltar | Slide da esquerda para direita |

### Configuração de Transições

```javascript
// Configuração de transições no React Navigation
const screenOptions = {
  headerShown: false,
  gestureEnabled: true,
  gestureDirection: 'horizontal',
  cardStyleInterpolator: CardStyleInterpolators.forHorizontalIOS,
  transitionSpec: {
    open: TransitionSpecs.TransitionIOSSpec,
    close: TransitionSpecs.TransitionIOSSpec,
  },
};
```

## Parâmetros de Navegação

### Parâmetros entre Telas

| Tela Origem | Tela Destino | Parâmetros |
|-------------|--------------|------------|
| HomeScreen | ProductDetailScreen | { productId, product } |
| SearchScreen | SearchResultsScreen | { searchTerm, filters } |
| AddProductScreen | CameraScreen | { returnTo: 'AddProduct' } |
| ProfileScreen | EditProfileScreen | { user } |

### Exemplo de Implementação

```javascript
// Navegação com parâmetros
navigation.navigate('ProductDetail', {
  productId: '123',
  product: {
    id: '123',
    name: 'Arroz 5kg',
    price: 18.90,
    location: 'Supermercado ABC'
  }
});

// Recebendo parâmetros
const ProductDetailScreen = ({ route }) => {
  const { productId, product } = route.params;
  // ...
};
```

## Navegação Condicional

### Regras de Navegação

| Condição | Ação | Destino |
|----------|------|---------|
| Usuário não autenticado | Redirecionar | LoginScreen |
| Formulário inválido | Mostrar erro | Tela atual |
| Erro de rede | Mostrar retry | Tela atual |
| Produto não encontrado | Mostrar 404 | NotFoundScreen |

### Implementação de Guards

```javascript
// Guard de autenticação
const AuthGuard = ({ children }) => {
  const { isAuthenticated } = useAuth();
  
  if (!isAuthenticated) {
    return <LoginScreen />;
  }
  
  return children;
};

// Guard de validação
const FormGuard = ({ isValid, children }) => {
  if (!isValid) {
    return <ValidationError />;
  }
  
  return children;
};
```

## Deep Linking

### URLs Suportadas

| URL | Tela | Parâmetros |
|-----|------|------------|
| `precojusto://product/123` | ProductDetailScreen | productId: '123' |
| `precojusto://search?q=arroz` | SearchResultsScreen | searchTerm: 'arroz' |
| `precojusto://add-product` | AddProductScreen | - |
| `precojusto://profile` | ProfileScreen | - |

### Configuração de Deep Linking

```javascript
// Configuração do deep linking
const linking = {
  prefixes: ['precojusto://'],
  config: {
    screens: {
      ProductDetail: 'product/:productId',
      SearchResults: 'search',
      AddProduct: 'add-product',
      Profile: 'profile',
    },
  },
};
```

## Navegação com Estado

### Gerenciamento de Estado

```javascript
// Context para estado de navegação
const NavigationContext = createContext();

export const NavigationProvider = ({ children }) => {
  const [navigationState, setNavigationState] = useState({
    currentScreen: 'Home',
    previousScreen: null,
    navigationHistory: [],
  });

  const navigate = (screen, params) => {
    setNavigationState(prev => ({
      currentScreen: screen,
      previousScreen: prev.currentScreen,
      navigationHistory: [...prev.navigationHistory, prev.currentScreen],
    }));
  };

  return (
    <NavigationContext.Provider value={{ navigationState, navigate }}>
      {children}
    </NavigationContext.Provider>
  );
};
```

## Animações de Navegação

### Animações Customizadas

```javascript
// Animação personalizada
const customTransition = {
  gestureDirection: 'horizontal',
  transitionSpec: {
    open: {
      animation: 'timing',
      config: {
        duration: 300,
        useNativeDriver: true,
      },
    },
    close: {
      animation: 'timing',
      config: {
        duration: 300,
        useNativeDriver: true,
      },
    },
  },
  cardStyleInterpolator: ({ current, layouts }) => {
    return {
      cardStyle: {
        transform: [
          {
            translateX: current.progress.interpolate({
              inputRange: [0, 1],
              outputRange: [layouts.screen.width, 0],
            }),
          },
        ],
      },
    };
  },
};
```

## Tratamento de Erros de Navegação

### Erros Comuns

| Erro | Causa | Solução |
|------|-------|---------|
| Screen not found | Tela não registrada | Verificar configuração |
| Invalid params | Parâmetros incorretos | Validar antes de navegar |
| Navigation timeout | Transição lenta | Otimizar animações |
| Memory leak | Estado não limpo | Limpar listeners |

### Implementação de Error Boundary

```javascript
// Error boundary para navegação
class NavigationErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Navigation Error:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <ErrorScreen onRetry={() => this.setState({ hasError: false })} />;
    }

    return this.props.children;
  }
}
```

## Conclusão

Este diagrama de fluxo de navegação fornece uma visão completa da arquitetura de navegação da aplicação Preço Justo, garantindo uma experiência de usuário fluida e intuitiva. A implementação seguirá os padrões estabelecidos e as melhores práticas de navegação mobile.
