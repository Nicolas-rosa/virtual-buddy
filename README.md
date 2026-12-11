# Virtual Buddy

Virtual Buddy é um companheiro virtual interativo com uma criatura 3D expressiva, sons sintetizados e uma linguagem própria com legendas. O projeto combina gráficos tridimensionais, animações, áudio gerado no navegador e personalização em tempo real.

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Tecnologia](https://img.shields.io/badge/Three.js-r128-black)
![HTML](https://img.shields.io/badge/HTML5-orange)
![CSS](https://img.shields.io/badge/CSS3-blue)

## Funcionalidades

- Criatura 3D peluda renderizada com Three.js
- Expressões faciais e emoções dinâmicas
- Animações de dançar, acenar, girar, bocejar, espirrar, fazer cócegas e cantar
- Sons gerados localmente com Web Audio API
- Comunicação em uma língua fictícia, acompanhada de legendas
- Personalização do nome, cores do pelo, barriga e olhos
- Diferentes tipos de som e ajustes de tom da voz
- Possibilidade de criar, remover e selecionar vários Buddies
- Painel de contato integrado à interface
- Interface responsiva em português do Brasil

## Tecnologias

- HTML5
- CSS3
- JavaScript
- [Three.js r128](https://threejs.org/)
- Web Audio API

## Como executar

O projeto não precisa de instalação de dependências ou processo de compilação.

### Abrir diretamente

Abra o arquivo `index.html` no navegador.

### Executar com servidor local

A partir da raiz do projeto, execute:

```bash
python3 -m http.server 8000
```

Depois, acesse `http://localhost:8000`.

## Como usar

1. Clique em um Buddy para selecioná-lo.
2. Use os botões de ação para mudar a animação e a emoção.
3. Abra **Personalizar** para alterar nome, aparência e voz.
4. Use **Contato** para visualizar os dados de contato.

## Estrutura do projeto

```text
.
├── index.html    # Interface, estilos, animações e lógica do projeto
├── README.md     # Documentação
└── .gitignore
```

## Próximos passos

- Integrar um backend com Spring Boot
- Persistir dados com PostgreSQL
- Adicionar conversa inteligente com IA local via Ollama
- Integrar reconhecimento de voz com Whisper
- Adicionar síntese de fala com Piper
- Implementar memória persistente para os Buddies

## Autor

Desenvolvido por [Nicolas França Castro Rosa](https://github.com/Nicolas-rosa).
