# ESP32 CI/CD Template

Template pronto para projetos **ESP32** com **GitHub Actions** + **PlatformIO**.

## O que faz

- Compila automaticamente o firmware a cada push ou Pull Request
- Usa a board `esp32dev` (pode trocar no `platformio.ini`)
- Gera o arquivo `firmware.bin` como artefato para download

## Como usar

1. Clone o repositório
2. Edite `src/main.cpp` com seu código
3. Adicione bibliotecas no `platformio.ini` se precisar
4. Faça commit → o GitHub Actions compila sozinho

### Trocar a board

No arquivo `platformio.ini`, altere a linha:

```ini
board = esp32dev
```

Exemplos comuns: `esp32dev`, `esp32-s3-devkitc-1`, `esp32-c3-devkitm-1`, etc.

## Comandos locais

```bash
# Instalar PlatformIO
pip install platformio

# Compilar
pio run

# Fazer upload (com ESP32 conectado)
pio run -t upload

# Monitor serial
pio device monitor
```

---

Criado por [Eng. Pimenta](https://github.com/engbpimenta)
