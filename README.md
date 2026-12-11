# Virtual Buddy

Companheiro virtual com criatura 3D peluda (Three.js), sons sintetizados, língua própria com legenda e painel de personalização.

> Fase 1 (fundação visual). Próximas fases: backend Spring Boot + PostgreSQL, IA local com Ollama, voz (Whisper/Piper) e memória.

## Como rodar
Abra o `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## O que já funciona
- Criatura com pelo em shader, olhos grandes, emoções e ações (dançar, acenar, girar, bocejar, espirrar, cócegas, cantar)
- Sons sintetizados (Web Audio) e fala numa língua própria, com legenda
- Painel "Personalizar": cores do pelo, barriga e olhos, tipo de som e tom da voz
- Página de contato (`#contato`)
