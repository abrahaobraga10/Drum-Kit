# 🥁 Drum Kit

Uma aplicação web interativa que simula uma bateria eletrônica, permitindo aos usuários tocar diferentes sons de percussão usando o teclado ou clicando nas esferas visuais na tela. Desenvolvido com HTML, CSS e JavaScript puro.

## Teste por aqui
[Testar](https://abrahaobraga10.github.io/Drum-Kit/)


## ✨ Funcionalidades

- **9 Sons de Percussão Diferentes**: Boom, Clap, Hi-hat, Kick, Open-hat, Ride, Snare, Tink e Tom
- **Interação Dupla**: Use o teclado ou clique com o mouse nas esferas
- **Feedback Visual Animado**: Efeitos de escala e brilho ao tocar cada som
- **Interface Futurística**: Design com esferas 3D e efeitos de néon
- **Responsivo**: Adaptável a diferentes tamanhos de tela
- **Animações Suaves**: Transições CSS para uma experiência visual agradável

## 🎹 Mapeamento de Teclas

Cada tecla corresponde a um som específico de bateria:

| Tecla | Som |
|-------|-----|
| **A** | Boom |
| **S** | Clap |
| **D** | Hi-hat |
| **F** | Kick |
| **G** | Open-hat |
| **H** | Ride |
| **J** | Snare |
| **K** | Tink |
| **L** | Tom |

## 🎮 Como Usar

1. **Usando o Teclado**:
   - Pressione qualquer tecla de `A` a `L` (exceto E e I)
   - Cada tecla reproduz um som diferente com feedback visual

2. **Usando o Mouse**:
   - Clique nas esferas exibidas na tela
   - Cada esfera representa uma tecla e seu respectivo som

3. **Crie seus Beats**:
   - Combine diferentes sons para criar ritmos únicos
   - Experimente sequências rápidas para efeitos interessantes

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica da aplicação
- **CSS3**: 
  - Animações e transições suaves
  - Efeitos de transformação e escala
  - Design responsivo com Flexbox
  - Fonte customizada (Google Fonts - Syncopate)
- **JavaScript (ES6+)**:
  - Manipulação do DOM
  - Event Listeners
  - Web Audio API
  - Arrow Functions e métodos modernos

## 📂 Estrutura do Projeto

```
Drum-Kit/
├── index.html                    # Estrutura principal
├── src/
│   ├── js/
│   │   └── index.js             # Lógica da aplicação
│   ├── styles/
│   │   ├── reset.css            # Reset de estilos padrão
│   │   └── style.css            # Estilos principais
│   ├── sounds/                  # Arquivos de áudio
│   │   ├── boom.wav
│   │   ├── clap.wav
│   │   ├── hihat.wav
│   │   ├── kick.wav
│   │   ├── openhat.wav
│   │   ├── ride.wav
│   │   ├── snare.wav
│   │   ├── tink.wav
│   │   └── tom.wav
│   └── img/
│       ├── Fundo drum kit.png   # Imagem de fundo
│       └── esfera.png           # Textura das esferas
```

## 🚀 Como Executar Localmente

1. Clone o repositório:
```bash
git clone https://github.com/abrahaobraga10/Drum-Kit.git
```

2. Navegue até o diretório do projeto:
```bash
cd Drum-Kit
```

3. Abra o arquivo `index.html` no seu navegador:
   - Dê um duplo clique no arquivo, ou
   - Use um servidor local (recomendado):
   ```bash
   # Com Python 3
   python -m http.server 8000
   
   # Com Node.js (http-server)
   npx http-server
   
   # Com VS Code - extensão Live Server
   ```

4. Acesse no navegador:
```
http://localhost:8000
```

## 💡 Conceitos Aplicados

### JavaScript
- **Objetos e Dicionários**: Mapeamento de teclas para arquivos de áudio
- **Manipulação do DOM**: Criação dinâmica de elementos
- **Event Listeners**: Captura de eventos de teclado e mouse
- **Web Audio API**: Reprodução de sons
- **Classes CSS Dinâmicas**: Adição/remoção de classes para animações

### CSS
- **Animations**: Animação de entrada do título
- **Transitions**: Efeitos suaves ao interagir
- **Transforms**: Escala e movimentação de elementos
- **Box-shadow**: Efeitos de brilho e profundidade
- **Flexbox**: Layout responsivo

### Boas Práticas
- Uso de `'use strict'` para código mais seguro
- Separação de responsabilidades (HTML, CSS, JS)
- Código modular com funções específicas
- Nomenclatura clara e descritiva

## 🎨 Características de Design

- **Paleta de Cores**: Roxo néon (#9e34db) com tema escuro
- **Tipografia**: Syncopate (Google Fonts) para estilo moderno
- **Elementos Visuais**: Esferas 3D com efeito de profundidade
- **Animações**: Transformações suaves e efeitos de brilho
- **Fundo**: Imagem temática de bateria

<!-- ## 🔧 Possíveis Melhorias Futuras

- [ ] Adicionar modo de gravação e reprodução
- [ ] Implementar diferentes kits de bateria (Rock, Jazz, Eletrônico)
- [ ] Adicionar controle de volume individual por som
- [ ] Criar sequenciador/loop de batidas
- [ ] Adicionar tutorial interativo para iniciantes
- [ ] Implementar modo de jogo/desafio
- [ ] Salvar configurações do usuário -->

## 🤝 Contribuições

Contribuições são bem-vindas! Para contribuir:

1. Faça um Fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/NovaFuncionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona: nova funcionalidade X'`)
4. Push para a branch (`git push origin feature/NovaFuncionalidade`)
5. Abra um Pull Request

## 📝 Licença

Este projeto está sob a licença MIT. Sinta-se livre para usar, modificar e distribuir.

## 👨‍💻 Autor

**Abraão Braga**

- GitHub: [@abrahaobraga10](https://github.com/abrahaobraga10)
- LinkedIn: [Abrahão Braga](https://www.linkedin.com/in/abrahao-braga)

## 🙏 Agradecimentos

- ao Canal do Yotube 
Fernando Leonid

---

⭐ **Se você gostou deste projeto, considere dar uma estrela no repositório!**

🎵 **Divirta-se criando seus próprios beats!** 🥁