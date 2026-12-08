# Vex Engine

Engine standalone baseada em llama.cpp, otimizada para inferência local em CPU ARM64, com foco em desempenho de prefill e decode sem reduzir a quantização dos pesos.

Este repositório contém somente:
- O código-fonte da engine em `llama.cpp/`
- O ponto de entrada de compilação independente em `CMakeLists.txt`
- Esta documentação

Não contém aplicativo Android, interface gráfica, benchmark UI ou wrapper JNI. O aplicativo que integrar a Vex Engine é responsável por criar sua própria ponte nativa e interface.

## Origem e versão de referência

- Repositório de desenvolvimento: https://github.com/wsl04012011w-cyber/Vex-Engine.cpp
- Branch de origem: `import/optimizer-a36-20261206`
- Commit de origem importado: `2cdebb5b5199e0b9f663a73ce1364405a13f22f3`
- Snapshot inicial: `snapshot/q8-record-breaker-20261208`

A engine deriva do llama.cpp e mantém as alterações de otimização presentes no commit de origem. Atualizações futuras de desempenho devem ser incorporadas aqui sem trazer o aplicativo de testes.

## Hardware e modelo usados como referência

- Dispositivo: Samsung Galaxy A36 5G (SM-A366E)
- SoC: Snapdragon 6 Gen 3
- CPU: ARM64
- GPU: Adreno 710 (não utilizada no preset de recordes)
- Modelo de benchmark: Gemma 3 1B IT Q8_0 GGUF

## Resultados medidos

Quatro execuções consecutivas com a mesma configuração FORCE_REPACK:

| Execução | Prefill (tok/s) | Decode (tok/s) |
|---|---:|---:|
| 1 | 169.095 | 12.8051 |
| 2 | 189.298 | 13.1535 |
| 3 | 192.102 | 12.8469 |
| 4 | 188.471 | 11.9423 |

**Pico observado:** 192.102 tok/s de prefill e 13.1535 tok/s de decode.

São resultados observados em um aparelho e modelo específicos, não uma garantia para outros dispositivos, modelos ou contextos. Temperatura, frequência, memória disponível, firmware e estado do sistema podem alterar os números.

## Preset de referência

Para reproduzir o perfil que atingiu os resultados acima:

| Parâmetro | Valor |
|---|---|
| Pesos do modelo | Q8_0 |
| Threads | 4 |
| Afinidade | P-cores fixados |
| Batch | 256 |
| Ubatch | 256 |
| KV cache Q8 | Desligado; K/V em F16 |
| Repack | FORCE_REPACK |
| GPU layers | 0; execução CPU |
| MMAP | Ativo |
| Flash Attention | Habilitado |
| KleidiAI | Ativo |
| Q8 DotProd experimental | Desligado |
| Unroll de build | 4 |

O preset é uma configuração inicial validada para o Galaxy A36 5G. Não force o mesmo tamanho de contexto em todo modelo: o app consumidor deve ajustar contexto e limite de geração conforme a arquitetura do modelo e a memória disponível.

### Repack no runtime

A engine reconhece a variável de ambiente `LLAMA_CPU_REPACK_FORCE`:
- `1`: força CPU Repack (perfil que gerou os recordes)
- `0`: força o caminho zero-copy/mmap
- variável ausente: deixa a seleção automática

O app consumidor deve definir essa variável antes de carregar o modelo. A abertura do GGUF deve usar MMAP quando suportado pelo fluxo de arquivos do aplicativo.

## Compilação standalone

O `CMakeLists.txt` da raiz configura a engine sem precisar do projeto Android de benchmark.

### Android ARM64

Com o Android NDK instalado:

```bash
cmake -S . -B build-android \
  -DCMAKE_TOOLCHAIN_FILE="$ANDROID_NDK_HOME/build/cmake/android.toolchain.cmake" \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-24 \
  -DCMAKE_BUILD_TYPE=Release

cmake --build build-android --config Release -j4
```

A configuração ARM64 aplica:
- `-O3`
- `-mtune=cortex-a78`
- `armv8.2-a+fp16+dotprod`
- KleidiAI e CPU Repack habilitados
- OpenMP, OpenCL e Vulkan desligados neste preset
- Bibliotecas estáticas para facilitar a integração

### Controles experimentais de build

Por padrão, o caminho estável KleidiAI + CPU Repack fica ativo. As variáveis abaixo são destinadas a experimentos de kernel, não ao app consumidor:

- `VEX_Q8_UNROLL=2|4|8`: seleciona o fator de unroll do kernel ARM Q8_0 experimental; padrão 4.
- `VEX_Q8_EXPERIMENT=ON`: isola o kernel ARM DotProd genérico e desliga KleidiAI/CPU Repack para comparação.
- `VEX_Q8_EXPERIMENT=OFF` ou ausente: mantém o preset estável.

Não habilite o experimento para builds de distribuição sem benchmark comparativo no hardware-alvo.

## Integração em outros aplicativos

O app consumidor deve tratar a Vex Engine como backend nativo e manter os detalhes internos de kernels e dispatch fora da UI.

Exponha somente os parâmetros que variam por modelo ou sessão:
- Caminho/URI do arquivo GGUF
- Tamanho do contexto (`n_ctx`)
- Limite de tokens de geração
- Parâmetros de amostragem (temperature, top-k, top-p, min-p, repeat penalty etc.)
- System prompt e histórico de mensagens

Mantenha o preset de execução (threads, afinidade, batch/ubatch, repack, KV cache e backend) centralizado na integração nativa. O app não deve precisar alterar CMake, kernels ou dispatch a cada modelo.

## Diretrizes para futuras atualizações

1. Faça benchmarks com o mesmo modelo, quantização e contexto ao comparar versões.
2. Registre prefill, decode, tempo de carregamento e memória.
3. Repita cada configuração e compare medianas, não apenas o melhor resultado isolado.
4. Preserve o preset estável KleidiAI como controle.
5. Só atualize os valores de referência após resultados reproduzíveis em hardware real.
6. Mantenha neste repositório apenas código da engine, arquivos de build necessários e documentação técnica.
