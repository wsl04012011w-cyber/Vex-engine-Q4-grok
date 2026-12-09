# Vex Engine — Q4 research + Galaxy A36 benchmark app

Repositório experimental para desenvolver e medir caminhos de inferência Q4 no llama.cpp, usando como dispositivo de referência o Samsung Galaxy A36 5G (Snapdragon 6 Gen 3, Adreno 710, ARM64).

O repositório contém duas partes separadas:

- `llama.cpp/`: engine e kernels nativos. É aqui que ficam as alterações de desempenho.
- `app/`: aplicativo Android de benchmark, com JNI, usado para carregar GGUFs e medir a engine no aparelho.

O app é uma bancada de testes, não faz parte do código da engine. A configuração Android compila a pasta `llama.cpp/` diretamente dentro da biblioteca JNI.

## Estado atual

Este repositório foi criado a partir do checkpoint Q8 de referência. O app de benchmark original foi recuperado da branch `import/optimizer-a36-20261206` do repositório de desenvolvimento e adicionado aqui.

**Importante:** a presença do app não significa que já existam otimizações Q4 novas. O código nativo está, neste momento, no estado do checkpoint importado; as experiências Q4 devem ser feitas neste repositório, sem alterar o checkpoint Q8 original.

O app usa a API GGUF do llama.cpp e pode carregar modelos Q4 para benchmark, além de outras quantizações suportadas. O caminho estável KleidiAI/CPU Repack permanece como controle inicial; kernels Q4 experimentais podem ser integrados em `llama.cpp/` e recompilados pelo mesmo projeto Android.

## Aplicativo de benchmark

O módulo Android fica em `app/` e inclui:

- **Hardware:** telemetria e informações do dispositivo.
- **Kernel Tests:** testes de CPU, ISA, conversões e ciclo de vida do threadpool.
- **Benchmark:** seleção de arquivo GGUF e medições de prefill/decode.
- **JNI:** integração nativa com llama.cpp em `app/src/main/cpp/`.

## Gerar o APK pelo GitHub Actions

1. Abra a aba **Actions** deste repositório.
2. Execute **Build Vex Engine & Galaxy A36 Benchmark App** (ou envie um commit para `main`).
3. Aguarde os testes do engine, a compilação Android ARM64 e os testes/build do app.
4. Baixe o artefato `vex-engine-a36-benchmark-arm64` da execução concluída.

O APK é compilado para `arm64-v8a`. Ele é uma build de benchmark assinada com a chave de debug do runner quando não há uma chave de release configurada.

## Referência de hardware e resultados Q8

- Dispositivo: Samsung Galaxy A36 5G (SM-A366E)
- SoC: Snapdragon 6 Gen 3
- CPU: ARM64
- GPU: Adreno 710 (não usada no preset CPU atual)
- Modelo de referência anterior: Gemma 3 1B IT Q8_0 GGUF

Resultados históricos do checkpoint Q8, com quatro execuções FORCE_REPACK:

| Execução | Prefill (tok/s) | Decode (tok/s) |
|---|---:|---:|
| 1 | 169.095 | 12.8051 |
| 2 | 189.298 | 13.1535 |
| 3 | 192.102 | 12.8469 |
| 4 | 188.471 | 11.9423 |

Esses números são apenas uma referência da versão Q8 anterior; não são resultados Q4 nem uma promessa de desempenho desta branch.

## Preset histórico de controle

| Parâmetro | Valor |
|---|---|
| Pesos | Q8_0 |
| Threads | 4 |
| Afinidade | P-cores fixados |
| Batch / ubatch | 256 / 256 |
| KV cache Q8 | Desligado; K/V em F16 |
| Repack | FORCE_REPACK |
| GPU layers | 0; execução CPU |
| KleidiAI | Ativo |
| Experimento Q8 DotProd | Desligado |

Use os mesmos parâmetros, modelo, contexto e condições térmicas ao comparar execuções. Compare medianas de várias rodadas, separando prefill de decode.

## Build standalone da engine

O `CMakeLists.txt` da raiz continua disponível para compilar apenas o engine, sem o projeto Android:

```bash
cmake -S . -B build-android \
  -DCMAKE_TOOLCHAIN_FILE="$ANDROID_NDK_HOME/build/cmake/android.toolchain.cmake" \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-24 \
  -DCMAKE_BUILD_TYPE=Release

cmake --build build-android --config Release -j4
```

Para produzir o APK de benchmark, use o workflow do GitHub Actions, que prepara Android SDK, NDK, CMake e Gradle.

## Separação entre Q8 e Q4

- O checkpoint Q8 original permanece em: https://github.com/wsl04012011w-cyber/Vex-engine-checkpoint
- Este repositório é o espaço de experimentação Q4: https://github.com/wsl04012011w-cyber/Vex-engine-Q4-grok
- Não copie resultados Q4 para a documentação de recordes Q8.
- Preserve uma configuração estável como controle e compare cada kernel experimental contra ela.
- Registre o tipo exato do GGUF, contexto, threads, batch/ubatch, repack, KV cache, temperatura e memória disponível.

## Origem do app

O app veio de `wsl04012011w-cyber/Vex-Engine.cpp`, branch `import/optimizer-a36-20261206`. Ele foi copiado como ferramenta de benchmark; futuras alterações de UI devem continuar separadas das alterações de kernels em `llama.cpp/`.
