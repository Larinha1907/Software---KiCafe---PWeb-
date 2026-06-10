# KiCafé - Autenticação e Onboarding

## Estrutura do Projeto

```
src/
├── screens/           # Telas da aplicação
│   ├── SplashScreen
│   ├── LoginScreen
│   ├── RegisterScreen
│   ├── ForgotPasswordScreen
│   ├── VerifyCodeScreen
│   └── ResetPasswordScreen
├── components/        # Componentes reutilizáveis
│   ├── CustomTextInput
│   ├── CustomButton
│   ├── Separator
│   ├── BackButton
│   ├── Logo
│   ├── CodeInput
│   └── LinkText
├── navigation/        # Configuração de navegação
│   └── RootNavigator
├── constants/         # Constantes e design system
│   └── theme.ts
└── utils/             # Funções utilitárias
    └── validation.ts
```

## Design System

### Cores
- **Background**: `#EFE1D2`
- **Primary**: `#6D1E24` (botões principais)
- **Secondary**: `#163000` (elementos de destaque)
- **Input**: `#C89A7D`
- **Text Primary**: `#4A1F00`
- **Text Secondary**: `#7A4B30`

### Tipografia
- **Fonte**: Georgia, serif
- **Tamanhos**: small (12px), base (14px), medium (16px), large (18px), xlarge (20px), xxlarge (28px)

## Instalação

1. Instalar dependências:
```bash
npm install
```

2. Executar o projeto:
```bash
npm start
```

## Componentes

### CustomTextInput
Campo de entrada customizado com suporte a:
- Placeholder
- Validação de tipo de teclado
- Toggle de visibilidade de senha
- Máximo de caracteres

### CustomButton
Botão customizado com variantes:
- `primary`: Fundo vermelho (#6D1E24)
- `secondary`: Fundo verde (#163000)
- `text`: Sem fundo

### CodeInput
Entrada de código de 6 dígitos com:
- Auto-focus entre campos
- Suporte a cópia/cola
- Validação numérica

## Validações

- **Email**: Formato básico (email@example.com)
- **Senha**: Mínimo de 8 caracteres
- **Nome**: Máximo de 60 caracteres
- **Bio**: Máximo de 300 caracteres
- **Código**: Exatamente 6 dígitos

## Fluxo de Navegação

1. **Splash** → Clique para entrar → **Login**
2. **Login** → Entrar → **Home** (a implementar)
3. **Login** → "Não possui conta?" → **Register**
4. **Login** → "Esqueceu a senha?" → **ForgotPassword**
5. **ForgotPassword** → Confirmar → **VerifyCode**
6. **VerifyCode** → Confirmar → **ResetPassword**
7. **ResetPassword** → Alterar → **Login**

## Próximos Passos

- [ ] Implementar integração com Google/Facebook
- [ ] Implementar tela Home
- [ ] Implementar autenticação real (backend)
- [ ] Adicionar testes automatizados
- [ ] Implementar persistência de autenticação (AsyncStorage)
