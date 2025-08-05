# Confeitaria Doce Sabor - Site com Sugestão de Bolos por Clima

## 🌤️ Nova Funcionalidade: Sugestão de Bolos por Clima

O site agora inclui uma seção interativa que sugere bolos ideais baseados no clima atual da cidade do cliente, usando a OpenWeatherMap API.

### 📋 Funcionalidades Implementadas

- ✅ **Detecção Automática de Localização**: Usa geolocalização do navegador
- ✅ **Busca Manual de Cidade**: Input para digitar qualquer cidade
- ✅ **Sugestões Inteligentes**: Bolos recomendados baseados no clima
- ✅ **Descontos Dinâmicos**: Promoções especiais baseadas na temperatura
- ✅ **Design Responsivo**: Funciona perfeitamente em mobile e desktop
- ✅ **Integração com Carrinho**: Adiciona bolos sugeridos diretamente ao carrinho
- ✅ **Atualização em Tempo Real**: Botão para atualizar informações do clima

### 🔧 Configuração da API

1. **Obtenha uma API Key gratuita:**
   - Cadastre-se em [OpenWeatherMap](https://openweathermap.org/api)
   - Acesse "My API Keys" no dashboard
   - Copie sua chave de API

2. **Configure a chave no código:**
   - Abra o arquivo `js/weather.service.js`
   - Substitua `YOUR_OPENWEATHER_API_KEY` pela sua chave real:
   ```javascript
   this.API_KEY = 'sua_chave_api_aqui';
   ```

### 🎯 Lógica de Sugestões

| Condição Climática | Bolo Sugerido | Desconto |
|-------------------|---------------|----------|
| **≥ 30°C** | Bolo de Limão Siciliano | 10-15% |
| **≤ 15°C** | Bolo de Chocolate Belga | 8-12% |
| **Chuva** | Bolo Red Velvet | 10% |
| **Alta Umidade (≥80%)** | Bolo de Limão | 8% |
| **Clima Agradável** | Bolo de Morango | 5% |

### 🎨 Recursos Visuais

- **Cards Animados**: Transições suaves e efeitos hover
- **Ícones do Clima**: Integração com ícones da OpenWeatherMap
- **Badges de Desconto**: Destaque visual para promoções
- **Loading States**: Indicadores de carregamento elegantes
- **Tratamento de Erros**: Mensagens amigáveis para falhas

### 📱 Responsividade

- **Desktop**: Layout em duas colunas com showcase completo
- **Tablet**: Adaptação automática do grid
- **Mobile**: Layout vertical otimizado para toque

### 🔄 Funcionalidades Extras

1. **Alterar Cidade**: Botão para buscar clima de outras cidades
2. **Atualizar Clima**: Refresh manual das informações
3. **Fallback Inteligente**: São Paulo como cidade padrão
4. **Cache Local**: Otimização de requisições
5. **Integração com Carrinho**: Adiciona produtos diretamente

### 🚀 Como Usar

1. **Automático**: A seção carrega automaticamente na página inicial
2. **Permissão de Localização**: Aceite para obter clima local
3. **Busca Manual**: Use "Alterar Cidade" para outras localidades
4. **Adicionar ao Carrinho**: Clique no bolo sugerido para comprar

### 📊 Limites da API Gratuita

- **1.000 requisições/dia**
- **60 requisições/minuto**
- **Dados atualizados a cada 10 minutos**

### 🛠️ Arquivos Adicionados

- `js/weather.service.js` - Serviço de integração com API
- `js/weather-ui.js` - Interface e controles da seção
- `css/weather.css` - Estilos específicos da funcionalidade

### 🎯 Próximas Melhorias

- [ ] Cache de dados por 10 minutos
- [ ] Histórico de cidades pesquisadas
- [ ] Previsão do tempo para 5 dias
- [ ] Notificações push para promoções especiais
- [ ] Integração com redes sociais para compartilhar sugestões

---

## 🍰 Sobre o Projeto Original

Site completo para a Confeitaria Doce Sabor com:
- Cardápio interativo
- Sistema de carrinho
- Autenticação de usuários
- Design responsivo
- Checkout completo

### Tecnologias Utilizadas
- HTML5, CSS3, JavaScript
- Font Awesome para ícones
- Google Fonts (Poppins)
- LocalStorage para persistência
- OpenWeatherMap API para clima

### Como Executar
1. Clone o repositório
2. Configure a API key do OpenWeatherMap
3. Abra `index.html` em um servidor local
4. Aproveite a experiência completa!