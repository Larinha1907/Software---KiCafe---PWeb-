# 🎨 Guia de Customização - KiCafé

## Como Modificar Cores

Todos as cores estão em `src/constants/theme.ts`. Para mudar qualquer cor:

```typescript
// src/constants/theme.ts
export const Colors = {
  background: '#EFE1D2',      // ← Mude aqui
  primary: '#6D1E24',          // ← Ou aqui
  secondary: '#163000',
  input: '#C89A7D',
  textPrimary: '#4A1F00',
  textSecondary: '#7A4B30',
  // ...
};
```

**Todas as telas atualizarão automaticamente!**

## Como Alterar o Logo

O logo está em `src/components/Logo.tsx`. Atualmente usa um emoji ☕.

### Opção 1: Usar Image (recomendado)
```typescript
import { Image } from 'react-native';

export const Logo: React.FC<LogoProps> = ({ size = 'medium' }) => {
  return (
    <Image
      source={require('../../assets/images/logo.png')}
      style={{ width: 180, height: 180 }}
      resizeMode="contain"
    />
  );
};
```

### Opção 2: Usar SVG (com react-native-svg)
```bash
npm install react-native-svg
```

## Como Mudar a Fonte

Altere em `src/constants/theme.ts`:

```typescript
export const Typography = {
  fontFamily: 'Georgia', // ← Mude para qualquer fonte disponível
  // ...
};
```

Fontes disponíveis por padrão:
- Arial
- Courier New
- Georgia (atual)
- Helvetica
- Times New Roman
- Verdana

Para fontes customizadas, veja a documentação do Expo sobre Custom Fonts.

## Como Customizar Componentes

### CustomTextInput
```typescript
<CustomTextInput
  placeholder="Seu texto aqui"
  value={value}
  onChangeText={setValue}
  secureTextEntry={true}           // Oculta texto
  keyboardType="email-address"      // Tipo de teclado
  maxLength={30}                    // Máximo de caracteres
  showPasswordToggle={true}         // Mostra ícone de olho
  isPasswordVisible={isVisible}
  onTogglePassword={() => setIsVisible(!isVisible)}
/>
```

### CustomButton
```typescript
<CustomButton
  text="Clique aqui"
  onPress={handlePress}
  variant="primary"          // "primary", "secondary", "text"
  disabled={false}
  fullWidth={true}           // true = 100% de largura
/>
```

### CodeInput
```typescript
<CodeInput
  code={code}
  onCodeChange={setCode}
  length={6}                 // Quantidade de campos (padrão 6)
/>
```

## Como Adicionar Novas Validações

Edite `src/utils/validation.ts`:

```typescript
export const validateCustom = (value: string): boolean => {
  // Sua lógica aqui
  return value.length > 0;
};
```

Depois use em suas telas:

```typescript
import { validateCustom } from '../utils/validation';

if (!validateCustom(value)) {
  setError('Erro customizado');
}
```

## Como Adicionar Novas Telas

1. Crie o arquivo em `src/screens/MyNewScreen.tsx`
2. Adicione a rota em `src/navigation/RootNavigator.tsx`:

```typescript
<Stack.Screen name="MyNewScreen" component={MyNewScreen} />
```

3. Atualize os tipos:

```typescript
export type RootStackParamList = {
  // ... telas existentes
  MyNewScreen: { /* parâmetros */ };
};
```

4. Navegue para lá de qualquer tela:

```typescript
navigation.navigate('MyNewScreen', { /* parâmetros */ })
```

## Como Adicionar Espaçamentos

Todos os espaçamentos estão em `src/constants/theme.ts`:

```typescript
export const Spacing = {
  xs: 4,      // Extra small
  sm: 8,      // Small
  md: 16,     // Medium
  lg: 24,     // Large
  xl: 32,     // Extra large
  xxl: 48,    // Extra extra large
};
```

Use assim:

```typescript
paddingHorizontal: Spacing.lg,    // 24px
marginVertical: Spacing.md,       // 16px
gap: Spacing.sm,                  // 8px
```

## Como Modificar Validações de Entrada

### Alterar limite de caracteres (Nome)
```typescript
// Em RegisterScreen.tsx
onChangeText={(text) => setName(text.slice(0, 100))}  // Alterado de 60
```

### Alterar requisitos de senha
```typescript
// Em src/utils/validation.ts
export const validatePassword = (password: string): boolean => {
  return password.length >= 12;  // Alterado de 8
};
```

### Alterar validação de email
```typescript
// Mais restritivo
const emailRegex = /^[a-zA-Z0-9._%-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
```

## Como Implementar Integração Real

### 1. Google/Facebook Login
```typescript
// Em LoginScreen.tsx
const handleGoogleLogin = async () => {
  // Use expo-auth-session ou firebase-auth
  // Implementar integração aqui
};
```

### 2. Backend API
```typescript
// Em src/utils/api.ts (novo arquivo)
export const loginUser = async (username: string, password: string) => {
  const response = await fetch('https://seu-backend.com/login', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ username, password }),
  });
  return response.json();
};
```

### 3. Persistência com AsyncStorage
```bash
npm install @react-native-async-storage/async-storage
```

```typescript
import AsyncStorage from '@react-native-async-storage/async-storage';

// Salvar token
await AsyncStorage.setItem('userToken', token);

// Recuperar token
const token = await AsyncStorage.getItem('userToken');
```

## Dicas de Performance

1. **Use React.memo para componentes** que recebem muitos props
2. **Evite criar funções inline** dentro de estilos
3. **Use useMemo para cálculos complexos**
4. **Implemente FlatList** se tiver listas longas

## Debugging

```typescript
// Adicionar logs em qualquer lugar
console.log('Valor:', value);
console.warn('Aviso:', erro);

// Use React Navigation DevTools
import { useNavigationContainerRef } from '@react-navigation/native';
```

## Recursos Úteis

- [React Native Docs](https://reactnative.dev)
- [React Navigation Docs](https://reactnavigation.org)
- [Expo Docs](https://docs.expo.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs)

---

Qualquer dúvida sobre customização, consulte a estrutura dos componentes em `src/components/`!
